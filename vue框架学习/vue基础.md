# vue 基础

## 注意 ！！！

学习 vue 之前必须先掌握前端的基础的技术栈
请你务必确认自己熟悉
1.前端三剑客（HTML CSS JS）
2.现代 ES6 语法
3.电脑有node.js 熟悉vite搭建脚手架操作
如果还没有掌握的 请立即退出本文档去学习最基本的技术栈先



## vue概况

学习 vue 之前我们需要了解啥是vue框架
官方的解释是 vue 是一个渐进式的JavaScript框架
那么啥是vue框架
相信很多同学都有接触过一些js库 比如jQuery axios等等
js库会以工具的方式（比如说属性 方法）去帮助我们完成一些特定的功能 目的就是为了简化代码
框架就是相当于一个条条框框一个约束 你必须在这一个约束内使用它给你提供的工具去完善你的代码
这就是vue框架

Vue将你们曾经学习过的JS DOM操作内置到了框架之中 所以我们在操作中可以更加专注于逻辑操作的处理 而不是需要进行繁琐的DOM操作 同时可以将数据和界面的呈现分离 有效的降低了代码的耦合度 除此之外 vue还支持组件化开发 更加支持中大型项目开发

你们都听说过一堆人说vue3 vue3的 但是其实还有vue2 vue 这两个早期版本
其实现在大部分市面上的很多代码都是vue2的 因为vue3的更新是最近3年的事情
而vue2跟vue3最大的区别就是一个是选项式 一个是组合式
所以我们学习vue2也是很重要的
但是在此文档 就先开始学习vue3 组合式语法吧



## vue安装

确保你安装了最新版本的 [Node.js](https://nodejs.org/)，并且你的当前工作目录正是打算创建项目的目录
在你的编辑器中按住 CTRL + ~ 按键打开cmd （一般来说vscode打开cmd都是这个按键组合）

```cmd
npm create vue@latest
```

这一指令将会安装并执行 [create-vue](https://github.com/vuejs/create-vue)，它是 Vue 官方的项目脚手架工具。你将会看到一些诸如 TypeScript 和测试支持之类的可选功能提示：

```cmd
✔ Project name: … <your-project-name>
✔ Add TypeScript? … No / Yes
✔ Add JSX Support? … No / Yes
✔ Add Vue Router for Single Page Application development? … No / Yes
✔ Add Pinia for state management? … No / Yes
✔ Add Vitest for Unit testing? … No / Yes
✔ Add an End-to-End Testing Solution? … No / Cypress / Nightwatch / Playwright
✔ Add ESLint for code quality? … No / Yes
✔ Add Prettier for code formatting? … No / Yes
✔ Add Vue DevTools 7 extension for debugging? (experimental) … No / Yes

Scaffolding project in ./<your-project-name>...
Done.
```

现在是刚学习的阶段 你们就都填不添加就可以了

```cmd
//创建完成cmd会出现
cd 你的项目目录 //进入项目目录
npm install //下载依赖 
nom run dev //运行你的vue项目
```

现在你的App.vue中应该是这样子的代码

```vue
<script setup></script> //其实就是js书写的地方

<template> //其实就是HTML书写的地方
  <h1>You did it!</h1>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
</template>

<style scoped></style>//其实就是css书写的地方
```

现在你只需把不必要的删掉

```vue
// <script> <template> <style> 标签缺一不可 如果你缺少了 就会直接报错

<script setup>

</script>

<template>

</template>

<style scoped>

</style>
```

到此为止 你们就已经创建出来一个vue项目了 现在开始我们的学习吧



## 响应式数据与插值表达式

我们所谓的前端呢 其实就是为了把数据呈现到页面上去 把更新的数据更新到页面上
如果是按照以前js的写法 那就太繁琐了
如下

```js
<div id = 'box'></div>

const value = '这是内容'
document.getElementById('box').textContent = value
value = '新内容'
document.getElementById('box').textContent = value
//你看 这个dom操作就太麻烦了 难道我每一次更新数据都要重新赋值一次吗 滚吧我才不要
```

那么vue就提供了一个叫响应式数据的东西

```vue
//注意这里是组合式语法
<script setup>
import { ref } from 'vue' //在组合式 API 中，推荐使用 ref() 函数来声明响应式状态 这个其实就是响应式函数
let count = ref(0)
count.value = 1 //注意 count是一个响应式对象 而value是这个响应式对象的属性（用于存储实际的数据值）

function add () {
  count.value ++;
}
    //是不是简洁了很多
</script>

<template>

<div id="app">
  <button @click="add"><p>{{ count }}</p></button> // 这里的{{}}是 Vue 模板语法中的插值表达式（Mustache 语法，也叫双大括号）。它的作用是将 JavaScript 表达式的值渲染到页面上，并且当这个值发生变化时，页面会自动更新（响应式）
    
    //在这里你可能会有疑问 为啥上面的js语法中是count.value 而下面的却是{{ count }}
	//这是因为在{{}}中 vue会自动解包ref，所以不需要写.value
    //拓展：{{}} 支持任何 JavaScript 表达式
</div>

</template>
```



## 计算属性

computed 是 Vue 的**计算属性**，用于创建**依赖于其他响应式数据**的值。它会自动追踪依赖，并且**只有依赖发生变化时才会重新计算**，计算结果会**被缓存**。

现在你看它叫计算属性 你会不会一股脑地认为 它只是用来计算的
现在我举个例子吧

```js
import { ref, computed } from 'vue'

const firstName = ref('张')
const lastName = ref('三')

// 计算属性
const fullName = computed(() => {
  return firstName.value + lastName.value
})

console.log(fullName.value) // 输出：张三

// 当依赖变化时，计算属性自动更新
firstName.value = '李'
console.log(fullName.value) // 输出：李三
```

好 现在你应该理解了他是用来干啥的
现在我解释一下上面背加粗的计算结果被缓存

```js
let Ncount = '这是一段文字'

let newCount = () =>{
  return Ncount
}

console.log(newCount());
console.log(newCount())
console.log(newCount())
console.log(newCount())
//这里控制台会出现4次 这是一段文字
//但是如果你使用计算属性

let newCount = computed(() => {
  console.log('计算属性执行了')  // 添加日志
  return '标题为' + Ncount.value
})

console.log(newCount.value);  // 输出：计算属性执行了 \n 标题为这是一段文字
console.log(newCount.value);  
console.log(newCount.value); 
console.log(newCount.value);
//只会被执行一次 后续访问直接返回缓存的结果
//当我们面临大项目开发的时候 计算属性就能帮助我们很好的优化性能
```



## 侦听器

侦听器其实就是 js 中的 watch 用来监听你的某个数据有没有变化 
但是在 vue 中的侦听器 不仅仅只是监听某个数据变化那么简单 而是除了更新页面之外还可以做一点别的事情 也就是执行**副作用操作**
在 js 中 这种效果是做不到的

单个监听

```js
import { ref, watch } from 'vue'

const count = ref(0)

// 监听 count 的变化
watch(count, (newValue, oldValue) => {
  console.log(`count 从 ${oldValue} 变更为 ${newValue}`) //这里其实就是副作用操作 一般项目中 我们经常会调用api啊之类的 比如路由变化了之类就要刷新一下页面 更新一下数据
})

count.value = 1  // 输出：count 从 0 变更为 1
count.value = 2  // 输出：count 从 1 变更为 2
```

多个监听

```JS
const firstName = ref('张')
const lastName = ref('三')
const age = ref(18)

// 监听多个 ref
watch([firstName, lastName, age], ([newFirst, newLast, newAge], [oldFirst, oldLast, oldAge]) => {
  console.log(`姓名从 ${oldFirst}${oldLast} 变为 ${newFirst}${newLast}`)
  console.log(`年龄从 ${oldAge} 变为 ${newAge}`)
})

firstName.value = '李'  // 触发监听
age.value = 19          // 触发监听
```



## 指令

**指令**是 Vue 模板中带有  v-  前缀的特殊属性，用于在 DOM 元素上应用响应式行为。

现在介绍几种简单的内置指令

* **v-text** 更新文本内容

```vue
<template>
  <!-- 等价于 {{ }} -->
  <div v-text="message"></div> //这里页面中渲染出来的跟下面的{{ message }}一模一样
  <div>{{ message }}</div>
</template>

<script setup>
const message = ref('Hello Vue')
</script>
```

* ### **v-html** - 渲染 HTML

```vue
<template>
  <!-- 注意：会解析 HTML，有 XSS 风险 -->
  <div v-html="rawHtml"></div>
</template>

<script setup>
const rawHtml = ref('<span style="color: red">红色文字</span>')
// 渲染结果：红色的"红色文字"
</script>
```

* ### **v-show** - 切换 CSS 显示

```vue
<template>
  <!-- 通过 display: none 隐藏，DOM 元素始终存在 -->
  <div v-show="isVisible">我显示/隐藏</div>
  <button @click="toggle">切换</button>
</template>

<script setup>
const isVisible = ref(true)
const toggle = () => isVisible.value = !isVisible.value
</script>
```

* ### **v-if / v-else / v-else-if**   条件渲染

```vue
<template>
  <!-- 真正的条件渲染，DOM 会被销毁/重建 -->
  <div v-if="type === 'A'">A 类型</div>
  <div v-else-if="type === 'B'">B 类型</div>
  <div v-else>其他类型</div>
  
  <!-- template 标签上的条件渲染 -->
  <template v-if="isLoggedIn">
    <h1>欢迎回来</h1>
    <p>您有 3 条新消息</p>
  </template>
</template>
```

* ### **v-for** - 列表渲染

这里我们需要着重讲一下 因为很多数据都是靠我们前端调用api之后 通过循环渲染到页面上的
v-for 是 Vue 中用于**基于数组或对象循环渲染列表**的指令，它会根据数据源重复渲染元素或模板块

```vue
<template>
  <!-- 标准语法：item in items -->
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
  
  <!-- 也可以使用 of（和 in 等价） -->
  <div v-for="item of items" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

首先先讲解一下这里面的 item 跟 items 是啥

* items 就是你要遍历的数据源
* item 就是数据源中的每一个具体项
* 当然 这里面的item 跟 items 都是变量名称 变量名都可以自定义的 你想叫啥就叫啥

```vue
<template>
  <!-- items 是数组，item 是数组中的每个元素 -->
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</template>

<script setup>
import { ref } from 'vue'

// items：数据源（数组）
const items = ref([
  { id: 1, name: '张三' },   // 第1个 item
  { id: 2, name: '李四' },   // 第2个 item
  { id: 3, name: '王五' }    // 第3个 item
])
</script>
```

再讲一下这里面的 key 是啥
**key** 就像是每个列表项的**身份证号**，必须是**唯一**的，用于告诉 Vue 哪个是哪个

```vue
<template>
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</template>

<script setup>
const items = ref([
  { id: 1, name: '张三' },  // key = 1
  { id: 2, name: '李四' },  // key = 2
  { id: 3, name: '王五' }   // key = 3
])
</script>
```



* ### **v-on** - 事件监听（简写 `@`）

这里也是十分常见的一个东西 叫事件监听
其实就是绑定一个事件监听器

```vue
<template>
  <!-- 完整语法 -->
  <button v-on:click="handleClick">点击我</button>
  
  <!-- 简写语法（最常用） -->
  <button @click="handleClick">点击我</button>
</template>

<script setup>
const handleClick = () => {
  console.log('按钮被点击了')
}
</script>
```



* **v-bind 动态绑定属性**

`v-bind` 是 Vue 中用于**动态绑定 HTML 属性**的指令，可以将数据动态地绑定到元素的属性上。

```vue
<template>
  <!-- 完整语法 -->
  <div v-bind:id="dynamicId">内容</div>
  
  <!-- 简写语法（最常用）！！！！！！ -->
  <div :id="dynamicId">内容</div>
</template>

<script setup>
import { ref } from 'vue'

const dynamicId = ref('box-1')
// 渲染结果：<div id="box-1">内容</div>
</script>
```

为啥需要使用 v-bind 我举一个例子你就知道了

```vue
<template>
  <!-- 静态属性：写死，不能变化 -->
  <img src="/logo.png" alt="logo">
  
  <!-- 动态绑定：可以根据数据变化 -->
  <img :src="imageUrl" :alt="imageDesc">
</template>

看见了吗 我可以通过改变数据来改变绑定的属性 就更有灵活性

<script setup>
const imageUrl = ref('/logo.png')
const imageDesc = ref('网站Logo')

// 3秒后改变图片
setTimeout(() => {
  imageUrl.value = '/new-logo.png'
  imageDesc.value = '新Logo'
}, 3000)
</script>
```



* ### **v-model** - 双向绑定

这个是一个很重要的知识点：表单指令
v-model 可以实现双向数据绑定
有人又要问了 涛哥涛哥 到底啥叫双向绑定啊？
其实我们前面所说的都是单向流 你想想 是不是都是你改变数据了之后 vue框架自动更新到页面上
那其实这就是一个单向流 数据 --> 视图

但是表单中的输入框 是不是也可以输入内容 这就意味着界面也会进行内容修改
那么这个时候它会反哺到数据上
这个就叫双向绑定
数据 --> 视图 视图 --> 数据

```vue
<template>
  <!-- 双向绑定：数据变化 → 输入框变化，输入框变化 → 数据变化 -->
  <input v-model="message">
  <p>输入的内容：{{ message }}</p>
</template>

<script setup>
import { ref } from 'vue'

const message = ref('Hello Vue')
// 1. 修改 message 变量，输入框自动更新 这里你们可以自己复制到vscode上去看一下效果
// 2. 在输入框输入，message 变量自动变化
</script>
```

那么其实 v-model 是 Vue 提供的**语法糖**，本质上是 `v-bind` + `v-on` 的组合

```vue
<!-- v-model 语法糖 -->
<input v-model="text">

<!-- 等价于 -->
<input :value="text" @input="text = $event.target.value">
```



##  修饰符

修饰符是 Vue 中**以点号 `.` 开头的特殊后缀**，用于为指令提供额外的功能。它们让代码更简洁、更声明式
不过在我自己实际写项目中 很少会用

Vue 修饰符主要分为以下几类：

1. **事件修饰符**（配合 `v-on` 或 `@`）
2. **按键修饰符**（配合键盘事件）
3. **鼠标修饰符**（配合鼠标事件）
4. **表单修饰符**（配合 `v-model`）
5. **系统修饰符**（配合系统按键）

这里就介绍五个最常用的吧
1. **`.prevent` - 阻止默认行为**

```vue
<!-- 阻止表单提交刷新页面（最常用！） -->
<form @submit.prevent="submitForm">...</form>

<!-- 阻止链接跳转 -->
<a @click.prevent="handleClick">链接</a>
```

### 2. **`.stop` - 阻止冒泡**

```vue
<!-- 点击按钮不会触发父元素的点击事件 -->
<div @click="parentClick">
  <button @click.stop="childClick">按钮</button>
</div>
```

### 3. **`.lazy` - 输入框懒同步** 

```vue
<!-- 输入完、失去焦点后才更新数据，提升性能 -->
<input v-model.lazy="searchKeyword">
```

### 4. **`.trim` - 自动去空格**

```vue
<!-- 自动去除首尾空格，常用于表单 -->
<input v-model.trim="username">
```

### 5. **`.enter` - 回车键**

```vue
<!-- 按回车提交，用户体验好 -->
<input @keyup.enter="search" placeholder="输入后按回车搜索">
```


# 完结撒花

好了 以上就是vue3最基础的语法了
下面我会开始讲解vue Router 以及 vueX

祝你们学习顺利 生活愉快！！！
