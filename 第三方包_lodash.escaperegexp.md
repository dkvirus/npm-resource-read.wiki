# 说明

转义正则表达式，有一些符号需要转义，如 `[` 在正则表达式里要写成 `\[`，手动修改太麻烦，这个方法还是很良心的，函数式编程，给它传个字符串，它处理好返回给你一个字符串，简单。第三方库使用前先安装：`$ npm install lodash.escaperegexp`。

# 示例

```
const escapeRegExp = require('lodash.escaperegexp');

const result = escapeRegExp('[lodash](https://lodash.com/)');
console.log(result);        // \[lodash\]\(https://lodash\.com/\)
```