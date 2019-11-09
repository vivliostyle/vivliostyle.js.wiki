# 2019-07-16

|Time|Icon|Name|Message|
|---|---|---|---|
|08:10|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|「Perl内から…」ということで、vivliostyle-viewer のURLのパラメータをその処理系での文字列表現にしていて引用符のエスケープがうまくいっていないと推測します。<br>CSSの記述を、ファイルに書かないで、URLのパラメータで渡す場合、URLに直接書けない文字は「%XX」で表します。シングル引用符 ' は「%27」と書くことができます。これでできないでしょうか？|
|11:53|![](https://secure.gravatar.com/avatar/698cc14290c3976fdd9f0a23494b87c1.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0012-72.png)|田嶋　淳|なるほど。明日試してみます。|
|05:00|![](https://secure.gravatar.com/avatar/698cc14290c3976fdd9f0a23494b87c1.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0012-72.png)|田嶋　淳|うまくいったようです。ありがとうございます。|
