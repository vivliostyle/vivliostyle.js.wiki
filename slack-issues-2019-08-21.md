# 2019-08-21

|Time|Icon|Name|Message|
|---|---|---|---|
|01:58|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|Print layout broken on Chrome 77 (Beta) and 78 (Canary) <https://www.dropbox.com/s/o84thz7widjzw5p/Screenshot%202019-08-22%2010.53.52.png?dl=0> with vivliostyle-viewer: <https://vivliostyle.github.io/vivliostyle.js/viewer/vivliostyle-viewer.html#b=https://vivliostyle.github.io/vivliostyle_doc/ja/vivliostyle-user-group-vol1/index.html&amp;renderAllPages=true&amp;f=epubcfi(/6!)>|
|02:01|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|I also reproduced them. It seems this bug appears when we use footnotes and negative margin box in the same page.|
|02:05|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|Bug around floating element?|
|03:22|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|<https://github.com/spring-raining/tbf06-draft/blob/d86ce773bc9d43e49ff17703322e6391faa4ade4/style/_page.styl#L240-L244><br>seems big (negative) margin+padding causes problem. 10000px→200px will be a workaround.|
