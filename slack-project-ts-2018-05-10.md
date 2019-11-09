# 2018-05-10

|Time|Icon|Name|Message|
|---|---|---|---|
|10:03|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|反応遅くてすみません、#416についてですがLebabの変換自体はコードの内容自体を変えるものではないので、変換結果のうち問題のある部分を手動で修正する方法で問題ないと思います|
|10:13|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|`for-each`の変換は、パフォーマンスへの影響もありそうな変更なので少し様子を見たほうがいいかな、と思います|
|10:13|![](https://secure.gravatar.com/avatar/1ac180f0868137292905c311b5fff781.jpg?s=72&d=https%3A%2F%2Fa.slack-edge.com%2Fdf10d%2Fimg%2Favatars%2Fava_0021-72.png)|spring-raining|Closure Compilerによるコンパイルの段階で最適化されるのかもしれませんが|
|13:40|![](https://avatars.slack-edge.com/2018-04-27/354445776386_e258f5ed5ba887b08668_72.jpg)|shinyu|ありがとう。では、 `for-each` 変換は無しにして、それ以外は変換結果のうち問題のある部分を手動で修正する方法でいきますね。|
