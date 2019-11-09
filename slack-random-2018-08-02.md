# 2018-08-02

|Time|Icon|Name|Message|
|---|---|---|---|
|21:46|![](https://secure.gravatar.com/avatar/4bfb46cf7e0d60e07f9d685589e68267.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|Johannes Wilm|`@shinyu` Have you checked whether pagedmedia works beyond things that can be achieved with multi col design?|
|01:13|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|I’m testing paged.js with the CodePen <https://codepen.io/MurakamiShinyu/pen/WKJYWo> forked from the last one in the article <https://www.pagedmedia.org/pagedjs-sneak-peeks/> .|
|01:52|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|Some interesting points:<br>- Named pages (css-page-3) are available and different page sizes can be  specified.<br>- At each page break, paragraph splits into two p elements (same as Vivliostyle). Some problems remain, e.g. `p::first-line` is applied to the 2nd split p’s first line, but they will be fixed easily.<br>- CSS rules are applied to the converted DOM. Therefore, when the section.part is direct child of body element in the source HTML, the selector `body &gt; section.part` does not work, and `body&gt;div&gt;div&gt;div&gt;div&gt;div&gt;section.part` works.|
