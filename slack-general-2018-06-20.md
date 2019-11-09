# 2018-06-20

|Time|Icon|Name|Message|
|---|---|---|---|
|08:37|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|I restarted `#project-ts` work.|
|08:37|![](https://secure.gravatar.com/avatar/4bfb46cf7e0d60e07f9d685589e68267.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|Johannes Wilm|:+1:|
|11:25|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|API Reference, pull req by `@spring-raining`, merged, and removed the obsolete viewerapp.<br><https://github.com/vivliostyle/vivliostyle.js/blob/master/doc/api.md>|
|17:16|![](https://secure.gravatar.com/avatar/4bfb46cf7e0d60e07f9d685589e68267.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|Johannes Wilm|`@shinyu` based on that documentation, it seems that the document to be displayed needs to be available somewhere else on the internet. (SingleDocumentOptions =&gt; url). Would it be possible to instead of the url to provide the HTML code as a string directly? Maybe by means of a blob object URL?|
|03:49|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|As you guessed, `singleDocumentOptions.url` can be set a blob object URL. I haven't tried yet but I think that Vivliostyle doesn't load documents from plain HTML code.|
|03:51|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|The tiny snippet I wrote previously. <https://github.com/pentapod/tbf02-previewer/blob/master/index.html#L355-L375>|
