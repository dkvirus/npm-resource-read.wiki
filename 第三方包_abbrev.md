## 说明

命令简写处理，挺实用一个工具。

使用前先安装 `$ npm install abbrev`。

## 示例

```
const abbrev = require("abbrev");

const abbrevs = abbrev('install', 'init');
console.log(abbrevs);

/**
{ ini: 'init',
  init: 'init',
  ins: 'install',
  inst: 'install',
  insta: 'install',
  instal: 'install',
  install: 'install' }
*/
```