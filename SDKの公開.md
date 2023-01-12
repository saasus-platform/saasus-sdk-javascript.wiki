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

*　OAPIのapi定義ファイルも含まれているので、api側でapiが更新された場合は適宜generateして公開しなおしてください。