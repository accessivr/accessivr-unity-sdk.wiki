Welcome to the AccessiVR Unity SDK wiki!

# Install

Unity package を下記よりダウンロードして、使用するプロジェクトにインストールしてください。
https://github.com/accessivr/accessivr-unity-sdk/releases

# Usage

## 接続準備

AccessiVR ではトラッキングした情報をサーバーにて解析するため、認証のためアクセスキーとシークレットキーが必要です。
AccessiVR管理画面より、アプリケーションを作成後、アプリケーション詳細画面からアクセスキーとシークレットキーを取得してください。

`Window -> AccessiVR -> Setting` から入手したキーを入力して設定ファイルを作成してください。
設定ファイルは `AccessiVR/Resources/AccessiVR/setting` に出来ます。

## オブジェクトへの視線を解析する

### トラッキングしたいメッシュに対して、ObjectTracker コンポーネントを追加します。 

ObjectTracker コンポーネントの Object Id を設定します。  
ここで設定する Object Id が管理画面の3Dオブジェクトの ID になるので、ユニークな名称をつけてください。  
（もし、重複した場合はデータが混ざってしまいます）

### MeshTracker コンポーネントを設定します。

Search Create ボタンを押すことで自動で Mesh が付いている GameObject に対して設定を行います。  
（現在、自動設定のみですが、後ほど手動でも設定出来るようになる予定です。）

Mesh ごとの ID は GameObject の名前で自動設定されますが、手動で変更することも可能です。

### カメラに ObjectEyeRaycaster コンポーネントを追加します。

以上でオブジェクトトラッキングの設定は完了です。

### オブジェクトファイルの書き出し

管理画面からオブジェクトへの視線を解析するために、ObjectTracker コンポーネントから、管理画面にアップロードするファイルを書き出します。  
Export Object ボタンを押すと Unity プロジェクトの中に、`[ObjectId]_object.json` というファイルが書き出されます。  
そのファイルを管理画面よりアップロードしてください。

オブジェクトファイルは ObjectTracker コンポーネントごとにはき出す必要がありますが、全部の解析したい Mesh を一つのコンポーネントでまとめてしまうとオブジェクトファイルの書き出しに時間がかかってしまうので、細かく分けることをおすすめします。

## 360°ビデオの視線を解析する

### VideoEyeTracker コンポーネントを追加

VideoAnalyzer コンポーネントに video id を設定します。

### VideoObserver コンポーネントを追加

Video の状態を監視するため VideoObserver コンポーネントを追加します。  
MovieTextureObserver がデフォルトで存在しますが、MovieTexture では機能不足なため、満足な解析が出来ないと思われるので、Unity で比較的よく使われている AVPro Video と EasyMovieTexture 用のコンポーネントが存在します。  
各 Asset が存在しない場合にはエラーになるので、`AccessiVR/Scripts/video` の中に拡張子を変更してあるので、使用する際には拡張子を `.cs_` から `.cs` に変更してお使いください。  
＊ Unity5.6 で追加される VideoPlayer は対応予定です。

#### AVPro Video の場合

MediaPlayer コンポーネントが付いている GameObject に AVProVideoObserver コンポーネントを追加します。

#### EasyMovieTexture の場合

MediaPlayer Ctrl コンポーネントが付いている GameObject に EasyMovieTextureObserver コンポーネントを追加します。