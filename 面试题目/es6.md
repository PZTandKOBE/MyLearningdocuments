## Es6 



let var  作用域 问题   const 只读变量 



## 数组拓展

...  解构   

[ ... arr1 , ... arr2 , ... arr3 ] 数组合并 

**keys()** 键名遍历 

**values()** 键值遍历 

**inludes()**  判定 数组 是否包含给定的值 

**flat()** 数组扁平化 处理 

```js
[1, 2, [3, 4]].flat()
// [1, 2, 3, 4]

[1, 2, [3, [4, 5]]].flat(2)  // 扁平层数 
// [1, 2, 3, 4, 5]
```





## 对象拓展：

Object.assign()  用于对象的合并 第一个 对象是 目标对象 ，后面的都是 源对象   替换整个 reactive 

- .keys()  ：返回 所有键名的数组 

- .values()  ： 返回 所有键值的数组 

- .entries() : 返回 所有的 键值对的数组 

  

## 函数拓展 



1. 允许 函数 参数 设置 默认值  （x,y='world'） 

2. 箭头函数  var f = () => 5;

   - 函数体内的this 对象，就是定义时 所在的对象， 而不是 使用时 所在的对象 

   - 不可以当作为构造函数 ，不可以使用 new 

3.  set map 
   - set  以 [值，值，值，值 ]    基本函数  增删改查 ， 数组遍历函数 
     - [ ... new Set(arr)  ] 去重效果 
   - map 以 [ 键：值，键：值 ]     基本函数 增删改查  size ， 数组遍历函数



## promise 异步处理 

​     

     ```js
     
     // promise 的 链式 调用 
     doSomething().then(function(result) {
       return doSomethingElse(result);
     })
     .then(function(newResult) {
       return doThirdThing(newResult);
     })
     .then(function(finalResult) {
       console.log('得到最终结果: ' + finalResult);
     })
     .catch(failureCallback);
     .finally(() => {···});
     
     // promise 的构造函数 
     const promise = new Promise(function(resolve, reject) {});


​     对象的错误 会有冒泡性质，前面所有的 .then 错误 一直下  下到被 catch 全部捕获完 
​     

     finally 无论如何都会执行 
     
     ```



all  将多个 promise 实例 封装成一个 promise 实例 

```javascript
const p = Promise.all([p1, p2, p3]);
```

三个 都是 fulfilled   ——》 fulfilled 

其中一个 是 rejected ——》 rejected 



race 将多个 promise 实例 封装成一个新的promise 实例 

```js
const p = Promise.race([p1, p2, p3]);
```



三个 状态只要有一个实例 率先改变状态， p也跟着改变 

率先改变的 实例 返回值传递给 p的回调函数      

​     

resolve 将现有对象 转换成 promise 对象 

-  对应 then 对象



reject 新promise 实例 相当于 .catch 

​     

## Promise 使用场景 实战使用  （图片加载）  解决异步问题  把异步操作队列化 让异步操作 按照我们的顺序去 操作   pending 初始状态 ，fulfilled 操作成功， rejected 操作失败  一旦状态发生改变 就不会再变 



1. 状态和协议 

2. 链式调用 

3. 错误处理 

4. 并发控制

   all()   处理多个  全部成功返回成功 一个失败 返回失败 

   race()  任何一个pro 先改变 那个整个 就进入相应状态 

5. finally 

   

#### async await 同步做异步操作  async 就立马声明是 异步函数  调用函数就会返回 promise 



#### Promise  是个对象 封装异步操作 并且可以获取成功或失败的结果

解决回调地狱的问题  难维修 难读

原理是 构造一个 promise 实例 需要传入 （resolve , reject ）两个函数参数

#### 和 async awate 区别 

都是 处理异步请求的方式 

基于promise 实现 

promise then catch 书写链式 容易造成代码层叠 不好维护 

aa 是 try catch 进行捕获异常 



- 图片加载的promise 对象函数 

  ```js
  const preloadImage = function (path) {
    return new Promise(function (resolve, reject) {
      const image = new Image();
      image.onload = resolve;
      image.onerror = reject;
      image.src = path;
    });
  };
  ```

- 基本 .then .catch 使用

  ```js
  preloadImage('https://example.com/image.jpg')
    .then(() => {
      console.log('图片加载成功');
      // 在这里可以安全地使用图片
    })
    .catch((error) => {
      console.error('图片加载失败', error);
    });
  ```

- async await 中 使用 

  ```js
  async function useImage() {
    try {
      await preloadImage('path/to/image.png');
      console.log('图片已准备好');
      // 执行需要图片的操作
    } catch (err) {
      console.log('图片加载失败', err);
    }
  }
  ```

- 预加载多张 all 的使用 

  ```js
  // 使用 Promise.all 预加载多张图片
  Promise.all([
    preloadImage('img1.jpg'),
    preloadImage('img2.jpg'),
    preloadImage('img3.jpg')
  ])
  .then(() => {
    console.log('所有图片加载完成');
    // 显示页面或执行动画
  })
  .catch((err) => {
    console.log('有图片加载失败', err);
  });
  ```

  

  ## ES6 的 module  export:  导出  import：导入

  

  

  ## ES6 decorate 装饰器 

​      

- 对类的属性的装饰 

​	可以接受三个参数  （类的原型对象， 属性名， 装饰属性名的 描述对象）

```js
// 装饰器定义
function readonly(target, name, descriptor){
  descriptor.writable = false; // 将可写属性设为false
  return descriptor;
}

// 对属性进行定义
class Person {
  @readonly
  name() { return `${this.first} ${this.last}` }
}

readonly(Person.prototype, 'name', descriptor);

```

- 类的装饰 

```js

@testable  // 装饰器的使用
@testable(true) //也是可以带上参数的
class MyTestableClass {
  // ...
}

function testable(target) {
  target.isTestable = true;
}

//带参数写法 再进行一层 函数方法的封装
function testable(isTestable) {
  return function(target) {
    target.isTestable = isTestable;
  }
}

MyTestableClass.isTestable // true  

```



#### 装饰器 不能修饰函数 



# es6的新特性 看手机去 

![image-20250829003147651](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250829003147651.png)

![image-20250829003251871](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250829003251871.png)



































