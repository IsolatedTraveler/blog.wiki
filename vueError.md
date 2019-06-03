# vue常见错误
开发中遇到的vue错误整理
##  !!vue-style-loader!css-loader?{"sourceMap":true}
- 原因：缺少样式加载插件，或样式加载插件构建有问题
- 解决办法：
  1. 检查是否使用以下样式却为引用样式解析器
    + 必须引用的样式解析器  npm install -D style-loader css-loader
```bat
    + sass    npm install -D sass-loader
    + less    npm install -D less-loader
```
  2. 检查是否使用样式分发管理 npm install -D sass-resources-loader
  3. 以上无问题的情况下重新构建样式解析器 npm rebuild node-sass
  4. 如还不能解决，欢迎交流开发
