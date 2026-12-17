# はじめに

本ドキュメントは`Mapbox Vector Tile`について以下の項目などを扱う。

- 作成技術(OpenMapTiles, 国連ベクトルタイルツールキットなど)
- ベクタタイル配信技術
- ラスタタイル配信技術
- スタイリング
- データフォーマット

本ドキュメントの目的は`Mapbox Vector Tile`に対する知見の共有を行うことである。

## 著者について

現時点の著者は以下の通り。

- Taro Matsuzawa: OSGeo.JP/OSMFJ/jus/Georepublic [twitter](https://twitter.com/smellman)

## 本レポジトリについて

本レポジトリは[HonKit](https://github.com/honkit/honkit/)を用いてドキュメントをビルドしています。
`main`ブランチに変更が入ると、GitHub Actionsによって[公開サイト](https://smellman.github.io/vector_tile_book/)が更新されます。

### 必要なもの

- [Node.js](https://nodejs.org/) 22.12以降の22系、または24以降
- [pnpm](https://pnpm.io/ja/installation)(バージョンは`package.json`の`packageManager`を参照)

[asdf](https://asdf-vm.com/)を使っている場合は、`asdf install`で`.tool-versions`に記載したバージョンをインストールできます。

### セットアップ

```sh
git clone https://github.com/smellman/vector_tile_book.git
cd vector_tile_book
pnpm install
```

### ローカルでの閲覧

```sh
pnpm run serve
```

起動後、<http://localhost:4000>をブラウザで開いてください。ファイルを編集すると自動的に再ビルドされます。

### ビルド

```sh
pnpm run build
```

markdownlintによる検査の後、`_book`ディレクトリにHTMLが出力されます。

### Pull Requestを送る前に

必ずmarkdownlintを実行し、エラーがないことを確認してください。

```sh
pnpm run lint
```

### 依存パッケージの脆弱性の確認

```sh
pnpm audit
```

上流の修正待ちで個別にバージョンを指定しているパッケージは、`pnpm-workspace.yaml`の`overrides`に理由とともに記載しています。
