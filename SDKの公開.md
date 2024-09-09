## npm moduleの公開方法
### 公開するファイルの作成
```
npm run clean
npm run build
```
distフォルダの中にSDKのbundleファイルと型ファイルが生成されます

### npm moduleのバージョンアップデート
必要に応じて選択  
```
> npm version major
# v1.0.0 から v2.0.0 へ変更

> npm version minor
# v1.0.0 から v1.1.0 へ変更

>npm version patch
# v1.0.0 から v1.0.1 へ変更
```

上記のいずれかを実行することでpackage.jsonのバージョンが更新され、更新に伴いコミットが自動的に実行されるので適宜pushしてください(変更ファイルが残っている状態だとエラーが発生します)

### 公開方法
Github上でリリースタグを切ると自動的に公開されるようGithub Actionで設定しています。
また、```npm publish```コマンドでコマンドラインから公開することも可能です。  

＊OAPIのapi定義ファイルも含まれているので、api側でapiが更新された場合は適宜generateして公開しなおしてください。

### リリース手順
1. APIがリリースされるとPull requestsに最新のプルリクが作成される
1. 最新のプルリクのコミットに対して `npm moduleのバージョンアップデート`の方法で更新してプッシュする（20240909現在はローカル）
1. プルリクのタイトルをリリースバージョン名してマージ
1. main ブランチから、 Relese のタグを切る ( ex. v1.8.1 )
    1. tagを入力 ( ex. v1.8.1 )
    1. Release titleを入力 ( ex. v1.8.1 )
    1. Targetをmain
    1. Generate release notesをクリック
    1. 生成されたメッセージの最後をチェック
    1. Full Changelogが意図したものになっているか確認 ( ex. v1.8.1...v1.8.2 )
    1. Set as the latest release をチェック
    1. Publish release を押す！
1. prod 環境で動作確認をする

