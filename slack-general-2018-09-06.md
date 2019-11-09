# 2018-09-06

|Time|Icon|Name|Message|
|---|---|---|---|
|09:01|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|Updated the Change Log <https://github.com/vivliostyle/vivliostyle.js/blob/master/CHANGELOG.md>|
|09:04|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|This is “2018.9.0-pre” version. I will push “2018.9.0" version when ready.|
|00:12|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|Before making the release version, I found a few bugs, related to writing-mode and page-progression-direction, that are critical for my current work (using Vivliostyle as ebook viewer). So today I will fix them first, and then will make the release version.|
|00:30|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|BTW, the version before TS conversion and after TS conversion are not a very small change. The module export/import things differ. So I’d like to change the version number of before TS conversion to “2018.8.0” and will use real release date (e.g. “2018.9.10") after TS conversion.|
|01:11|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|Or should we use incremental number rather than the date for the last digits (patch number), starting with 100 to avoid confusing with date, e.g., “2018.9.100”, “2018.9.101", etc.?<br>(and “2018.8.100” for the version before TS conversion)|
