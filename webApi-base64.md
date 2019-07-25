# base64加解密
&emsp;&emsp;最近在做项目的时候遇到需要使用base64对数据进行加解密的功能，故而查阅了一下js针对base64加解密的方法，在网上发现了很多方法以及插件，现整理分享一下，主要用于自我知识累计，各位看官可根据个人需要选择使用。有更好的方法也欢迎各位大佬交流分享，不喜勿喷。
## base64加解密方法
1. [vue中js-base64插件的使用](#vue)
2. [浏览器window自带方法atob,btoa](#window)
## <a name='vue'>vue中js-base64插件的使用</a>
1. 引入js-base64插件
```cmd
npm install --save js-base64
```
2. 使用方法
```javascript
// 引入base64插件
var Base64 = require('js-base64').Base64
// 加密方法
var str1 = Base64.encode(str)
// 解密方法
var str = Bsde64.decode(str1)
```
## <a name='window'>浏览器window自带方法atob,btoa</a>
atob,bota 是收纳于[MDN window API](https://developer.mozilla.org/zh-CN/docs/Web/API/WindowBase64/atob)的浏览器自带方法，无需第三方插件的支持，绝大多数主流浏览器都支持该方法，IE浏览器10及10以上支持该方法，10以下不支持该方法。
1. 优点
  - 无需引入第三方插件
2. 缺点
  - 仅支持英文base64直接加解密，暂不支持中文直接加解密，中文加解密需要做一些额外处理
### 方法
```javascript
// 支持中文加解密处理方式
// 加密
var a = btoa(encodeUrlComponent(str))
// 解密
var b = decodeUrlComponent(atob(a))
```
以上的方法确实可以做到对中文进行base64加解密，但是对于直接将中文加密未base64的编码解密将会出现乱码。只能做到曲线救国的用处。