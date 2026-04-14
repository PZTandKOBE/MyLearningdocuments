## pinia 

 state 就是  属性 

action 就是 一些 操作 （异步，复杂业务）

mutation （pinia 没有）（同步操作，简单业务）通过 commit 触发

兼容 ref 响应式



- `ref()` 就是 `state` 属性
- `computed()` 就是 `getters`
- `function()` 就是 `actions`



![image-20250604234204239](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250604234204239.png)



二者对比

![image-20250604234403573](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250604234403573.png)



省去 mutation 



![image-20250604234533602](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250604234533602.png)

![image-20250604234600163](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250604234600163.png)





pinia 支持 ts  可以直接 定义 state 类型 



![image-20250604234941393](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250604234941393.png)

![image-20250604235023595](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250604235023595.png)



使用 store 解构 

const { name, doubleCount } = storeToRefs(store) 



支持 ref 
支持 .$reset()  重置

支持.$patch({ count: 10 })  批量更新



function 支持 访问其他store 

![image-20250605104205998](C:\Users\86132\AppData\Roaming\Typora\typora-user-images\image-20250605104205998.png)



支持 ts 

- Store定义自动推导类型，组件中通过`store.xxx`直接获得类型提示















