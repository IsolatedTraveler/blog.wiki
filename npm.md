# <a name="NpmPublicPackage">包发布</a>
1. <https://www.npmjs.com> npm网站建立自己的账号
2. 注册完毕，回到我们的电脑。Windows直接cmd到命令行，登陆npm网站账号
```bat
npm login 
```
3. 新建一个文件夹，cmd进入该文件夹，初始化npm package项目
```bat
cd url
npm init
```
4. 配置完毕后，编写自己的代码
5. 回到顶层目录执行发布命令
```bat
cd ..
npm publish MyPackageName
```
## 注意事项
1. 包删除后24小时内不能上传同名的包
