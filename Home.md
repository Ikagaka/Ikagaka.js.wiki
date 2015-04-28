# 伺か互換環境「如何か」

## 「如何か」とは
「いかがか」と呼びます。Webブラウザ上で動作する「伺か」互換環境です。

+ 最新のデモ - [デモページ](http://ikagaka.github.io/Ikagaka.demo/)
+ 議論 - [如何か開発スレッド うにゅう＠もどき板](http://uka.jpn.org/test/read.cgi/unyu/1416718339/)
+ 実装状況 - [ikadoc](https://github.com/Narazaka/ikadoc/)
+ 如何かの略歴 - [略歴様](http://www5f.biglobe.ne.jp/~nobml/sakura/ikaga2.html)
+ Twitter - [#ikagaka](https://twitter.com/hashtag/ikagaka?f=realtime)


## コンポーネント

如何かの実態は様々なコンポーネントの集合体です。

+ [NarLoader](https://github.com/Ikagaka/NarLoader) - JSでnarファイルを扱う
+ [Nanika](https://github.com/Ikagaka/Nanika) - JS栞にSHIORIリクエストを投げる
 + [NanikaDefaultPlugin](https://github.com/Ikagaka/NanikaDefaultPlugin) - SHIORIイベント定義
 + [NanikaDefaultEventDefinition](https://github.com/Ikagaka/NanikaDefaultEventDefinition) - SHIORIイベント定義
 + [Ghost.js](https://github.com/Ikagaka/Ghost.js) - JS栞へのインターフェース
 + [SakuraScriptPlayer.js](https://github.com/Ikagaka/SakuraScriptPlayer.js) - SakuraScript実行エンジン
   + [cuttlebone](https://github.com/Ikagaka/cuttlebone) - シェル描画エンジン


## JS栞

JavaScript環境へ移植された栞です。

+ 華和梨
 + https://github.com/Narazaka/kawari.js
 + https://github.com/Narazaka/kawari7.js
+ 文
 + https://github.com/Narazaka/aya5.js
+ YAYA
 + https://github.com/Narazaka/yaya.js
+ 里々
 + https://github.com/Narazaka/libsatori.js


## 標準化に向けて

コンポーネントの規格を標準化し公開することで再利用性、換装性を高める。

+ https://github.com/Ikagaka/Ikagaka.js/wiki/Ikagaka-1.0-API-Specifications
 + https://github.com/Ikagaka/Named.js/wiki/Ikagaka-Shell-API
 + https://github.com/Ikagaka/Ghost.js/wiki/Ikagaka-Ghost-API