# 说明

阿里内部的工具包，主要对 roadhog、umi 使用者进行监控，收集数据，包括但不限于：gitconfig 信息(git登录用户名和邮箱)，莫名其妙被收集信息，哪怕不是很重要的信息，也会让人很反感。设置环境变量 `$ ALI_MONITOR=none` 可以规避向阿里服务器发送个人信息，在 roadhog 中即修改 `package.json` 中的 `scripts` 属性：

```
{
  "scripts": {
    "dev": "cross-env BROWSER=none PORT=8900 DISABLE_ESLINT=1 ALI_MONITOR=none roadhog dev"
  }
}
```