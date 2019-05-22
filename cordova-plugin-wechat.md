# cordova-plugin-wechat
结合自己在开发中遇到的问题总结，方便下次开发遇到同样的问题能快速找到解决方案，有遇到相同为题可作为参考
## 实现功能
- 检查微信是否安装
- 实现微信登录
- 实现资源分享至微信
## 前期准备
1. [微信开放平台](https://open.weixin.qq.com)注册，绑定应用以及获取appid，详情参考[官方文档](https://open.weixin.qq.com/cgi-bin/showdocument?action=dir_list&t=resource/res_list&verify=1&lang=zh_CN)
2. 安装cordova-plugin-wechat
```bat
cordova plugin add cordova-plugin-wechat  --variable wechatappid=YOUR_WECHAT_APPID
```
安装过程中如果包以下错误：

![](http://www.sides.top/public/img/cordova-plugin-statusbar-install.png)

解决方法：
```bat
npm install semver
cordova plugin add cordova-plugin-wechat  --variable wechatappid=YOUR_WECHAT_APPID
```
## 实现功能

1. 检查是否安装

参考：Git中cordova-plugin-wechat官方文档->[cordova-plugin-wechat](https://github.com/xu-li/cordova-plugin-wechat)
