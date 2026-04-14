# Js



## 类型

js  是有 类型的   

类型的 定义 是由  **值** 来确定的

let var const 收到 什么类型  ，属性 就是 什么类型的



基本类型（存在 栈中）



引用数据类型（object array function）（值存在 堆中， 栈中存放 对应的 堆内存的地址） 



赋值 ： 

简单数据类型 生成相同的值 ，两个对象对应不用的地址  

复杂类型    将内存地址赋值给另一个变量 ， 就是两个变量指向 堆中 同一个对象 



## 数组方法

增

**push**  尾部插入 

**unshift** 头部插入 

**splice**   参数(  开始位置 ， 删除元素数量 ，插入元素 )  返回空数组

concat  将 参数添加到 数组尾部  返回 新数组  原数组 不变 

删

**pop** 删除最后一项 

**shift** 删除第一项 

**splice （ 1，1）** 从 第【1】个开始删 一个  【1】是被删的第一个 

 **slice**  

查 

**indexOf()**   查找 元素在数组中的位置 

**includes()**   返回 布尔

**find**  返回匹配的第一个元素



### #迭代方法

some()  有一个满足条件 就返回 true 

every()   所有满足 才返回 true

forEach 

filter 

map 

### 转换方法

split 将字符串中 拆分 成数组中每一项  

## == 还有 === 



==  操作数相等  “55” == 55  true  会做一次 类型转换 

===  不会转换



### 深浅拷贝

浅拷贝  （新旧对象 共享同一个内存）

​	基本类型：拷贝 类型的值 

​	引用类型：拷贝 内存地址 

存在浅拷贝的 现象 object.assign



深拷贝 

两个对象属性完全相同，对应两个不同的地址  不同一个栈里面 ，修改一个对象的属性 ，不会影响另外一个对象的属性 



现象有 .clonDeep()    JSON.stringify()  还有手写循环递归 



## 闭包  核心：创建私有变量 还有延长变量的声明周期  关闭了函数的自由变量 （不能被回收  不确定里面的函数 是否会使用）





声明 一个函数中的函数 

 让外部访问函数内部变量成为可能；

 局部变量会常驻在内存中；

 可以避免使用全局变量，防止全局变量污染；

#### 优点

#### 内部函数 可以访问到外部函数的局部变量  让 元素注入到内存当中

 

#### 缺点  内存损耗，长期不能释放 

外部函数执行完毕 ， 变量不会被销毁（内部函数引用了 外部函数的 变量时）  

 会造成内存泄漏（有一块内存空间被长期占用，而不被释放）  

每次执行 都会重新创建一个新的地址

闭包内存泄漏为： key = value，key 被删除了 value 常驻内存中; 局部变量闭包升级版（中间引用的变量） => 自由变量；

外部函数的变量无法被垃圾回收



#### 应用场景

1. 使用闭包代替全局变量
2. 函数外或在其他函数中访问某一函数内部的参数
3. 在函数执行之前为要执行的函数提供具体参数
4. 在函数执行之前为函数提供只有在函数执行或引用时才能知道的具体参数
5. 为节点循环绑定click事件，在事件函数中使用当次循环的值或节点，而不是最后一次循环的值或节点
6. 暂停执行
7. 包装相关功能

函数还有语法环境的引用捆绑在一起 

```js
function init() {
    var name = "Mozilla"; // name 是一个被 init 创建的局部变量
    function displayName() { // displayName() 是内部函数，一个闭包
        alert(name); // 使用了父函数中声明的变量
    }
    displayName();
}
init();

简单例子

作用于 有 
私有变量 
延长变量的生命周期 
```



可用于模拟私有方法

```js
var Counter = (function() {
  var privateCounter = 0;
  function changeBy(val) {
    privateCounter += val;
  }
  return {
    increment: function() {
      changeBy(1);
    },
    decrement: function() {
      changeBy(-1);
    },
    value: function() {
      return privateCounter;
    }
  }
})();

var Counter1 = makeCounter();
var Counter2 = makeCounter();
console.log(Counter1.value()); /* logs 0 */
Counter1.increment();
Counter1.increment();
console.log(Counter1.value()); /* logs 2 */
Counter1.decrement();
console.log(Counter1.value()); /* logs 1 */
console.log(Counter2.value()); /* logs 0 */   不会影响 counter2的 值
```



## js作用域 



全局， 函数，块级（let var） 

作用域链 ： 变量引用  先往下找 然后 再往 上一层 找 直到 全局作用域



## js 原型 级原型链 普通函数 -> object -> function -> null



每个函数 都有 一个属性：  **prototype**  （原型对象）



会有一个 属性 constructor  进行指向该函数 



原型对象也会有 原型  —> 原型链



每个对象 的 _proto_  都是 指向 构造他的 原型对象 prototype 



```js
var person = new Person('person')
person1.__proto__ === Person.prototype
```



## js 模拟 继承



```js
class Truck extends Car{
    constructor(color,speed){
        super(color,speed)  // 复用 父的 构造函数 
        this.Container = true // 货箱
    }
}
```



## this 关键字  总是 指向 调用他的 对象  运行时绑定



this  一旦确定 就不会再进行 更改



```js
//////////////////  指向调用该函数的环境
var name = 'Jenny';
function person() {
    return this.name;
}
console.log(person());  //Jenny

因为 person（） 在 全局被调用 所以 this 指向 window 

///////////////// 指向上一层
var o = {
    a:10,
    b:{
        fn:function(){
            console.log(this.a); //undefined
        }
    }
}
o.b.fn();  this 指向 b 但是 b 没有a值 所以是 undefined 

//////////////////// 指向 new 对象 

var obj = new test();  指向 obj 

如果 函数中 有 return 对象 就指向 return 对象 

```



## 箭头函数  编译时绑定 this 



## js  执行上下文（js代码执行环境） 执行栈（后进先出）



**全局执行上下文**  只有一个  就是全局对象 window  this 指向这个 对象 

**函数执行上下文**  存在无数个 函数被调用的时候的 才会被创建  ，每次调用 都会创建一个新的

**eval** eval 函数中的 



**执行栈（后进先出）**

先压入 全局执行栈 

碰到 函数 就将 函数 上下文 压入 执行栈  

先执行栈顶的 上下文 

执行完后的 函数 将上下文直接 弹出 



## js 事件模型 



例如：加载事件 ，鼠标事件 ，自定义事件 



三阶段：

- **事件捕获**   事件从 document 一直向下传播到目标元素  检查途径点 是否绑定 事件监听函数 有就进行执行 
- **处于目标**   到达目标函数 触发目标元素的监听函数 
- **事件冒泡**  （ 从下到上传播 ）冒泡到 document 依次检查经过节点 是否绑定了事件监听函数， 有则执行





## typeof （返回表示类型的字符串） instanceof （返回布尔值）



typeof 返回 基础数据类型 ， 如果是引用数据类型  除了 function 其他无法判断 



instanceof  准确地判断复杂引用数据类型  ，但不能判断基础的数据类型 



```js
function getType(obj){
  let type  = typeof obj;
  if (type !== "object") {    // 先进行typeof判断，如果是基础数据类型，直接返回
    return type;
  }
  // 对于typeof返回结果是object的，再进行如下的判断，正则返回结果
  return Object.prototype.toString.call(obj).replace(/^\[object (\S+)\]$/, '$1'); 
}
//准确判断 数据类型
```



## 事件代理    利用 事件模型 冒泡机制 （减少内存消耗）



将  事件绑定在父元素  而不在目标上   通过冒泡 到父元素上 执行函数 

```js
// 给父层元素绑定事件
document.getElementById('list').addEventListener('click', function (e) {
    // 兼容性处理
    var event = e || window.event;
    var target = event.target || event.srcElement;
    // 判断是否匹配目标元素
    if (target.nodeName.toLocaleLowerCase === 'li') {
        console.log('the content is: ', target.innerHTML);
    }
});
```



## new 关键字 



- 创建新的对象 obj
- 对象与构建函数 通过原型链连接在一起 
- 将构建函数中的 this 绑定到新建的对象obj 上 
- 根据构建函数返回类型做判断，原始值（忽略） 返回对象（正常处理）



## ajax   

- `XMLHttpRequest `对象

  - ```js
    const xhr = new XMLHttpRequest();
    ```

- open 方法连接 

  - ```js
    xhr.open(method, url, [async][, user][, password])
    ```

- send 方法 发送到服务端 

  - ```js
    xhr.send([body])
    ```

- 对象提供的 `onreadystatechange` 事件监听服务器端你的通信状态

- 更新页面



## bind call apply  改变this指向 



**apply（this的指向， 函数接受的参数（数组形式）[1,2]）**

- 改变指向后，会立即执行原函数 
- 只是临时改变this 一次 



**call （this指向 ， 参数列表,1,2）**

- 改变指向后，会立即执行原函数 
- 只是临时改变this 一次 



**bind （this指向 ， 参数列表 1，2 ）** 会创建一个新函数 永久绑定 this 和 参数 

- 不会立即执行
- 返回一个永久改变指向的 函数



### this 指向混乱原因 

调用函数方式不同  例如普通函数 还有箭头函数调用，

- new 绑定  会绑定在新创建的对象实例上 
- call apply bind 可以明确指定 这些方法的第一个参数 
- 隐式绑定 就是通过 对象.方法名（）  this 会绑定到 该方法的对象上 
- 箭头函数  避免this 丢失  内部this 值在定义时候就确定 并且永远不会改变





普通函数 就是 谁调用指向谁   当函数被作为某个对象的方法调用时 this 就等于那个对象 

箭头函数 就是 一定义就直接指向  且后期无法通过 call apply bind 改变this 

![image-20250826201238816](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250826201238816.png)

![image-20250826201215727](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250826201215727.png)



严格模式下  没有直接挂载者的函数中this指向window 



## js 事件循环



宏任务 

- settimeout 
- 等

微任务

- promise.then 
- nextTick 



流程 ：

- 执行宏任务  遇到 微任务  就 放入 微任务事件队列（先进先出）
- 执行完宏  就执行所有微任务

​			

```js
console.log(1)
setTimeout(()=>{
    console.log(2)
}, 0)
new Promise((resolve, reject)=>{
    console.log('new Promise')
    resolve()
}).then(()=>{
    console.log('then')
})
console.log(3)

第一轮宏任务 

- 打印 1 

- settimeout进入 第二轮宏任务

- new Promise

- .then 进入第一轮 微任务 

- 打印 3


第一轮微任务 

- .then 


第二轮 宏任务 

settimeout 
```



## BOM 浏览器 对象模型  页面前进后退 滚动条



获取用户的信息 ： 浏览器版本 屏幕分辨率

调整窗口  location地址跳转



## js 内存泄漏 （未能释放已经不再使用的内存）



垃圾回收机制 ： （标记清除，引用计数）

**标记**：变量进入执行环境  标记为 “进入环境”  变量离开环境时， 则将其标记为 “离开环境”

**引用计数**： 查看资源被引用的次数 ，如果是 0 则表示 该值 不再用到了



## js 本地存储 



- cookie  
  - 不超过 4k  由一个 name 一个 value 还有 有效期 安全性 ，使用范围的可选属性 （窗口关闭或者是浏览器也不会影响 在有效时间内）
  - 但如果是  在浏览器生成 关闭浏览器 就失效了 
- sessionStorage   
  - 和 local 差不多 但是  页面关闭 就没有了 
- localStorage 
  - 持久本地 除非主动删除  同一域内共享 
  - 5M 
  - 无法设置 过期时间， 只能存字符串
- indexedDB
  - 需要数据库 开启事务
  - 大量数据 在线文档



## 函数式编程



命令式 ，声明式， 函数式 



**纯函数** 

let double = value => value * 2

- 传入指定值 返回唯一值 
- 不会造成 超出作用域外的变化  （例如：影响到 全局变量 ）



**高级函数** ：参数里面有函数组成（）



**组合与管道**： 多个函数 组合成一个函数



**柯里化** ： 多参数 转换成 嵌套的 一元函数的 过程



## js 数字精度 丢失 



1 / 3 无限不循环  内存装不下 



## 防抖 和 节流



- 节流: n 秒内只运行一次，若在 n 秒内重复触发，只有一次生效
- 防抖: n 秒后在执行该事件，若在 n 秒内被重复触发，则重新计时

场景：



```
1.频繁和服务端交互 2.输入框的自动保存事件 
```







## 是否在可视区域    场景： 图片懒加载 ，列表无限滚动， 

- **offsetTop、scrollTop**  元素上外边框 至 包含元素上内边框的像素距离 



- **getBoundingClientRec**t   返回 一个 DOMRect 对象  有 top x，y 宽高 等 属性
  -  在视窗内 会满足下面四个属性
    -  top >= 0 
    - left >= 0 
    - buttom <= 视窗高度
    - right <=  视窗宽度



- **Intersection Observer**  监听 两个 元素 是否重叠 

### 

## 大文件 上传 做断点 续传



分片 ： 将文件分隔多个数据块 



断点续传  将下载或上传任务 进行人为的 划分 为几个部分



每个部分 采用一个线程 网络故障 可以 找回 原位置 ，节省时间，

实现方式： 

- 服务器端进行返回，告知从哪里开始
- 浏览器端自行处理 

每个文件有自己的 唯一标识  通过唯一标识 判断文件上传进度 



## Ts  支持 es6  支持面向对象编程的概念：类，接口，继承，泛型 



- 有静态类型检查   

- 需要在编译的时候 进行编译成 Jscript 来 运行 

### 特性

类型批注 ： 提供在编译时 启动类型检查的静态类型 



类型推断： 没有给类型的时候，编译器 会通过 值来判断值 ，推断不出，就视为 any 类型 



接口 ： 用来描述对象的类型 



## ts 的数据类型

- boolean（布尔类型）
- number（数字类型）（支持二八十十六进制）
- string（字符串类型）
- array（数组类型）

- tuple（元组类型）  每个元素的 类型可以不一样

- enum（枚举类型）

  - 数字枚举， 字符串枚举， 异构枚举 

  - ```ts
    enum Direction {        // 相当于是 赋值
        Up,   // 值默认为 0   Up = 10   也可以进行赋值
        Down, // 值默认为 1        11
        Left, // 值默认为 2        12
        Right // 值默认为 3        13
    }
    Direction.Up =  1
    
    //字符串枚举
    enum Direction {
        Up = 'Up',
        Down = 'Down',
        Left = 'Left',
        Right = 'Right'
    }
    
    异构 就是 数字和字符串 混合起来
    ```

- any（任意类型）

- null 和 undefined 类型    什么都没有  &   没有设置值的变量 

- void 类型    表示方法没有返回值

- never 类型

- object 对象类型



## ts  interface 接口 



描述一个对象的 相关属性还有方法

例如： 用于定义 一个函数方法 接受的参数类型 

```ts
interface User {
    name: string
    age?: number   // 这个时候的 age  就是 number 或者 undefined 类型 
    readonly isMale: boolean  // 设置为 只读类型 
    say: (words: string) => string  // 也可以是一个  方法函数 
}


接口继承 
interface Father {
    color: String
}

interface Mother {
    height: Number
}

interface Son extends Father,Mother{
    name: string
    age: Number
}
```



## ts 中的  类   面向对象

```ts
class Car {
    // 字段
    engine:string;
	static width = '100px'  // 静态属性 
    // 构造函数
    constructor(engine:string) {
        this.engine = engine
    }

    // 方法
    disp():void {
        console.log("发动机为 :   "+this.engine)
    }
}

// 同样可以 使用 extend 进行 类的继承 

子类 通过 super.方法() 可以 进行父类 方法进行调用 

三种 修饰符  
public  -  自由访问
private   - 只能 class 内访问 
protect   -  class 还有 其 子类 都是可以访问的 
```



## 抽象类 （ 作为一些 子类的  基类 使用 ）



一般 不会 进行 **实例化**

```ts
abstract class Animal {  // 基本写法 
    abstract makeSound(): void;
    move(): void {
        console.log('roaming the earch...');
    }
}
```



## ts 中的 函数 



function  还有  箭头函数 



```ts
type ShortHand = (a: number) => number;  //可以确定参数类型 还有 返回数据类型


const add = (a: number, b?: number) => a + (b ? b : 0)  // 可选参数 

函数重载
```



## ts 泛型    <T>  (可以作用于：函数 接口 类)  支持多种类型 创建可重用的组件 

```ts
function returnItem<T>(para: T): T {
    return para
}

returnItem(77); // 数字类型
// 还可以 同时定义 泛型 t 还有 u 

//  接口
interface ReturnItemFn<T> {
    (para: T): T
}

const returnItem: ReturnItemFn<number> = para => para

// 类

class Stack<T> {
    private arr: T[] = []

    public push(item: T) {
        this.arr.push(item)
    }

    public pop() {
        this.arr.pop()
    }
}
const stack = new Stacn<number>()
```



**泛型 约束** 

例如 约束为 一个 object 类型  

```ts
T extends object
```



## 高级类型

```ts
command: string[] | string   |  // 常用 
    
&  T&U   交叉类型 
```



## ts 装饰器 作用于 类 方法 参数 访问器  不改变源代码，拓展功能



### 类 修饰

```ts
function addAge(constructor: Function) {
  constructor.prototype.age = 18;
}

@addAge   //给类 添加属性 
class Person{
  name: string;
  age!: number;
  constructor() {
    this.name = 'huihui';
  }
}
```



###  类 方法/属性 修饰  

修饰器 函数 接受的 参数变成  

- target   对象原型
- properkey   方法名称
- descriptor  // 类 属性没有这个   方法属性描述符

```ts
function method(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  console.log(target);
  console.log("prop " + propertyKey);
  console.log("desc " + JSON.stringify(descriptor) + "\n\n");
  descriptor.writable = false;  // 将 函数 改成只读
};
```



### 参数 修饰

- target ：当前对象的原型
- propertyKey ：参数的名称
- index：参数数组中的位置



## ts 命名空间 模块 



```ts
const a = 10;

export default a
```



### react 中的 ts 

```tsx
interface IProps {
  logo?: string;
  className?: string;
  alt?: string;
}

export const Logo = (props: IProps) => {
  const { logo, className, alt } = props;
    
    
定义 props 
```



| 特性       | JavaScript (JS) | JSX                    |
| :--------- | :-------------- | :--------------------- |
| 语言类型   | 完整编程语言    | 语法扩展               |
| 浏览器支持 | 直接支持        | 需要转译               |
| 语法       | 传统编程语法    | HTML-like 语法         |
| 主要用途   | 通用编程        | 主要用于 React UI 定义 |



### 链式调用  在每个方法 结尾 返回 实例本身 

这样就可以在 返回的对象上 调用返回 其他方法 

chain.add(198).minus(100).get(); // 输出：100  例如 



setInterval 时间内不停调用函数 （函数，时间）

直到 clearInterval 或者窗口被关闭 

settimeout 只执行一次 



### js 执行会先执行 同步然后再执行 异步 



#### 在created 中 如何获取dom 

```
只要写异步代码 ， 获取dom 是在 异步中就可以了 
```



####  为什么发送请求不在 beforeCreate  与 created 有什么区别 

```
 beforeCreate 时 拿不到 methods 中的 方法 的
 created 可以
```



#### 发送请求 要放在 created 还是 mounted 

```
看具体业务情况 例如  这个主要是 因为 父子组件 的 mounted 渲染问题
渲染父子时  父mounted 在 子mouted 后 
看先想拿到哪一部分信息 
```





### class interface type 

class  可以在运行时去实例化   创建一个对象 有他自己的属性 构造方法 还有方法  （即是 值也是 类型）

interface 描述 一个对象   应该有的属性 还有方法 

type  可以定义一个  类型别名  定义一个你自己的类型 ： 这里可以使用联合类型（可以是多种类型），交叉类型（ 合并多个类型 ） 

作映射类型 条件类型  使属性只读 属性可选 

为函数定义类型 



#### null  undefined 的区别 

 其实两个都是表示 为 无 

Null 表示 为无的对象  会被隐式转为数值为 0 

undefined  转换为数值时 为 NaN  填补坑





#### 完美解决 

constructor 可以判断基本数据还有引用 

Object.prototype.toString.call()   



#### js 的继承 



1. 原型链继承 

   ```
   funciton Parent(){}
   
   Parent.prototype.value = '父值'
   
   function chil(){}
   
   chil.prototype = Object.create(Parent.prototype)
   
   chil.prototype.constructor = chil 
   ```

2. 构造函数继承 

```
funciton Parent(name){

}

funciton child(){
	
	Parent.call(this,name)

}
```

1. 组合式继承 

   ```
   
   funciton Parent(name){
   
   }
   
   Parent.prototype.sayname = funtion(){}
   
   funciton child(){
   	
   	Parent.call(this,name)
   
   
   ```

1. class 类继承 

```

class Parent {
	
	constructor(name){}
}

class child extends Parent{

	constructor(name){
		super( name )
	}

}

```



#### js  的原型 还有原型链 



原型 ， prototype , js 中每个函数的内置属性 ，它指向一个对象 ，

对于构造函数来说   他的 prototype 属性指向的对象 就是 构造函数 生成的新的对象实例的原型对象

实例原型 ： 

```
__proto__ 
```

原型对象：

原型链 ：

```
 查找机制 ，是js 中对象属性和方法继承的基础 
 当我们 视图访问一个对象的属性 该对象如果没有定义这个方法  Js 就会在原型链上 往上找  最后原型链的顶端就是 null 
```



```js
// 1. 定义一个构造函数 Person
function Person(name, age) {
  // 这些属性将直接定义在实例本身上
  this.name = name;
  this.age = age;
}

// 2. 在 Person 的 prototype 上添加一个方法
// 这个方法不会被直接添加到每个实例上，而是被所有实例共享
Person.prototype.greet = function() {
  console.log(`你好，我叫 ${this.name}，今年 ${this.age} 岁。`);
};

// 3. 使用 new 关键字创建两个实例
const alice = new Person('Alice', 25);
const bob = new Person('Bob', 30);

// 4. 调用方法
alice.greet(); // 输出: 你好，我叫 Alice，今年 25 岁。
bob.greet();   // 输出: 你好，我叫 Bob，今年 30 岁。


alice 和 bob 是 Person 的实例，它们有自己的属性 name 和 age。

它们的 __proto__ 属性指向了 Person.prototype。

当调用 alice.greet() 时，JavaScript 引擎：

先在 alice 对象自身查找 greet 方法 -> 没找到。

然后通过 alice.__proto__ 找到它的原型 (Person.prototype) -> 找到了！，于是执行它。
```



















