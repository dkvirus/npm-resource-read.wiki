# 说明

`chalk` 包可以在终端(tty)中打印有颜色的字体，`ansi-html` 包可以将对应有颜色的字翻译成 html 代码。第三方包使用前先安装：`$ npm install ansi-html`。

# 示例

```
var chalk = require('chalk');
var ansiHTML = require('ansi-html');

var str = chalk.bold.red('foo-bar');
console.log('[ANSI]', str)
console.log('[HTML]', ansiHTML(str));
```

e.g.

![ansi-html.png](https://github.com/dkvirus/npm-resource-read/wiki/images/ansi-html.png)