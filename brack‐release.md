Brackのリリース自動化ツールで、`crates/brack-release`に実装している。

## ブランチ戦略
- `develop`
  - 開発用ブランチで、ここに直接変更は加えずに`develop`から分岐したブランチをマージする
- `release/*`
  - リリース準備ブランチで、機能がおおよそ固まってきたら`develop`から`release/*`に分岐/マージする
  - `release/vX.Y.Z`に変更が加わると、バージョン`vX.Y.Z-rc.N`がプレリリースされる
- `main`
  - リリースブランチで、リリースが決定したら`release/*`から`main`に分岐/マージする
  - `main`に変更が加わると、当該バージョンがリリースされる

## brack-releaseを利用したリリース作業

### RCを作成する場合
`develop`ブランチから新たにバージョンアップ（Major/Minor/Patch）を行いたい場合には、git treeがcleanな状態で以下のコマンドを実行します。

```sh
brack-release update [major|minor|patch]
```

すると、以下の処理が実行されます。

1. `release/<new-version>`ブランチが作成される
1. 各ファイル（`./VERSION`や`**/Cargo.toml`）に記載されるバージョンが`<new-version>-rc.1`に更新される
1. その更新に対してリリース準備ブランチ上でコミットが発行される
1. そのコミットに対して`<new-version>-rc.1`タグが打たれる
1. これらの変更がリモートにpushされる
1. GitHub Actionsのワークフローが発火し、`<new-version>-rc.1`のプレリリースが行われる

リリース作業は以上です。取り消し操作については未実装なのでリリースの実行には十分気を付けてください。

### RCを更新する場合
RCを更新してプレリリースを行いたい場合には、リリース準備ブランチ上で、git treeがcleanな状態で以下のコマンドを実行します。

```sh
brack-release update rc
```

すると、以下の処理が実行されます。

1. `develop`ブランチが`release/<new-version>`ブランチにマージされる
1. 各ファイル（`./VERSION`や`**/Cargo.toml`）に記載されるバージョンが`<new-version>-rc.(N+1)`に更新される
1. その更新に対してリリース準備ブランチ上でコミットが発行される
1. そのコミットに対して`<new-version>-rc.(N+1)`タグが打たれる
1. これらの変更がリモートにpushされる
1. GitHub Actionsのワークフローが発火し、`<new-version>-rc.(N+1)`のプレリリースが行われる。

リリース作業は以上です。取り消し操作については未実装なのでリリースの実行には十分気を付けてください。

### リリースを行う場合
RCをリリースしたい場合には、リリース準備ブランチ上で、かつgit treeがcleanな状態で以下のコマンドを実行します。

```sh
brack-release release
```

すると、以下の処理が実行されます。

1. 各ファイル（`./VERSION`や`**/Cargo.toml`）に記載されるバージョンが`<new-version>`に更新される
1. その更新に対してリリース準備ブランチ上でコミットが発行される
1. `release/<new-version>`ブランチが`main`ブランチにマージされる
1. これらの変更がリモートにpushされる
1. GitHub Actionsのワークフローが発火し、`<new-version>`のリリースが行われる。

リリース作業は以上です。取り消し操作については未実装なのでリリースの実行には十分気を付けてください。