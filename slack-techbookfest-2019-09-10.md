# 2019-09-10

|Time|Icon|Name|Message|
|---|---|---|---|
|11:16|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|そういえば技術書典 7 の今回の売り子は村上さんとはるさめさんでしょうか？<br>もし人員が不足するようであれば立候補します。<br>いま技術書典 7 の一般入場整理券を購入しようとしてるのですが、売り子 = サークル参加するならやめておきます。<br>足りてるようであれば一般入場でゆきます。|
|12:29|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|<https://github.com/akabekobeko/env-create-book> で脚注に対応しました。<br>remark-parse 標準機能を利用しています。今後も不定期更新する予定ですので tbf07-draft で参考にする場合は一応、最新をチェックするようにしてください。<br><br>ちなみに remark-parse の脚注は HTML 全体のものがまとめて末尾に出力されるため、vivlio-savepdf (Vivliostyle) でページ分割されると同一ページにならないようです。<br><br>これを CSS の指定とかで対応づける方法はありますかね？|
|12:32|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|記述書典の売り子、今回もするつもりでいます。|
|12:32|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|理想としては<br><br>• Markdown 上の注釈記法はそのまま<br>• HTML の脚注も remark-parse による末尾出力のまま<br>• HTML の id/class か CSS の指定で Vivliostyle レンダリングされたページ単位内に対応づけられる<br><br>です。|
|12:33|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|ありがとうございます。はるさめさんも確定でサークル枠二名が埋まると思いますので、一般枠で整理券を購入します。|
|12:37|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|文章だとわかりにくいですが、実際に最新の <https://github.com/akabekobeko/env-create-book> でビルドされた HTML と vivlio-savepdf のプレビューを見ると理解しやすいと思います。|
|13:45|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|すいません遅くなりました！基本的にhyperlinkは入稿時にURLのみの脚注になりますが、こちらの形式で書くことでMarkdownでも脚注に対応できます <https://www.markdownguide.org/extended-syntax/#footnotes>|
|15:06|![](https://avatars.slack-edge.com/2019-06-22/674537731207_65d60a0f5a770df7a1a0_72.png)|小形克宏|村上さん、akabekoさんのコメントに対応しました。ご確認ください。<br><https://www.dropbox.com/s/5q2b02e45ne9xy4/ogata.zip?dl=1><br><br>SourceTreeを使ってGitHubの方にプッシュしようとしたのですが、パーミッションがないと怒られます……。残念。<br><blockquote>Pushing to <https://github.com/spring-raining/tbf07-draft><br>remote: Permission to spring-raining/tbf07-draft.git denied to ogwata.<br>fatal: unable to access '<https://github.com/spring-raining/tbf07-draft/>': The &gt; &gt; requested URL returned error: 403</blockquote>|
|15:57|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|確認しました。 `pre-wrap` の説明が加わってよかったです。|
|16:15|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|GitHubにプッシュできないのは `@spring-raining` さんだけ書き込みできるリポジトリだからで、そのような場合には、 `@akabeko` さんがしてるようにプルリクエストをして、それをマージするのを `@spring-raining` さんにお願いすることです。あるいは、投稿者がみんな直接書き込めるようにしてもらえるといいかもしれません。|
|00:00|![](https://secure.gravatar.com/avatar/698cc14290c3976fdd9f0a23494b87c1.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0012-72.png)|田嶋　淳|技術書典当日のスケジュールについてなにか決まっておりますでしょうか？店番の交代に入ることなどを考えているのですが、入場整理券を買う必要があるようでしたら早めに押さえた方がよさそうかなと。|
|00:02|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|昨晩の話だと、売り子は村上さんとはるさめさんが担当するそうですので、私は一般入場整理券を購入しました。|
|00:03|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|サークル枠でなくても手伝えることがあれば、その旨、連絡ください。|
|00:05|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|開場後の午後に食事などで売り子を交代する、などの段取りは決めておいたほうがよいですね。|
|00:45|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|通常リンクが URL のみの脚注となる場合、脚注の元にも `脚注される用語 [1]` や `脚注される用語 [*]` のような感じで脚注があることを示す記号は表示されるのでしょうか？<br><br>もし表示されるようであれば、脚注機能としては必要十分なので現状のままにしようと思います。|
|01:49|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|はい、CSSのみの対応で実現可能です🙆|
|01:52|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|そうですね、村上さんの助言通り一度リポジトリをフォークしてからプルリクエストを作成する方法でお試しください！|
|01:54|![](https://avatars.slack-edge.com/2019-05-15/624511073651_25909952cd7a069ceed2_72.png)|akabeko|ありがとうございます。では現状維持でゆきます。<br>もちろん、誤字脱字など明確に修正すべき部分があれば対応します。|
