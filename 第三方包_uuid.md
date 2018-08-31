# 说明

生成随机数字符串。uuid 有好几个版本，每个版本生成随机数的机制都不同，用法也不尽相同。uuid 是第三方包，使用前需要先安装：`$ npm install uuid`。

# 示例

uuid.v4 版本，使用最简单，其它版本的 uuid 用法参见 [uuid-document](https://npm.taobao.org/package/uuid)

```
const uuidv4 = require('uuid/v4');
uuidv4(); // ⇨ '10ba038e-48da-487b-96e8-8d3b99b6d18a'
```