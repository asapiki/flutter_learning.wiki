前提として、
* firebase consoleでプロジェクトを作成済み
* firebaseのプロジェクトにGoogle認証を使うandroidアプリを登録済み

# FirebaseProject
## フィンガープリント登録
ターミナルで以下を実行し、証明書のフィンガープリントを取得する
```
(debug用)
$ keytool -list -v -alias androiddebugkey -keystore ~/.android/debug.keystore
(release用)
$ keytool -exportcert -list -v -alias <your-key-name> -keystore <path-to-production-keystore>  

証明書のフィンガプリント:
	 SHA1: (SHA1のフィンガープリント)
	 SHA256: (SHA256のフィンガープリント)
```

firebase consoleにアクセス  
→ギア⚙マーク   
→プロジェクトを設定  
→Google認証を行うアプリ  
→フィンガープリントを追加  
で取得した2つのフィンガープリントを追加する。

## Sign-in method有効化

firebase consoleにアクセス  
→左メニューのAuthentication  
→Sign-in methodタブ  
→プロバイダGoogleを有効化

## Google APIsのOAuth同意画面設定

https://console.developers.google.com/apis/dashboard にアクセス  
→プロジェクトを選択  
→アプリに紐づくプロジェクトを選択  
→左メニューのOAuth同意画面  
→内部または外部でお好きな方を選択し作成  
→サポートメールを入力  
→保存

# コード
## パッケージインストール
pubspec.yaml
```
dependencies:
  google_sign_in: any  # add
  firebase_auth: any  # add
```

ターミナルで`$ flutter pub get`

## ログイン処理
https://pub.dev/packages/firebase_auth#use-the-plugin を参照  
StatefulWidgetにFirebaseUserをもたせておいて、nullのときはログイン画面、非nullのときはメイン画面を表示する。  
ログイン画面にログインボタンを配し、押下時に_handleSignIn()を呼び出してFirebaseUserが返ってきたらsetStateでWidgetにもたせたFirebaseUserにセットする。

# 参考
https://pub.dev/packages/firebase_auth
https://developers.google.com/android/guides/client-auth
