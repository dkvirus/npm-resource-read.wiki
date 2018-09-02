# 说明

node 原生自带的工具包，有很多方法蛮实用的。

# 示例

## 1. util.inspect()

有时候对象层级很深，而我们只想查看指定层级的内容，可以实用 uitl.inspect() 方法。

```
const util = require('util')

const obj = { name: 'dkvirus', sex: 'male', detail: { sister: 2 } }
console.log(util.inspect(obj, { depth: 0 }))
```

## 2. util.format()

类似 printf 方法。

%s 表示字符串，%n 表示数字，占位符。

```
const util = require('util')

util.format('%s:%s', 'foo', 'bar', 'baz'); // 'foo:bar baz'
```

