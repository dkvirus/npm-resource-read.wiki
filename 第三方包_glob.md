# 说明

glob 可以找目录下指定后缀的文件，如下目录结构想要找所有 `.png` 结尾的文件就可以使用 glob，通过通配符 `*` 表示文件名。`*.png` 表示以 `.png` 结尾的文件。

```
|-- root
  |-- demo1.png
  |-- demo2.png
  |-- demo3.txt
```

# 示例

将 `/Users/dkvirus/Documents` 目录下所有以 `.pdf` 结尾的文件找出来。 

```
var glob = require('glob')
var path = require('path')

glob(path.resolve('/Users/dkvirus/Documents', '*.pdf'), function (er, files) {
    if (er) console.log(er)
    console.log(files) 
})

/**
[
 test.pdf
]
*/
```