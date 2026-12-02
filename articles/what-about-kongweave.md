---
title: "KongweaveというOSSの話"
emoji: "🦍"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["kong", "deck", "kongctl"]
published: true
published_at: 2026-12-03 00:00
---

## はじめに

こんにちは🖐️ こちらは、[Kong Advent Calendar 2026](https://qiita.com/advent-calendar/2026/kong)の3日目の記事です。2日目の記事は、[@Ikeponias](https://qiita.com/Ikeponias)さんの[KongのAPI GatewayとAI Gatewayで、Redisを使って流量制御情報を共有する](https://qiita.com/Ikeponias/items/59907e2877d5d74bb529)という内容でした。この記事は、私が個人で開発している[Kongweave](https://github.com/shukawam/kongweave)というOSSの話です。Kong Gatewayの設定をdecKやkongctlで宣言的に管理していると、開発環境と本番環境でServiceの接続先やレート制限の閾値だけを変えたい、といった環境差分の扱いが出てきます。皆さんは、こういった環境差分を普段どのように当てているでしょうか？decKを使っている場合は、`deck file patch`で共通の設定ファイルにパッチを当てる方法が一般的だと思います。kongctlにも`kongctl patch file`という同様のコマンドが用意されていて、どちらもセレクターで変更対象を選び、そこに値を書き込むという考え方です。例えば、`catalog`というServiceの接続先を本番用に変えるパッチファイルは以下のようになります。

```yaml:patches/prod.yaml
patches:
  - selectors:
      - $.services[?(@.name=='catalog')]
    values:
      host: catalog.prod.example.com
      read_timeout: 5000
```

これを以下のように共通の設定ファイルへ当てます。

```sh
deck file patch -s kong.yaml patches/prod.yaml -o prod.yaml
```

見てもらえるとわかる通り、変更対象はJSONPathのセレクターで指定する必要があります。あとは、このようなパッチファイルを環境ごとに用意しておき、CIのパイプラインの中で随時当てていく、という運用をされている方が多いかと思います。

決まった少量のパッチを当てるだけならこれで十分なのですが、環境やパッチの数が増えてくると、少しつらいところが出てきます。

- セレクターが設定ファイルの構造に依存する
  - 同じPluginでも、ServiceやRouteの下にネストしているのか、ルートにフラットに置いているのかで書くべきJSONPathが変わってしまう
  - 同名のPluginが複数あると、`$..plugins[?(@.name=='rate-limiting')]`のような書き方では意図しないものまで一緒に変更されてしまう可能性がある
- セレクターが何にも一致しなくてもエラーにならない
  - decKのパッチ処理の実装（go-apiops）を見ると、セレクターの検索結果に対して順番にパッチを当てているだけなので、Service名をtypoしても何も変更されずにそのまま通ってしまう[^1]
- `values`に書いたキーは、値ごと置き換えられる
  - Pluginに対して`config: {minute: 600}`を指定すると`config`配下の`policy`などは消えてしまうので、部分的に変えたい場合はセレクターを`config`まで掘る必要がある
- kongctlの`patch file`では、`!file`や`!env`のようなカスタムタグをパッチの値として新しく導入することがサポートされていない[^2]
- どの環境に、どのパッチを、どの順番で当てるかという組み立て方がCIのスクリプトに散らばりがちで、最終的な設定値がどのパッチから来たのかを後から辿るのが大変

もちろん、スクリプトやCIでの検証を組み合わせれば同様の運用を作ることはできます。ですが、その組み立て手順や検証処理をプロジェクトごとに実装・保守していくのは、地味に手間がかかります。

ということで、Kubernetesのマニフェスト管理で使われるKustomizeを参考に、KongweaveというOSSを作りました。共通のbaseを1つ用意し、環境ごとのoverlayにパッチとその適用順を宣言しておくと、decKやkongctlのネイティブYAMLを生成してくれるオフラインのCLIです。名前は英語のweaveから来ていて、weaveには「織る」「編み込む」という意味があります。共通のbaseに環境ごとの差分を織り込んでいく、というところにちなんだ名前です。

https://github.com/shukawam/kongweave

[^1]: go-apiopsの[patch-file.yml](https://github.com/Kong/go-apiops/blob/main/patch/patch-file.yml)には、decK形式のパッチについて「these patches CANNOT error」と書かれています。
[^2]: [Patching tagged configuration files with kongctl](https://developer.konghq.com/kongctl/declarative/patching/)に記載があります。入力ファイル側のタグは保持されますが、パッチの値はJSON互換の型として扱われます。

## 役に立つところ

前述した通り、決まったパッチを当てるだけで運用が完結するなら、追加のツールは必要ないと思います。ここでは、`deck file patch`や`kongctl patch file`だけだと少し手間がかかるケースをいくつか紹介します。

### 変更対象をリソースの識別子で指定できる

例えば、以下のようにServiceにrate-limitingプラグインを適用してService全体のデフォルトとしつつ、公開用のRoute（`catalog-public`）にだけ別の値のrate-limitingを適用している設定があるとします。Kong Gatewayでは、同じPluginがServiceとRouteの両方に設定されている場合はRoute側の設定が優先されるので、`catalog-public`へのリクエストには60/min、Pluginを持たない`catalog-internal`へのリクエストにはService側の1000/minが適用されます。

```yaml:base/kong.yaml
_format_version: "3.0"
services:
  - name: catalog
    host: catalog.example.com
    protocol: https
    port: 443
    connect_timeout: 1000
    read_timeout: 10000
    plugins:
      - name: rate-limiting
        config:
          minute: 1000
          policy: local
          limit_by: ip
    routes:
      - name: catalog-public
        paths: [/catalog]
        methods: [GET]
        strip_path: true
        plugins:
          - name: rate-limiting
            config:
              minute: 60
              policy: local
              limit_by: ip
      - name: catalog-internal
        paths: [/internal/catalog]
        methods: [GET]
        strip_path: true
plugins:
  - name: response-transformer
    config:
      add:
        headers: ["X-Example: Kongweave"]
```

この設定に対して、公開用のRouteに適用されているrate-limitingの`config.minute`だけを本番用に変えたい場合、`deck file patch`では以下のように書く必要があります。

```yaml
patches:
  - selectors:
      - $.services[?(@.name=='catalog')].routes[?(@.name=='catalog-public')].plugins[?(@.name=='rate-limiting')].config
    values:
      minute: 600
```

Kongweaveでは、同じ変更を以下のように書きます。

```yaml
patches:
  - op: merge
    target:
      kind: plugins
      name: rate-limiting
      scope: {route: catalog-public}
    value:
      config:
        minute: 600
```

変更対象は、`kind`、`name`（kongctlの場合は`ref`）、`scope`の組み合わせで指定します。Pluginがどこにネストされているか（あるいはフラットに置かれているか）にかかわらず同じ書き方で指定できるので、セレクターがファイルの構造に引きずられることがありません。また、`merge`は通常のマップを再帰的にマージするため、`config.policy`や`config.limit_by`はそのまま保持されます。ちなみに、配列は要素を照合せずに丸ごと置き換え、フィールドの削除は`remove`で明示的に書く、というようにマージの規則も決まっています。

### 対象が見つからない or 複数見つかる場合はエラーにする

Kongweaveでは、`merge`、`replace`、`remove`は対象がちょうど1件に一致すること、`add`は既存の対象が0件であることを要求します。例えば、パッチでService名をtypoした場合は、パッチファイルと行番号、対象の指定と合わせて`expected 1, actual 0`のようなエラーでビルドが失敗します。逆に、`scope`を省略して同名のPluginが複数見つかった場合も同様にエラーになるので、意図しないリソースまで一緒に変わってしまうこともありません。

また、識別子の重複はパッチを当てる前と各操作の直後にチェックされるので、途中のパッチで不正な状態を作り、後続のパッチで直す、といったこともできないようになっています。

### kongctlのタグ付き値をパッチで扱える

kongctlの宣言的設定では、`!file`や`!env`、`!secret`のようなタグで外部ファイルや環境変数を参照できます。Kongweaveでは、これらのタグを評価せずにそのまま保持し、パッチの中で新しく書くこともできます。例えば、本番環境だけAI GatewayのData Plane証明書を差し替えたい場合は以下のように書けます。

```yaml:overlays/prod/patches/environment.yaml
patches:
  - op: replace
    target:
      kind: ai_gateway_data_plane_certificates
      ref: example-ai-cert
      scope: {ai_gateway: example-ai}
    field: /cert
    value: !file certs/data-plane.pem
```

`!file`のパスは、それを書いたパッチファイルを基準に解決されます。ビルド時には、参照先のファイルが出力ディレクトリの`assets/`配下に内容のハッシュ値をファイル名としてコピーされ、`config.yaml`側の参照先もそのパスに書き換えられます。尚、`!env`や`!secret`は未評価のまま出力されるので、ビルド時に環境変数や秘密情報を読み取ることはありません。

### 環境の組み立て方と変更元を追える

overlayには、baseとなるファイル（または親のoverlay）とパッチの適用順を記載します。共通のoverlayを親にして、その上にdev/prodのoverlayを重ねる、といった継承もできるので、環境の組み立て方が設定ファイルとしてリポジトリに残ります。また、`kongweave explain`コマンドを使うと、あるリソースやフィールドにどのファイルのどの行が影響したのかを適用順に確認できます。具体的な出力は次の章で紹介します。

## 実際の使い方

リポジトリの`examples/`配下にdecKとkongctlのサンプルを置いているので、ここではdecKのサンプルを使って一通り試してみます。

### 前提

- Kongweaveをインストールしていること
- （任意）生成したファイルを検証する場合は、decKをインストールしていること

KongweaveはGitHub Releasesにビルド済みのバイナリを置いているので、そこから取得することができます。Go、decK、kongctlは不要です。macOS（Apple Silicon）の場合は以下の通りです。

```sh
(
  set -eu
  repository="shukawam/kongweave"
  archive="kongweave_darwin_arm64.tar.gz"
  url="https://github.com/$repository/releases/latest/download"
  curl -fL "$url/$archive" -o "$archive"
  curl -fL "$url/checksums.txt" -o checksums.txt
  grep -F "  $archive" checksums.txt | shasum -a 256 -c -
  tar -xzf "$archive"
  sudo install -d /usr/local/bin
  sudo install -m 755 kongweave /usr/local/bin/kongweave
  kongweave version
)
```

Intel MacやLinuxの場合は、アーカイブ名を読み替えてください（READMEにそれぞれの手順を記載しています）。

### 構成

サンプルは以下のような構成になっています。

```text
examples/deck/
├── base/
│   └── kong.yaml
└── overlays/
    ├── common/
    │   ├── overlay.yaml
    │   └── timeouts.yaml
    ├── dev/
    │   ├── overlay.yaml
    │   └── patches/
    │       ├── environment.yaml
    │       └── plugins.yaml
    └── prod/
        ├── overlay.yaml
        └── patches/
            ├── environment.yaml
            └── plugins.yaml
```

`base/kong.yaml`は、前述したService全体のデフォルトと公開用のRouteでrate-limitingの値を使い分けている設定です。ここに、devとprodで共通の設定を`common`で当て、その上で環境ごとの差分を当てていきます。

### 1. overlayを定義する

まずは、dev/prodで共通の設定を持つ`common`のoverlayです。

```yaml:overlays/common/overlay.yaml
apiVersion: kongweave/v1alpha1
format: deck
base:
  file: ../../base/kong.yaml
patches:
  - timeouts.yaml
```

```yaml:overlays/common/timeouts.yaml
patches:
  - op: merge
    target: {kind: services, name: catalog}
    value:
      write_timeout: 10000
```

`apiVersion`と`format`（`deck`または`kongctl`）は必須で、`base.file`でbaseとなるネイティブのYAMLを指定します。`patches`には、当てたいパッチファイルを適用順に並べます。

続いて、本番環境用のoverlayです。

```yaml:overlays/prod/overlay.yaml
apiVersion: kongweave/v1alpha1
format: deck
base:
  overlay: ../common/overlay.yaml
patches:
  - patches/environment.yaml
  - patches/plugins.yaml
```

`base.overlay`で親のoverlayを指定しているので、`common`のパッチが先に適用され、その後に`prod`のパッチがリスト順に適用されます。尚、パスはすべてシェルのカレントディレクトリではなく、そのパスを書いたファイルを基準に解決されます。

### 2. パッチを書く

本番環境用のパッチは以下の通りです。

```yaml:overlays/prod/patches/environment.yaml
patches:
  - op: merge
    target: {kind: services, name: catalog}
    value:
      host: catalog.prod.example.com
      read_timeout: 5000
  - op: merge
    target:
      kind: plugins
      name: rate-limiting
      scope: {route: catalog-public}
    value:
      config:
        minute: 600
  - op: replace
    target: {kind: routes, name: catalog-public}
    field: /methods
    value: [GET, HEAD]
```

```yaml:overlays/prod/patches/plugins.yaml
patches:
  - op: remove
    target:
      kind: plugins
      name: response-transformer
      scope: {}
  - op: add
    target:
      kind: plugins
      name: prometheus
      scope: {}
    value:
      name: prometheus
      config:
        per_consumer: false
```

設定内容を簡単に解説します。まずは、`environment.yaml`についてです。1つ目の`merge`でServiceの`host`と`read_timeout`を本番用の値に変え、2つ目の`merge`でRouteに適用されたrate-limitingの`config.minute`だけを変えています。3つ目の`replace`は、`field`にJSON Pointer（`/methods`）を指定して、Routeの`methods`を丸ごと置き換えています。

次に、`plugins.yaml`です。グローバルなresponse-transformerを`remove`で削除し、prometheusを`add`で追加しています。グローバルなPluginは`scope: {}`で明示的に指定します（Pluginの`add`では、scopeの指定が必須です）。

### 3. ビルドする

これをビルドします。

```sh
kongweave build examples/deck/overlays/prod --output dist/deck-prod
```

出力先には、毎回まだ存在しないディレクトリを指定する必要があります。既存の出力先は、空のディレクトリであっても上書きされないので注意してください。

生成される成果物は以下のような構成です。

```text
dist/deck-prod/
├── config.yaml    # decKにそのまま渡せるネイティブYAML
└── manifest.json  # 適用順の合成履歴（設定値は含まない）
```

`!file`などでファイルを参照している場合は、ここに`assets/`ディレクトリも追加されます。`config.yaml`の中身は以下の通りです。

```yaml:dist/deck-prod/config.yaml
_format_version: "3.0"
services:
  - name: catalog
    host: catalog.prod.example.com
    protocol: https
    port: 443
    connect_timeout: 1000
    read_timeout: 5000
    plugins:
      - name: rate-limiting
        config:
          minute: 1000
          policy: local
          limit_by: ip
    routes:
      - name: catalog-public
        paths: [/catalog]
        methods: [GET, HEAD]
        strip_path: true
        plugins:
          - name: rate-limiting
            config:
              minute: 600
              policy: local
              limit_by: ip
      - name: catalog-internal
        paths: [/internal/catalog]
        methods: [GET]
        strip_path: true
    write_timeout: 10000
plugins:
  - name: prometheus
    config:
      per_consumer: false
```

Serviceの`host`と`read_timeout`が本番用の値に変わり、`common`で追加した`write_timeout`も含まれていることがわかります。また、公開用のRouteのrate-limitingは`minute`だけが`600`に変わって`policy`と`limit_by`はそのまま、Service側のrate-limitingは変更されていないことが確認できます。`catalog-internal`は自身のPluginを持たないので、引き続きService側の設定が適用される形です。グローバルなPluginも、response-transformerからprometheusに入れ替わっています。

Kongweave自体はネイティブのスキーマを完全には検証しないので、生成後の成果物に対しては、decKのオフライン検証も最低限かけておきましょう。

```sh
deck file validate --analytics=false dist/deck-prod/config.yaml
```

### 4. 変更元を確認する

最後に、`explain`で特定のフィールドの変更履歴を確認してみます。

```sh
kongweave explain examples/deck/overlays/prod \
  --kind plugins --name rate-limiting --scope route=catalog-public \
  --field /config/minute
```

実行結果：

<!-- TODO(shukawam): ローカルで実行した出力に差し替え（コードとmanifest.jsonから組み立てた出力のため） -->

```text
003 ../../base/kong.yaml:21 base {"kind":"plugins","name":"rate-limiting","scope":{"route":"catalog-public"}} fields=/config/minute
009 patches/environment.yaml:7 merge {"kind":"plugins","name":"rate-limiting","scope":{"route":"catalog-public"}} fields=/config/minute
```

`config.minute`は、baseの21行目で宣言されたあと、prodのパッチの7行目の`merge`で上書きされたことがわかります。先頭の番号は合成全体を通した適用順なので、絞り込んだ結果では番号が飛びます。また、履歴には設定値そのものは表示されません。同じ内容はバンドルの`manifest.json`にも記録されているので、あるビルドの成果物がどのように組み立てられたのかを後から確認することもできます。

### kongctlの場合

kongctlの場合も使い方はほぼ同じで、overlayに`format: kongctl`を指定し、リソースは`ref`で指定します。サンプルの本番用パッチでは、AI Gatewayの表示名や`kongctl.namespace`、モデルのルーティングパスと接続先、サニタイザーポリシーの設定、前述したData Plane証明書を変更しています。以下は、モデルを変更している部分の抜粋です。

```yaml:examples/kongctl/overlays/prod/patches/environment.yaml
  - op: merge
    target:
      kind: ai_gateway_models
      ref: example-chat
      scope: {ai_gateway: example-ai}
    value:
      config:
        route:
          paths: [/v1/chat]
      targets:
        - name: example-model-prod
          provider: example-provider
          config:
            type: openai
            upstream_url: https://llm.prod.example.com/v1/chat/completions
            max_tokens: 4096
```

`config`はマップなので、`config.route.model`や`config.logging`は保持されます。一方、`targets`は通常の配列として丸ごと置き換えられるため、残したいターゲットがある場合はすべて記述する必要があります。

ビルドと検証は以下の通りです。同梱している`ruleset.yaml`はサンプル用の簡易的なルールなので、完全なスキーマ検証ではない点に注意してください。

```sh
kongweave build examples/kongctl/overlays/prod --output dist/kongctl-prod
kongctl --no-telemetry lint -f dist/kongctl-prod/config.yaml -r examples/kongctl/ruleset.yaml
```

あとは、生成された`config.yaml`を`deck gateway diff`や`kongctl plan`などの、いつものワークフローに渡すだけです。Kongweave自体はKongやKonnectに接続しないので、差分の確認やデプロイはこれまで通りdecK・kongctl側で行います。

## おわりに

今回は、decKやkongctlの設定に環境ごとの差分を当てるためのKongweaveというOSSを紹介しました。Kong社公式のツールではありませんが、同じように環境差分の管理で困っている方は、もしよかったら使ってみてください。IssueやPRなどでフィードバックをいただけると嬉しいです🙏

https://github.com/shukawam/kongweave

より詳しい使い方は、以下のドキュメントにまとめています。

https://shukawam.github.io/kongweave/ja/guide.html

## 参考

https://developer.konghq.com/deck/file/manipulation/patch/

https://developer.konghq.com/kongctl/patch/file/

https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/
