# <a name="Introduce">介绍</a>
本文将介绍 wdxx-ui 的安装方式和基本的使用用法。
## <a name="Start"></a><a name="Ready">前期准备</a>
该ui主要用于移动端开发，依赖vuex，vue-router实现弹出层的关闭。使用该组件前需要先安装vuex，vue-router,并将以下代码粘贴至对应文件代码中
1. 安装vuex
```bat
npm install vuex --save
```
2. 安装vue-router
```bat
npm install vue-roter --save
```
3. 在项目src目录下新建store/index.js文件，并复制以下代码
```js
// ... 代表其余自定义的Vue全局状态管理变量（参考vuex官方文档）
import Vue from 'vue'
import Vuex from 'vuex'
Vue.use(Vuex)
const state = {
  back: null,...
}, getters = {
  back(state) {
    return state.back
  },...
}, mutations = {
  back(state, val) {
    state.back = val
  }, ...
}
export default new Vuex.Store({
  state,
  getters,
  mutations
})
```
4. 在项目src目录下新建router/index.js文件，并复制以下代码
```js
// ... 代表路由详情（参考vue-router官方文档）
import Vue from 'vue'
import Router from 'vue-router'
Vue.use(Router)
const router = new Router({
  routes: [...]
})
router.beforeEach((to, from, next) => {
  let back = store.getters.back
  if (back && typeof back === 'function') {
    back()
    next(false)
  } else {
    next()
  }
})
```
4. 在项目src目录中main.js文件中引入vuex,vue-router，代码如下：
```js
import Vue from 'vue'
import store from '@/store'
import router from '@/router'
new Vue({
  el: '#app',
  store,
  router,
  components: { App },
  template: '<App/>'
})
```
## <a name="Install">安装</a>
当前仅支持npm安装方式安装。
```bat
npm install wdxx-ui --save
```
## <a name='LeadIn'>引入wdxx-ui</a>
在项目src目录中main.js文件中添加如下代码：
```js
import Vue from "vue"
import wd from "wdxx-ui"
Vue.use(wd)
```
以上代码实现了ui完整引入，值得注意的是，和大多数ui组件一样，样式代码需要单独引入，引入方法，在main.js中添加如下代码：
```js
import from 'wdxx-ui/libs/index.css'
```
# <a name="Components">组件</a>
基础组件的使用介绍，包括[Form表单](./#form)、[layOut布局](./#layOut)、[数据展示](./#dataShow)等等
## <a name="Form">Form</a>
Form表单常用组件的使用方法
### <a name="Input">Input</a>


