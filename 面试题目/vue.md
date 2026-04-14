## vue 理解 

**介绍**：流行的 js 前端框架 ，关注核心是 Mvc 模式中的视图层，渐进式 



**组件化**:   将图形，非图形各种逻辑抽象成一个统一个 概念（组件） .vue 

1. 降低整个系统的耦合度
2. 调试方便 
3. 提高可维护度 



**MvvM  数据驱动**：

model : 处理业务逻辑和数据存储 

view：显示数据 用户交互

viewModel 中介 model 中数据 转换成 view 可以使用的格式，并处理来自view 的用户输入



**指令系统:** 

v-  前缀特殊属性作用，当表达值改变时，将响应式的作用于dom 

vue编译  会将 指令系统转换成 render 函数 

**render 函数** ：用于创建 虚拟dom 的函数  （在 vue 还有 react 中 将 组件模板或者 jsx 转换为 dom 结构，进行高效的diff 算法 还有真实 dom 更新 ）

```js
//自定义 v- 指令 
//main.js 
//注册 v-lazy 全局指令 

app.directive("lazy",{
    //节点挂载完成后进行调用 
    mounted(el,binding){
        // el 为指令绑定的元素 ， binding 就是值 “imgSrc”
      useIntersectionObserver(el, ([{ isIntersecting }]) => {
      //判断当前监听元素是否进入视口区域
      if (isIntersecting) {
        el.src = binding.value;
        //在监听的图片第一次完成加载后就停止监听
        stop(); // 防止重复监听
      }
    });
  }
})

v-lazy=“imgSrc” 将真实的imgSrc

或者 封装在其他文件夹中 防止 main.js 过于臃肿

// src/directive/index.js
import { useIntersectionObserver } from "@vueuse/core";
// 封装插件
export const lazyPlugin = {
  install(app) {
    app.directive("lazy", {
      mounted(el, binding) {
        el.src = "@/assets/images/default.png"; 
        const { stop } = useIntersectionObserver(el, ([{ isIntersecting }]) => {
          if (isIntersecting) {
            el.src = binding.value;
            stop();
          }
        });
      },
    });
  },
};

//main.js  
app.use(lazyPlugin);   
```



**与传统开发区别** 

不进行dom节点的操作  vue 使用双向绑定 使dom 节点跟试图绑定后

通过 修改变量的值 进行控制 dom 节点 的各类属性 



#### 虚拟dom 就是一个js 对象  对象有自己的属性 class style key  减少 真实dom 的操作 

useroute 还有 userouter 的区别 

route  就是 获取 路由参数 params  query path 

### **`route` 对象的常用属性**

| 属性       | 说明                         | 示例（访问方式）   |
| :--------- | :--------------------------- | :----------------- |
| `params`   | 动态路由参数（`/user/:id`）  | `route.params.id`  |
| `query`    | URL 查询参数（`?name=John`） | `route.query.name` |
| `path`     | 当前路径（`/user/123`）      | `route.path`       |
| `hash`     | URL 哈希（`#section`）       | `route.hash`       |
| `fullPath` | 完整路径（含查询和哈希）     | `route.fullPath`   |

router 

跳转 前进 后退  push replace 



## vue与react对比



**相同点：** 组件化  ，都支持服务器端渲染， 虚拟dom， mvvm  ，都有构建工具 

react 没有内置的响应式系统 jsx 就是 js xml 可以拥有 类似 编写 html的 结构 



react 组件就是函数 编写组件的语法 就是 jsx   

vue 组件是 对象 

**区别 ：** 

1. react  单向数据流  vue 双向数据流
2. react  使用回调函数进行通信， vue 子传父 使用的是 事件和回调函数通信

​	prop 传参 

​	或者 使用 useContext  Context.Provider 的所有子组件 都可以收到

​	3. 

```
react 父传子

//父组件
export const Context = React.createContext<String>('')
<Context.Provider value={'context传值'}>
      <div>
       <ChildB></ChildB>
      </div>
</Context.Provider>
//子组件 
const title = useContext(Context)

//子传父  通过传递回调函数作为 prop 

// 子组件 
interface ChildAProps {
    title?: string
    call?: (param: string) => void
}
const ChildA: React.FC<ChildAProps> = ({title, call}) => {
    return <div onClick={()=>{
        call && call('回传参数')
    }}>这是ChildA {title}</div>
}
// 父组件 
<ChildA call={(v)=>{
         console.log(`子组件传过来的值 ${v}`)
}}></ChildA>

```



**diff 算法不一样 ：** 

react 主要使用的是 diff 队列 中保存需要更新哪些dom ，得到 patch 树 ，再进行统一更新 

vue  使用双向指针，边对比，边更新dom   



#### diff 算法 

1. 虚拟dom 比较 
2. 同层级比较和优化策略 
   - 同层
   - 双向遍历
3. 移动节点 更新节点，新增删除节点 
4. 差异patch记录 和 批量更新



## spa 单页应用



熟知的js 框架如 react vue angular 都是 spa 

动态重写 当前页面 与用户交互 避免页面之间切换打断用户体验 ，不需要重新加载整个页面 



**spa组成：** 一个主页面 还有多个页面片段 

**路由模式：**

-  hash模式 ：通过监听url 中的 hash 来进行路由跳转  

- history模式 ： 主要核心 浏览器 历史记录 （添加，修改当前）



**seo 优化** 

- ssr 服务端渲染 服务器生成html 文件 再返回给浏览器 ，nuxt.js 
- 静态化   



## **vshow,vif**



vshow ： dom元素 存在  ，只是css的切换，初始渲染消耗大 

vif   整个的添加或者删除 ，切换消耗大



## vue实例挂载 



new Vue 时 会调用 _init 方法 

调用 $mount 进行页面的挂载 

通过 mountComponent 方法 进行挂载 

执行 render 生成虚拟dom 



## vue生命周期 



**beforeCreate** （节点和数据都没有）

初始化 vue 实例 进行数据观测



**created** （没节点，有数据）

完成数据观测，属性还有方法的运算， watch,event事件回调的配置 

可以调用 **methods 中的方法**，**访问响应式渲染的dom**,可以通过 computed和watch完成数据计算 

可以用于 **异步数据获取**



**beforeMount** （没节点，有数据）

判断是否存在 el  直到 vm.$mount(el) 才会继续编译

优先级： render > template >outerHTML 

vm.el 获取的是 挂载dom 的 

没有 dom 



**mounted** （都有）

dom 已经挂载与渲染 



## 父子组件渲染顺序 

先父 前三个  子渲染完成  父再进行mounted 挂载 



**beforeUpdate** 

更新数据必须在 el template render   

此时 view 层还没更新  



**Update** 

完成view 层更新 



**beforeDestroy**

实例被销毁前调用 



**destroyed**

完全销毁一个实例 



## vfor vif 



vfor 设置 key 利于 diff 算法进行 优化 主要就行 dom 操作



vfor 还有 vif 不用同时 放在 同一个元素上 ，会带来性能上的浪费 

（每次渲染 都会先循环然后再进行条件判断）



## spa 首页加载速度慢



问题 ：

- 资源文件可能过大  
- 资源请求重复  
- 脚本加载渲染内容堵塞  js 操作 dom 操作节点 导致堵塞 



1. 路由懒加载 ， 进行页面的动态导入 
   - import("./components/qqq.vue")

2. 静态资源缓存，使用 cache-control 响应头 
3. ui 框架按需加载 
4. 图片资源压缩 
5. 使用gzip 进行 压缩  *********************************
6. 使用 ssr   vue可以使用 nuxt.js 



## 对象添加新属性不会进行页面刷新



**vue2 中 无法检测到新属性** 

**vue3 中 proxy 可以捕获新属性但是 vue仍需需要明确声明** 

**vue2** 

vue.set

**vue3** 推荐使用 

```vue
使用 es6中的结构 
state.obj = { ...state.obj, newProperty: value }

vue3中 ref reactive 都是可以这么使用 
const obj = ref({ a: 1 })
// 添加新属性
obj.value = { ...obj.value, b: 2 }  // 会触发更新
```



## 组件和插件



组件    .vue 文件

插件 ： 为vue添加全局功能的  例如：vue-router 



插件编写 ：

暴露 install 方法 参数（vue构造器，可选的选项对象）

```ts
MyPlugin.install = function (Vue, options) {
  // 1. 添加全局方法或 property
  Vue.myGlobalMethod = function () {}
  // 2. 添加全局资源
  Vue.directive('my-directive', {})
  // 3. 注入组件选项
  Vue.mixin({})
  // 4. 添加实例方法
  Vue.prototype.$myMethod = function (methodOptions) {}
}
```



注册： 

```js
//组件
Vue.component('my-component-name', {})
//插件
Vue.use()
```





## Vue 通信 



通信方案 ：

   1. **props 传递**  ：

      -  父传子 
      -  子组件设置

   2. emit 触发自定义事件   

      -  子传父
      - emit 触发自定义事件，第二个参数可以为传递的数值
      - 父绑定监听器获取到子组件传过来的参数 

      父组件 v-on 

      ```
      this.$emit('message-from-child', this.childMessage);
      <ChildComponent @message-from-child="handleMessage" />
      ```

      

   3. 使用 ref  

      - 父在使用子时候 设置 ref 
      - 通过子组件 ref  来获取数据 

        ```js
        <Children ref="foo" />  
          	
        this.$refs.foo  // 获取子组件实例，通过子组件实例我们就能拿到对应的数据 
        ```

   4. eventBus  （vue3 移除了  可以使用   mitt第三方库 ）

      - 兄弟组件传参 

      - 中央事件总线 eventBus 

      - 同样使用 $emit 触发自定义事件， 二参作为传递的信息

      - 另一个兄弟组件使用 $on 监听自定义事件 

        ```js
        // eventBus.js
        import mitt from 'mitt'
        export const emitter = mitt()
        
        //兄弟a 
        import { emitter } from './eventBus'
        function sendMessage() {
          emitter.emit('message', 'Hello from A')
        }
        
        //同样是 使用 message 就能找到同一个 总线
        
        //兄弟b 
        emitter.on('message', (msg) => {
            console.log(msg) // 'Hello from A'
        })
        ```

   5. $parent 或者 $root

      - 兄弟间通信 
      - 通过共同祖辈 parent root 搭建通信桥

   6. attrs  与 listeners 

      -  祖先传给子孙 
      - 有点复杂不好用 

   7. Provide 与 inject 

      - 祖先子孙间 传参 

        ```js
        //父 
        provide('ancestorData', data)
        //子
        const data = inject('ancestorData')
        ```

        

   8. vuex  全局状态管理 pinia 



## vue双向绑定



viewModel  数据变化更新视图 ， 试图变化更新数据 



主要两部分： 

- **监听器** 对数据属性 进行监听 
- **解析器** 对元素节点的指令进行扫描跟解析，绑定响应更新函数 



watcher 和更新函数  

数据变化 watcher 会调用 更新函数  



data 的某一个 key 可能在 视图中出现多次  所以每一个key 都需要一个管家 dep 来管理多个 watcher  



data 变化  -》 找到 对应的 dep 管家  通知所有 watcher 执行更新函数 



## vue  $nextTick 



vue更新 dom 是异步执行的 ，数据发生变化时，vue 会开启一个更新队列 ，队列中所有 数据变化 完成后，才统一更新 dom 



nextTick ： 优化策略 

想要 修改数据后 立刻得到 更新后的 dom 结构 可以使用 vue.nextTick()



一参 ： 回调函数 可以获取最近的dom 结构 

二参：执行函数上下文  

```js
vm.message = '修改后的值'
// DOM 还没有更新
console.log(vm.$el.textContent) // 原始的值
Vue.nextTick(function () {
  // DOM 更新了
  console.log(vm.$el.textContent) // 修改后的值
})
```



## Vue slot 插槽



**默认插槽** 

子组件 用 <slot> 确定 父组件插入内容的位置 

children 标签内的 dom内容结构 就会显示页面 中 

**具名插槽**

```vue
//子组件 
 <slot name="content">插槽后备的内容</slot>

//父组件

<child>
   <template v-slot:content 或 #content>内容...		      </template>
</child>
```

**作用域插槽** 

子在作用域上 绑定属性可以将子信息 传给父使用

```vue 
//子组件 
<slot name="footer" :user="子组件的值">
</slot>
//父组件 
<template #default="slotProps">
      来⾃⼦组件数据：{{slotProps.user}}
</template>

```



## vue.observable 



让一个对象变成响应式数据，

```js
Vue.observable({ count : 1})
```



## vuefor key 减少dom操作 



使用key vue 会根据key 的顺序记录 element  曾经拥有了 key 的element 如果不再出现的话 会被直接 remove 或者 destoryed 



通过 key 值 判断 是否修改  修改就重复渲染 ，不然就进行复用 



## keep alive   对组件缓存作用 



属性： 

-  include  包含什么组件 才会进行缓存 
- exclude  除了什么组件 
- max 最多缓存多少组件实例  



缓存后 获取 数据

beforeRouteEnter  每次组件渲染的时候  都会执行该函数 



keepalive 缓存的组件被激活的时候 ，都会执行 active 钩子 



## vue 修饰符



**v-model**

- .lazy   在输入后 离开光标的时候 才进行信息同步
- .trim 过滤掉 首空格字符 
- .number  自动转为数值类型 



@click

- .stop  阻止事件冒泡  

```vue
<div @click="shout(2)">
  <button @click.stop="shout(1)">ok</button>
</div>
//防止冒泡执行 shout(2)
```

- .once 只执行一次 

- .self  只有当前元素自身触发处理函数 

- .passive

元素滚动事件  会被一直触发 

```vue
<div v-on:scroll.passive="onScroll">...</div>
```



## Vue.directive 方法 注册 v- 指令系统



```js
Vue.directive('focus', {
  // 当被绑定的元素插入到 DOM 中时……
  inserted: function (el) {
    // 聚焦元素
    el.focus()  // 页面加载完成之后自动让输入框获取到焦点的小功能
  }
})

v-focus 
```



相关钩子函数 ：

- **bind** 只调用一次 指令第一次绑定在 元素时调用 
- **inserted**  被绑定元素 插入父节点时调用 
- **update** vnode 更新时 进行调用 
- **componentUpdate** 所在组件及子组件 
- **unbind** 解绑 

函数的所有参数 

- **el** ：元素 
- **binding** 一个对象 
  - **name** : 指令名 例如 ： focus lazy 
  - **value** : 绑定的值  
  - **oldvalue**  在更新函数中可以使用 
  - **arg** 传给指令的参数 
  - ····· 





## vue 虚拟dom 



通过 render 函数 得到 虚拟dom 

通过 vnode 对抽象树 进行创建节点，删除或修改，

**经过 diff 算法得出一些 需要修改的 最小单位 ，再进行试图更新 ，减少dom 操作** 



通过 vnode 同时更新 10个 dom 节点 ， 虚拟dom 不会立即操作 dom 

而是将 10次 更新的 diff 内容保存到本地的 js对象，然后一次性 attach 到 dom 树 上 ，避免大量的 计算 



### vue渲染

render 函数 生成 虚拟dom 后  进行 两个 vnode 节点树 进行对比  更新dom  然后执行渲染函数



## vue diff 算法 



diff 算法 

- 进行同层的 树节点 比较
- 两边向中间对比 



## vue 封装 axios 



```js
axios({        
  url:'xxx',    // 设置请求的地址
  method:"GET", // 设置请求方法
  params:{}
}).then(res => {  
  // res为后端返回的数据
  console.log(res);   
})

//并发请求
axios.all([]) 

//封装请求头 
const service = axios.create({
    timeout: 30000,  // 请求 30s 超时
	  headers: {
        get: {
          'Content-Type': 'application/x-www-form-urlencoded;charset=utf-8'},
        post: {
          'Content-Type': 'application/json;charset=utf-8'
        }
  },
})
//请求拦截 
axios.interceptors.request.use(res =>{})
//响应拦截 
axios.interceptors.response.use(res =>{})

```



## ssR  服务端渲染首屏

**spa**  页面内容 由js 生成  客户端进行渲染 



**ssr**  后端渲染完整的 首屏的dom 结构返回 ，前端拿到内容 

包括 首屏及完整 spa 结构 应用激活后 依然按照 spa 方式运行 



#### vue —> nuxt.js 

##### 实现： 

需要 ：

- **服务器 bunble 文件** 用于 服务器首屏渲染 

- **客户端 bunble 文件** 用于 客户端激活 



## vue 划分结构和组件划分 



1. **独立模块** 的 单一入口 

-   例如有 person 文件夹 则要有 person/index.js 左右 person 模块的唯一入口

2. **就近原则**，使用相对路径 保证模块的内部的独立性

3. **公共文件** 使用绝对路径从根目录进入



## vue 权限管理  及按钮级别权限



请求的发起权，请求可能在哪里进行发起呢 

- 页面加载 
- 页面上按钮级 



路由页面：只能 访问 自己有权访问的路由地址

```js
// 1.设置全部路由 然后进行权限标记
children: [{
      path: ,
      component: () => 
      name: 
      meta: {
        title:,
        roles: ['admin'] // 设置路由权限meta 标记
      }
    }
// 2.利用动态路由 
   addROutes 进行添加路由
   缺点，就是路由跟菜单绑定  不渲染的路由，需要多加字段进行标识 
// 3.与后端返回的路由做对比 
   路由守卫时 将要跳转的路由与后端过筛后的路由 进行对比 
  	有权限才进行跳转 
```

视图方面：只能看到自己的内容和有权操作的控件 

请求方面：越权请求在前端进行拦截 

 

#### 按钮权限

v-if  判断渲染   但是页面过多 每个页面都要获取 role 就不好 



**通过自定义组件进行 按钮权限的判断** 

v-has 

获取指令参数 与 当前登录人的 按钮权限比较 

否则

获取 路由中的 btnPermissionArr 和 登录人 进行按钮做比较

```js
import Vue from 'vue'
/**权限指令**/
const has = Vue.directive('has', {
    bind: function (el, binding, vnode) {
        // 获取页面按钮权限
        let btnPermissionsArr = [];
        if(binding.value){
            // 如果指令传值，获取指令参数，根据指令参数和当前登录人按钮权限做比较。
            btnPermissionsArr = Array.of(binding.value);
        }else{
            // 否则获取路由中的参数，根据路由的btnPermissionsArr和当前登录人按钮权限做比较。
            btnPermissionsArr = vnode.context.$route.meta.btnPermissions;
        }
        if (!Vue.prototype.$_has(btnPermissionsArr)) {
            el.parentNode.removeChild(el);
        }
    }
});
// 权限检查方法
Vue.prototype.$_has = function (value) {
    let isExist = false;
    // 获取用户按钮权限 本地获取 或者 在pinia 状态管理
    let btnPermissionsStr = sessionStorage.getItem("btnPermissions");
    if (btnPermissionsStr == undefined || btnPermissionsStr == null) {
        return false;
    }
    if (value.indexOf(btnPermissionsStr) > -1) {
        isExist = true;
    }
    return isExist;
};
export {has}


///////////////////////////////////////////////////////

路由中的配置

path: '/permission',
    component: Layout,
    name: '权限测试',
    meta: {
        btnPermissions: ['admin', 'supper', 'normal']
},
```



## vue 跨域  **协议 端口 主机 都要相同** 

同源策略 



**cors  （后端）**

在 请求头中 声明服务器允许访问的来源 



proxy   (前端)

```js
proxy: {
            '/api': { // '/api'是代理标识，用于告诉node，url前面是/api的就是使用代理的
                target: "http://xxx.xxx.xx.xx:8080", //目标地址，一般是指后台服务器地址
                changeOrigin: true, //是否跨域
                pathRewrite: { // pathRewrite 的作用是把实际Request Url中的'/api'用""代替
                    '^/api': "" 
                }
            }
        }

或者使用 nginx 配置代理 
location /api {
        proxy_pass  http://127.0.0.1:3000;
        proxy_redirect   off;
        proxy_set_header  Host       $host;
        proxy_set_header  X-Real-IP     $remote_addr;
        proxy_set_header  X-Forwarded-For  $proxy_add_x_forwarded_for;
}
```



## vue 项目 部署 刷新后 成404  

配置  重新找到 index.html 入口文件 

#### try_files $uri $uri/ /index.html   //重定向



问题为什么出现  !!?  路由 history 模式  hash 模式下没有问题 



vue 是 spa  动态的重构同一个页面 

``` js
 server_name  www.xxx.com;  //配置中只有这个 

 但是 没有  website.com/login 所以刷新后 就没有了 
```



**hash 模式 不会刷新页面  只改变 hash 值**  不会会向服务器发送请求

history 模式中  应用内导航 不会发送请求 (router-link router.push)





## vue 项目 错误 解决方法 

1. 网络请求 ，可以使用axios 的请求还有响应拦截 
2. 代码逻辑 可以使用 生命周期钩子 



## vue3 vue2 对比 



速度更快 : ssr  虚拟dom 

体积更小：webpack tree-shaking 进行无用模块剪辑 

更易维护：组合式api  vue2是选项式 vue3 向下兼容

更好支持ts: vue3基于ts编写

新加了 异步组件 suspense 还有 teleport 

打包 tree shaking 

使用 proxy 重写 响应式系统 替代掉  defineproperty 



#### 双向绑定 方法不同

vue2: object.defineProperty   后添加的属性 劫持不到 就会出现视图不更新  但是数据是有的   一定要使用vue.set

vue3: new proxy  后添加的也可以劫持  也不用循环对象 更改不需要 $set 

/// 不确定 可能 大部分情况下直接赋值就可以了 

对于 reactive 创建的对象 可以使用 

```
Object.assign(user, {
  email: 'alice@example.com',
  phone: '123-456-7890'
});
```

对于 ref 

可以使用  ...user.value  解构  然后加上新元素 进行 对原值 进行赋值 

![image-20250828173335567](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250828173335567.png)

#### v-if for 优先级不同

## vue3 的 性能优化 

diff 算法 添加了 静态标记  

- 会在发生变化的地方 添加一个 flag标记 下次变化直接在该地方进行比较 

对于 对象的 监听 

- vue2  使用 defineProperty 劫持对象 深度遍历所有属性（并进行添加 getter还有setter ），
  -  **缺点**：检测不到对象属性的添加和删除  只监听到  属性的 getter 还有 setter 
  - **性能问题**，对于嵌套对象需要进行深层监听

- vue3 使用 proxy 重写响应式系统 对整个对象进行监听 

**vue3 proxy** 

        -  对对象的所有操作都会进入监听操作，就可以完全代理所有属性  
        -  直接劫持 整个对象  返回新的对象 



## vue  树摇 



1. 用es6 的import 还有 export 方法 
2. 对于引用 但是没有使用的 进行剔除 减少打包体积 



## vue 内置组件



**Transition** 在元素或组件进入离开dom时 应用动画 

v-if v-show 

```vue
<Transition>
  <p v-if="show">hello</p>
</Transition>
//css
.v-enter-active,
.v-leave-active {
  transition: opacity 0.5s ease;
}

.v-enter-from,
.v-leave-to {
  opacity: 0;
}
```

![image-20250525003806728](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250525003806728.png)

定义名字 

```vue
<Transition name="fade">
  ...
</Transition>
//css 
.fade-enter-active,
.fade-leave-active
```

**TransitionGroup** 就是 v-for 列表 



**KeepAlive** 保存实例的 缓存 



**Teleport**   更改渲染的位置 

```vue 
// 将包裹住的部分 进行 to 传到 对应 dom 下 
//这里 会在 model 显示时 进行传到 body 标签下 
<Teleport to="body">
  <div v-if="open" class="modal">
    <p>Hello from the modal!</p>
    <button @click="open = false">Close</button>
  </div>
</Teleport>

应用场景 ： 逻辑 属于这个组件，但是 从试图来说 他应该被渲染在其他地方 
```



**Suspense**   对异步处理 让组件树 上层等待下层

```vue
<Suspense>
  <!-- 具有深层异步依赖的组件 -->
  <Dashboard />

  <!-- 在 #fallback 插槽中显示 “正在加载中” -->
  <template #fallback>
    Loading...
  </template>
</Suspense>
```





## vue项目中 public 和 assest 文件夹 有什么区别



#### 都是 静态资源



**assests**  ： 使用 **相对路径** 被引用 在webpack打包 工具 会被处理    （放可能会变动的文件 ， 放自己的 js css）

- 系统编译后 不能替换 
- 可以避免额外的网络请求 

项目源码相关的静态资源，

必须使用 require 或者 import 动态引入 

会经过 webpack 处理   文件名会添加哈希（生产环境）

webpack 会进行文件的压缩和优化 



**public** :   使用**绝对路径**   在打包工具下 不会被处理  只是进行一份资源的拷贝   （ 放不会变动的 文件  例如 vue.config.ts 中 配置 放第三方 js）

- 系统编译后，可以替换

大型文件 避免被处理

使用  相对路径的 会被解析 成  

require 模块引用		



大型文件经 webpack 的话 就会构建过慢  要分析文件 转换处理 压缩优化 生成输出 哈希命名 





## vue3 对比 nuxt 

| **对比项**              | **Vue 3（传统 SPA）**                 | **Nuxt.js（基于 Vue 的框架）**                           |
| :---------------------- | :------------------------------------ | :------------------------------------------------------- |
| **渲染模式**            | 仅 **客户端渲染 (CSR)**               | 支持 **SSR / SSG / CSR / Hybrid**（混合渲染）            |
| **路由管理**            | 需手动配置 `vue-router`               | **自动基于 `pages/` 目录生成路由**                       |
| **SEO 优化**            | 较差（JS 动态渲染，爬虫难抓取）       | **SEO 友好**（SSR/SSG 直接返回 HTML）                    |
| **数据获取**            | 通常在 `onMounted` 用 `fetch`/`axios` | 提供 **`useAsyncData`、`useFetch`**（SSR 兼容）          |
| **状态管理**            | 需手动引入 `Pinia`/`Vuex`             | 内置 **`useState`**（服务端状态共享）                    |
| **项目结构**            | 自由组织（如 `src/` 结构）            | **约定式目录**（`pages/`, `components/`, `layouts/` 等） |
| **自动导入**            | 需手动 `import` 组件/工具             | **自动导入组件、Composables、工具函数**                  |
| **静态站点生成 (SSG)**  | 需额外配置（如 `VitePress`）          | **内置 `nuxt generate` 生成静态网站**                    |
| **服务器部署**          | 仅需静态托管（如 Netlify）            | 支持 **Node 服务器（SSR）或静态托管（SSG）**             |
| **开发体验 (DX)**       | 灵活但需手动优化                      | **开箱即用**（集成了 Vue Router、Pinia、ESLint 等）      |
| **性能优化**            | 需手动配置代码分割、预加载            | **自动代码分割、预渲染、资源优化**                       |
| **API 集成**            | 需自行封装 API 调用                   | 提供 **`server/` 目录**（支持 Serverless Functions）     |
| **中间件 (Middleware)** | 无内置，需手动实现                    | **支持路由中间件**（`middleware/` 目录）                 |
| **错误处理**            | 需手动捕获错误                        | **内置错误页面 (`error.vue`)**                           |
| **静态资源处理**        | 需配置 `public/` 或 `assets/`         | **自动优化图片、字体等资源**                             |
| **热更新 (HMR)**        | 依赖 Vite/Webpack                     | **更稳定的 HMR**（优化了开发服务器）                     |
| **TypeScript 支持**     | 需手动配置 `tsconfig.json`            | **开箱即用 TypeScript**                                  |
| **国际化 (i18n)**       | 需引入 `vue-i18n`                     | **内置国际化支持**（`nuxt-i18n` 模块）                   |
| **PWA 支持**            | 需手动配置 `workbox`                  | **`@nuxtjs/pwa` 模块一键启用**                           |
| **模块系统**            | 需手动集成插件                        | **模块化设计**（如 `@nuxt/ui`, `@nuxt/image`）           |





## Keep alive 

- **缓存机制**：通过Map或Object缓存组件vnode实例，渲染时直接从缓存中取
- **DOM处理**：被缓存的组件移除时，不销毁DOM，仅隐藏（`display: none`）



结合路由  也可以通过 meta 字段 标记需缓存的页面



## 异步组件 defineAsyncComponent



```vue
const AsyncComp = defineAsyncComponent({
    loader: () => import('./MyComponent.vue'),
    loadingComponent: loadingSpinner,  // 加载中组件
    errorComponent: ErrorDisplay,      // 错误组件
    delay: 1000,                       // 延迟显示loading（防闪烁）
    timeout,                           // 超时时间        
})
```



减少初始包体积，按需加载 动态导入 



使用 suspense  内置组件 统一管理异步组件的加载状态 



异步组件的 加载状态和 错误处理 ： 做loading  加载失败 显示错误状态 ，超时触发 



实现代码分割 按需加载 



路由中的动态导入

```js
  component: **defineAsyncComponent**(() => **import**('./Profile.vue')) 
```



1. **大型应用模块懒加载**：如管理后台的复杂表单/图表组件
2. **条件渲染组件**：用户交互后才加载的非必要组件（如弹窗）
3. **路由级懒加载**：结合Vue Router提升首屏性能



创建路由实例 

```js
import { createRouter, createWebHistory } from 'vue-router';
const router = createRouter({   
    history: createWebHistory(),  // 或 createWebHashHistory    
    routes: [...] 
});
```



监听路由变化   在组件内

**onBeforeRouteUpdate**((to, form, next) => {    **fetchData**(to.params.id);    **next**(); })



vue优化



- 响应式 使用 proxy 支持动态属性添加和数组索引修改
- 组件 
  - v-once v-show（高频切换） v-if（低频切换）

- 设计优化

  - 细粒度拆分， 隔离高频更新组件
  - 异步组件 延迟加载非关键组件 

- 资源加载优化 

  - 路由及懒加载 component: () => **import**('./Dashboard.vue')
  - 组件级懒加载 defineAsyncComponent

- 列表渲染 带上Key 

- 避免v-for 与 v-if 共用 （优先使用 computed 过滤数据

- 高频事件防抖节流

- ssr 提升首屏加载速度 还有 seo 




### ref reactive 



数据转换成 响应式对象     变成对象   

要加上 .value 获取 值 

reactive （只能是对象） 深层次的响应式 

ref 可以是所有

区别 

ref  定义的是  基本数据类型   通过Object.defineProperty()的get和set实现数据劫持

reactive 是 对象还是 数组 类型   通过 proxy 对象   不能整体替换 会失去响应性 

操作还有读取数据时 不需要 .value 



proxy 可以拦截 对象中 任意属性变化 



#### toRef  toRefs 

```
let obj = reactive({
   name:"",
   age:,
   sex:""
})
let  name = toRef(obj,'name')  使用toRef 进行结构出来  同时 obj 在更改时 这一项也会跟着更改 

let { name,age } = toRefs(obj)
```



### computed 和 watch 与 watchEffct   method的区别 



计算属性  和  侦听器 



computed 

不支持异步   第一次加载监听  支持缓存(  多次连续执行，只会有第一次值  ) 必须返回值   无需手动传入参数   自动更新  有异步操作时 无法监听数据变化 

 watch  监听 数据或路由 才进行响应

支持   第一次默认不监听（可以修改 为true ）  不支持  不一定返回  可以访问 新旧值 默认 不会立即回调  watch 可以回调

watch effect   立即有反应 

method  没有缓存 



#### js 垃圾回收机制 

标记  遍历对象 ( 全局对象开始 将所有可达对象标记为活动  )  

引用计数 （计算多少其他对象引用他  计数器 为0时 可以被回收 ）

分代回收 （ 生命周期短的 频繁检查   存放周期长的 检查频率低 长期存在 ）





### 网页生成过程



html 解析生成 dom 树  生成节点 

css 转换成 cssdom   

dom  加 cssdom 构造 render tree （渲染树）

生成布局 渲染树 所有节点 进行平面合成 



html 页面加载 和  流程解析 

网址  服务器 返回 html 文件 

载入 html 代码 

 进去 头部 里面的 css 文件 

css  请求 返回 css 文件 

进入 body 部分 

图片 —— > 请求 （不会等到下载完 而是 进行后面代码的继续渲染 ）

影响布局 会重新渲染这部分代码 

 js  请求呗  会阻塞 dom 树 构建 （因为有可能会对 dom节点操作 ）



### vue 渲染过程



1. 解析模板  模板 -- > 解析成 抽象语法树  生成 ast 节点 

2. 生成渲染函数  js 函数  用于 生成 虚拟dom树 

3. 执行渲染函数   虚拟dom 的patch 方法实现  接收 （旧，新）

4. 对比新旧 dom树  () 先根 再子   diff 算法对比

5. 更新dom  patch 更新dom  然后再实例到 真实dom 上

   

## keep-alive  缓存组件



多出的生命周期函数 

activated 

deactivated 

第一次进入 缓存组件 会有五个生命周期 

第二次及后面  只会有 activated 他



### 常用的生命周期

```
created : 单一组件请求
mounted : 父子组件都有请求 同步获取dom
activaed : 组件缓存 防止经常去请求 通过相同id   第一次进入不会调用 
destoryed : 例如 对视频页面关闭 记录看的 时间节点  在窗口页面关闭时候 保存时间节点 
```



####  this.$root.$el 找到 根组件 

父组件获取子组件的值 或者修改 

可以使用 this.$refs.child.值 

子修改父值  可以使用 this.$parent。值 



### vuex 全局状态管理 

state : 

```
全局共享属性  任何组件使用   获取值  this.$store.state.值 这样写可以直接修改 
```

getters:

```
对值进行二次计算    $store.getter 或者使用 mapGetters辅助函数   类似computed 会被缓存 
```

mutations:

```
同步方法   没有返回值return   修改state commit  数据增删改查 属性更新
```

action:

```
异步方法   处理业务逻辑  dispatch()  处理复杂
```

  modules:

```
分模块

import user from 
modules:{
	user
}
获取值 ->  $store.state.user.token
```

vuex 持久化存储  :   主要解决 刷新后没掉的问题  例如 保持用户的登录状态 

```
import 引入插件  plugin配置 存储方式 如: localstorge 
```

#### 路由

hash 路由 /#/ 

history  找不到页面 会给后端发送一次请求 而hash 不会 

$router 包含当前路由还有整个路由的属性和方法

route 包含当前对象 

#### 导航守卫

全局守卫 

```
beforeEach 路由进入之前     一般判断权限 
afterEach 路由进入之后
```

路由独享守卫

```
beforeEnter 路由进入之前 
```

组件内守卫 

![image-20250827163701102](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250827163701102.png)

vue2 数据更新 视图没有更新 

使用 $set 

```
this.$set(target,key,修改后内容)
```

$nextTick 

```
this.$(()=>{})  是一个异步函数 
获取更新后的dom  
```

vue2 的 data定义数据

在return 外定义的数据没有 getter 还有 setter 方法 

#### computed （有缓存机制  methods 没有）

计算属性的结果值 可以修改 需要 get set 写法 

#### watch 

![image-20250827170614915](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250827170614915.png)

立即处理 加上 深度监听

####  自定义组件

```
使用directives 可以 在全局或者 局部进行 自定义组件的注册 
单向绑定 就是 父子组件 中 v-bind 
```



#### v-if v-for 优先级 

```
vue2 中 v-for > v-if 
vue3 中 v-if > v-for 
```



#### hooks 函数式编程  



vue3 setup语法糖中 获取 this 

可以用 getapp

![image-20250827203114564](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250827203114564.png)



### vue3 常用api 

![image-20250827215911556](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250827215911556.png)

![image-20250827215935685](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250827215935685.png)



vue  响应式



### 渐进式 框架 ：

######  其实就是  项目不断拓大    

由一开始 Vue.js   加入 router vuex  



### ref  就是获取dom 的



#### 关于 scoped 影响  局部样式不能修改全局样式 

```
例如： 

swiper 或者 element-plus 在全局引入后  某个组件下 使用 scoped  则不能改变样式

scss  需使用  父元素 /deep/ 子元素 

原生的 可以使用 ::v-deep
```



#### vue api 优先级 

props  ===>  methods ===> data ===> computed ===> watch 



#### 打包路径： 

 vue.config.js   publicPath ： 设置 

#### 路由模式： 

hash #   前端测试项目可以用 hash 

history   打包后没有内容  项目上线要求是 history  该怎么办  让后端做上重定向 



#### vue项目环境变量配置

##### .env.production  开发环境

![image-20250828002752575](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250828002752575.png)

##### .env.development  生产环境

![image-20250828002823591](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250828002823591.png)



在封装代理的时候  进行判断 process.env.VUE_APP_ENV  判断是处于哪个环境下



![image-20250828003509566](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250828003509566.png)





#### spa  还有 spa 有什么缺点 

1. seo 优化不好 
2. 性能不是特别好 



#### router 传值 

path + query  显式 

name + params  隐式 





#### 响应式原理 

vue2

1.数据劫持  

2.观察者模式  getter setter

3.依赖收集

​	dependents 通过 getter 方法记录依赖 解析模板 找到数据绑定的地方 就是 {{}} 作为该数据属性的依赖 

4.更新视图 

触发setter后  通知所有依赖此数据的组件  然后 重新render 出新的虚拟dom  计算出最小更改单位 重新渲染真实dom 



#### 双向数据绑定原理



vue3 

1. proxy 监听数据对象 
2. 响应式系统   元对象 变为有  跟踪依赖和触发更新功能的代理对象  当该对象 被set get 时  自动跟踪依赖 实时触发更新
3. effect hook  ref reactive 触发更新视图





























