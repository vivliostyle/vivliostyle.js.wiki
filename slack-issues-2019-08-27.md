# 2019-08-27

|Time|Icon|Name|Message|
|---|---|---|---|
|08:02|![](https://secure.gravatar.com/avatar/698cc14290c3976fdd9f0a23494b87c1.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0012-72.png)|田嶋　淳|ブロック全体に対してdivでtext-indentを指定した際に、改ページ後の表示で指定が効かなくなる現象を観測しました。バージョンはvivliostyle-js-2019.1.105、ChromeでもFirefoxでも出ている症状のようです。なおEPUBのプレビューです。同じclassに指定したpadding-top指定は効いています。|
|08:29|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|現象確認しました <https://vivliostyle.github.io/vivliostyle.js/viewer/vivliostyle-viewer.html#x=https://output.jsbin.com/didekuj><br><br>かなり前からあるバグで、今まで気がつかなかったようです。<br>text-indentは継承プロパティですが、外側のブロックに指定して継承させるという使われ方はあまりしないで、 `p { text-indent: 1em }` のように段落要素に直接指定することが多いからかなと思います。<br>報告ありがとうございます!|
|08:49|![](https://secure.gravatar.com/avatar/698cc14290c3976fdd9f0a23494b87c1.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0012-72.png)|田嶋　淳|はーい、直ると嬉しいです。よろしくお願いいたします。|
|09:23|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|<https://github.com/vivliostyle/vivliostyle.js/issues/548>|
|09:28|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|<blockquote>はーい、直ると嬉しいです。よろしくお願いいたします。</blockquote>とりあえずHigh priorityにしておきました: <https://github.com/vivliostyle/vivliostyle.js/projects/5#card-25671483>|
|11:52|![](https://secure.gravatar.com/avatar/98b698d47526f827586a7f3946607ef4.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0007-72.png)|Satoshi Kojima|なるほどそんな風に `text-indent` 指定しちゃうのもアリなんですね…！（段落字下げではよく使いますが、外側のブロックでやろうと思ったことがありませんでした）|
