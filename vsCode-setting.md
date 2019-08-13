# vsCode用户自定义配置

ctrl+shift+P 打开命令窗口，通过命令修改配置，常见命令如下：
| 命令 | 快速查找 | 功能 |
| :------ | :------ | :------ |
| open Raw Default Settings | dsettings | 打开系统默认配置文件，查看系统默认配置 |
| open user Settings | usettings | 打开用户配置界面，在该界面配置用户默认配置，也可点击Features->Terminal->edit in settings.json进行文本编辑更改配置 |
| configure user Snippets | snippets | 自定义用户片段 |

## 代码片段
代码片段是一种模板，可以更轻松地输入重复的代码模式
### 代码片段详解
```json
{
    "For Loop": {
        "scope": "",
        "prefix": [
          "for",
          "for-const"
        ],
        "body": [
          "for (const ${2:element} of ${1:array}) {",
          "\t$0",
          "}"
        ],
        "description": "A for loop."
    }
}
```
在上面的例子中：
- “For Loop”是片段名称。如果没有description提供，它将通过IntelliSense显示。
- scope 作用域，描述改代码片段在那些语言中生效，以,分割各语言，为空表示匹配所有文本
- prefix定义一个或多个在IntelliSense中显示片段的触发词。子串匹配是在前缀上执行的，因此在这种情况下，“fc”可以匹配“for-const”。
- body是一行或多行内容，在插入时将作为多行连接。新行和嵌入式选项卡将根据插入代码段的上下文进行格式化。
- description 是IntelliSense显示的代码段的可选描述。
### 常用代码片段