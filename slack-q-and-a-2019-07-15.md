# 2019-07-15

|Time|Icon|Name|Message|
|---|---|---|---|
|02:30|![](https://secure.gravatar.com/avatar/698cc14290c3976fdd9f0a23494b87c1.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0012-72.png)|田嶋　淳|Perl内からMacのターミナル経由でVivliostyleを立ち上げてEPUBを表示するようにしたのですが、CSS追記の一部が消えてしまい、有効にならない現象が出ています。具体的には@pages:firstでノンブルを表示させないための指定「@top-left {content: '';}」が、「@top-left {content: ;}」になってしまう感じです。エスケープ処理関係かなと思うのですがどうやっても回避できない感じでした。なお、@もそのままでは消えていましたが、こちらはバックスラッシュを入れることで回避できました。|
