# 2019-05-23

|Time|Icon|Name|Message|
|---|---|---|---|
|10:22|![](https://secure.gravatar.com/avatar/fe16627d598def67b736c8d88a9bb84d.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0019-72.png)|井二かける|ありがとうございます。なるほど、0, auto では上書きされてしまうのですね。盲点でした。ありがとうございます！|
|11:06|![](https://secure.gravatar.com/avatar/fe16627d598def67b736c8d88a9bb84d.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0019-72.png)|井二かける|FirefoxからPDF出力するとOpenTypeフォントもType3にならずちゃんと埋め込まれるようですが、この方法があまりメジャーじゃないっぽいのは、何か大きな罠があったりするんでしょうか？|
|17:17|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|FirefoxやSafariでもPDF出力できます。ただし、CSSでのページサイズの指定 `@page { size: ... } ` がPDF出力でのページサイズに反映してくれないのが使いにくいです。|
|00:13|![](https://avatars.slack-edge.com/2019-05-24/644899658256_b881ced82302fab28adf_72.jpg)|atusy|ちょっと話からズレますが，Chrome で吐いた PDF 中のフォントをGhostscript でアウトライン化できるので，macOS や InDesign 持ってない方向けのソリューションになるかも知れません．<br>Twitter では反響皆無だったんですが，どうでしょう？<br><https://blog.atusy.net/2019/05/23/outline-pdf-glyphs-by-gs/>|
|01:38|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|そういえば知人が同様のアプローチでPDF/X-1aに変換するツールを作っていました、アウトライン化までやってくれるかは確認してませんが <https://github.com/vibranthq/press-ready>|
|01:40|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|せっかくなので彼もこのSlackに召喚したいですね…|
|01:53|![](https://avatars.slack-edge.com/2019-05-24/644899658256_b881ced82302fab28adf_72.jpg)|atusy|お，凄い．ドキュメント見るとアウトライン化は要不要を自動判定してくれるみたいですね．オプションで判定を手動にもできるみたいです．|
