# 環境設定手順

まずNode.jsの環境を準備しておいてください（省略）

プロジェクトドライブ上で　yarn を実行してノードのモジュールをダウンロードします
まず yarn をインストール
<pre>
$ npm install yarn -g
$ yarn
</pre>
# 起動方法　

プロジェクトのドライブに package.json があり "scripts"にある"http-server"を実行させます
<pre>
  "scripts": {
    "http-server": "http-server -o -d false -c 0"
  },
</pre>

プロジェクトのドライブで npm run http-server を実行します

<pre>
ThisPC:blocklyPenguin$ npm run http-server

> blocklyPenguin@1.0.0 http-server /Users/blocklyPenguin
> http-server -o -d false -c 0

Starting up http-server, serving ./public
Available on:
  http://127.0.0.1:8080
  http://192.168.10.203:8080
Hit CTRL-C to stop the server

</pre>

と表示があり ブラウザで  http://127.0.0.1:8080 が開くのですが　not found と表示されますが、これは無視してください。

改めてブラウザで  http://192.168.10.203:8080 を開くと動作します。

画面のガイダンス通り
<pre>
①ブロックを並べる、もしくはコードを打ち込む(あるいは、サンプルコード　ボタンを押す)
②コードに変換ボタンを押す
③コードを実行ボタンを押す
</pre>
と操作してください。