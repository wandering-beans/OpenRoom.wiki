# インストールと最初の一枚

このページはOpenRoom v0.7.24を基準に、インストールから最初の写真を登録するまでの手順をまとめています。

## 対応OSと入手先

お使いのOSに合わせて、リリースページの「Assets」からファイルを選びます。

| OS・環境 | 入手先 | 選ぶファイル |
| --- | --- | --- |
| macOS 26以降（Apple Silicon） | [最新版のリリース](https://github.com/wandering-beans/OpenRoom/releases/latest) | 末尾が `-macos-arm64.dmg` のファイル |
| Windows 11（x64） | [最新版のリリース](https://github.com/wandering-beans/OpenRoom/releases/latest) | 末尾が `-windows-x64-setup.exe` のファイル |
| Ubuntu 24.04・26.04 LTS（x86_64） | [Ubuntu版のリリース（v0.7.24）](https://github.com/wandering-beans/OpenRoom/releases/tag/ubuntu-v0.7.24) | `OpenRoom-0.7.24-linux-x86_64.AppImage` |

### macOSの手順

1. ダウンロードした `-macos-arm64.dmg` を開きます。
2. `OpenRoom` を `Applications` フォルダへドラッグしてコピーします。
3. コピーが終わったらディスクイメージを取り出し、Finderの「アプリケーション」からOpenRoomを開きます。

初回起動時にmacOSの警告が表示された場合は、[Appleの案内](https://support.apple.com/ja-jp/102445)を確認してください。

### Windowsの手順

1. ダウンロードした `-windows-x64-setup.exe` を実行し、画面の案内に従ってインストールします。

### Ubuntuの手順

1. ダウンロードしたAppImageを、ホームフォルダーなど自分が書き込めるフォルダーに保存します。
2. 保存したフォルダーで端末を開き、実行権限を付けて起動します。v0.7.24以外のバージョンを使う場合は、ファイル名を読み替えてください。

```sh
chmod +x OpenRoom-0.7.24-linux-x86_64.AppImage
./OpenRoom-0.7.24-linux-x86_64.AppImage
```

## アプリの更新

「環境設定」で「更新を確認」を押します。新しいバージョンが表示されたら「更新して再起動」を押します。初期設定では「起動時に更新を確認」がオンになっており、新しいバージョンがあるときに自動で適用して再起動します。

Mac版の0.7.15以前から更新する場合は、先にOpenRoomを終了し、新しいDMGからアプリを一度置き換えてください。0.7.16以降はアプリ内から更新できます。

## 初回起動と写真の登録

1. 初回起動時に表示される利用規約と免責事項を読み、「同意して続ける」を押します。
2. カタログの作成画面で「新規作成」を押し、カタログ名と保存先を決めます。以前のカタログがある場合は「既存のカタログを開く」から選んでください。
3. 左パネルの「フォルダー」横にある「＋」ボタン（または「読み込み…」）を押し、写真が入ったフォルダーを選びます。写真原本は元のフォルダーに残ったままカタログに登録されます。
4. 写真がライブラリに表示されたら1枚選び、[現像と書き出し](https://github.com/wandering-beans/OpenRoom/wiki/Develop-and-export)へ進んでください。

![初回起動のカタログ作成画面。「新規作成」と「既存のカタログを開く」ボタン。](https://github.com/user-attachments/assets/e263779e-49de-4698-9a92-e80b71096124)

*カタログを作成する画面。「新規作成」か「既存のカタログを開く」を選ぶ。*

## 読み込める形式と上限

- 対応形式: RAW、JPEG、HEIF、PNG、TIFF、AVIF、PSD、PSB
- 上限: 1枚につき6,400万画素・1 GiBまで

RAWはカメラや圧縮方式によって対応が異なります。
