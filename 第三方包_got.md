# 说明

一个极简的 http 请求库，收到 request 库的启发。可用于 node、浏览器多端。（那岂不是和 axios 差不多了？）

# 示例

请求地址不指定协议，默认用 https 协议。更多内容见 [官方文档](https://npm.taobao.org/package/got)。

```
const got = require('got');

async function start () {
    const response = await got('sindresorhus.com');
    console.log(response.body);   // html 代理
}

start();
```