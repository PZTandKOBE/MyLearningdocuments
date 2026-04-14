## React  组件是 js 函数  用于构建用户界面的 js 库 

### 基础复习 

jsx 编写 标签 

```jsx
<>
	    className="avatar"   // 样式添加 
        src={user.imageUrl}   // 数据绑定 
								
		{isLoggedIn ? (        //条件渲染
        <AdminPanel />
           ) : (
        <LoginForm />
        )}

		<button onClick={handleClick}>  // 事件绑定 
         点我
        </button>
</>


// 列表渲染 
const listItems = products.map(product =>
  <li key={product.id}>
    {product.title}
  </li>
);

return (
  <ul>{listItems}</ul>
);

// state 变量 

const [count, setCount] = useState(0); 参数： 当前count 还有更新 count 的函数 


数据同步更新 

export default function MyApp() {
  const [count, setCount] = useState(0);
  function handleClick() {
    setCount(count + 1);
  }  
    /// 将count 数据 从组件中 搬出 放在父组件 中 

  return (
    <div>
      <h1>共同更新的计数器</h1>
      <MyButton count={count} onClick={handleClick} />
      <MyButton count={count} onClick={handleClick} />
    </div>
  );
}


// 子组件 接受 类似 vue 的props 接受 数据同时还有方法 

function MyButton({ count, onClick }) {
  return (
    <button onClick={onClick}>
      点了 {count} 次
    </button>
  );
}


///////////////////////////////////////////////////////////////////////react ＋ ts 

// 定义按钮 禁用 
interface MyButtonProps {
  /** 按钮文字 */
  title: string;
  /** 按钮是否禁用 */
  disabled: boolean;
}

function MyButton({ title, disabled }: MyButtonProps)

// 结合 usestate 
const [enabled, setEnabled] = useState<boolean>(false);


// vue 双向数据绑定 

/监听 输入框变化 获取 value 改变 value 

const [value, setValue] = useState("Change me");

  function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
    setValue(event.currentTarget.value);
  }

  return (
    <>
      <input value={value} onChange={handleChange} />
      <p>值： {value}</p>
    </>
  );


 /////////////////////////////////////////////////////usestate 更新对象 

// 只更新 firstName 的时候 
setPerson({
  ...person, // 复制上一个 person 中的所有字段
  firstName: e.target.value // 但是覆盖 firstName 字段 
});

```

// 使用 immer 依赖 更新深层嵌套对象 

 Immer 依赖

```jsx
const [person, updatePerson] = useImmer({
    name: 'Niki de Saint Phalle',
    artwork: {
      title: 'Blue Nana',
      city: 'Hamburg',
      image: 'https://i.imgur.com/Sd1AgUOm.jpg',
    }
  });

  function handleTitleChange(e) {
    updatePerson(draft => {
      draft.artwork.title = e.target.value;  //更新深层对象 
    });
  }
```

#### // 更新对象和更新数组 一样 

#### 不能单只更新其中一个  要从原数组中 生成一个新的数组 

|          |   避免使用 (会改变原始数组)   | 推荐使用 (会返回一个新数组）                                 |
| -------- | :---------------------------: | ------------------------------------------------------------ |
| 添加元素 |       `push`，`unshift`       | `concat`，`[...arr]` 展开语法（[例子](https://zh-hans.react.dev/learn/updating-arrays-in-state#adding-to-an-array)） |
| 删除元素 |   `pop`，`shift`，`splice`    | `filter`，`slice`（[例子](https://zh-hans.react.dev/learn/updating-arrays-in-state#removing-from-an-array)）（也可以为插入） |
| 替换元素 | `splice`，`arr[i] = ...` 赋值 | `map`（[例子](https://zh-hans.react.dev/learn/updating-arrays-in-state#replacing-items-in-an-array)） |
| 排序     |       `reverse`，`sort`       | 先将数组复制一份（[例子](https://zh-hans.react.dev/learn/updating-arrays-in-state#making-other-changes-to-an-array)） |

```jsx
///数组删除 

setTasks(tasks.filter((t) => t.id !== taskId));

///数组更新 

 setTasks(
      tasks.map((t) => {
        if (t.id === task.id) {
          return task;
        } else {
          return t;
        }
      })
    );
```



### reducer 函数 可以 将数组的 增加 删除 修改 放在一起

```jsx
减少 代码量 

function tasksReducer(tasks, action) {

  switch (action.type) {

​    case 'added': {

​      return [

​        ...tasks,

​        {

​          id: action.id,

​          text: action.text,

​          done: false,

​        },

​      ];

​    }

​    case 'changed': {

​      return tasks.map((t) => {

​        if (t.id === action.task.id) {

​          return action.task;

​        } else {

​          return t;

​        }

​      });

​    }

​    case 'deleted': {

​      return tasks.filter((t) => t.id !== action.id);

​    }

​    default: {

​      throw Error('未知 action: ' + action.type);

​    }

  }

}

///reducer 调用
const [tasks, dispatch] = useReducer(tasksReducer , initialTasks); // reducer函数 ，初始数据 

// 派发函数操作 
dispatch({
      type: 'changed',
      task: task,
    });

使用 immer 会简化操作 
```



### context 进行 祖孙级数据传参 



### 前面没讲过的hook 



useRef  保存 dom 节点



## react 面试题



**react 特性：** 

- jsx语法 
- 单向数据绑定 
- 虚拟dom  
  - 以 js 对象形式存在的 对dom 的描述 
  - 减少真实dom数的频繁更新 ，减少 重绘与回流 
  - 可以实现跨平台，一套代码多端运行 
- 声明式编程 
- component  类组件  
  - class  ... extend React.component 



## state 和 prop 

 props 是外部 传递给组件的 

 state 是 组件内部自己管理 



props 在组件内部不可修改 

state 是多变的  可以修改的



## super 还有 super（props）

类组件 继承 React.component  （基于 es6的 继承 ）所以 constructor 中必须使用 super 

super 调用 父组件的 构造函数 

调用super 过程中 无论是否传入 props 。react 都将 props 赋值给组件实例 props 属性中 



异步同步 setstate 

```jsx
// 异步  组件生命周期 或 react 合成事件 
changeText() {
  this.setState({
    message: "你好啊"
  })
  console.log(this.state.message); // Hello World
    
 // 马上获取到 新状态 
    this.setState({
    message: "你好啊"
  }, () => {
    console.log(this.state.message); // 你好啊
  });
}
// setTimeout 或者 原生 dom事件 是同步 
```



## 事件机制 ： 事件注册，事件冒泡 等 

## 原生事件 -> react 事件 -> document 挂载的事件



- react 所有 事件 都挂载在 document 对象上
- dom 元素触发事件，会冒泡到 docu 对象上 ，再进行 react事件 处理
- 所以事件执行如下 
  - 原生事件 -> react 事件 -> document 挂载的事件



## 事件绑定 ： 例onClick = { handleclick }



正确输出 this 

-  render() 中 使用 bind 
- 使用箭头函数 
- 在 constructer 中 使用Bind 
- 定义阶段使用 箭头函数 



### 结论： 定义方法的时候 就用箭头函数 



## react 组件 ： 可以使用 class 类  或者是 const，function 函数

### 两种组件的区别 ：减少 this 问题 

编写形式不同 

生命周期 

state 状态管理 函数式无状态  使用usestate的hook 就可以 

调用： 类 还需要 进行实例化对象 

类 可以继承  render函数() 组成试图层   可以有 构造函数 

```jsx
class Timer extends React.Component {
  constructor(props) {
    super(props);
    this.state = { seconds: 0 };   // 构造方法 
  }
  tick() {} // 用到的方法 
  render() {    // 视图层 render 函数 
    return (
      <div>
        Seconds: {this.state.seconds}  // 数据从父级来 
      </div>
    );
  }
}
```

函数式 

```jsx
function HelloComponent(props, /* context */) {
  return <div>Hello {props.name}</div>
}
```

笨比式，谁弄我嘲笑谁一辈子  😊🤣

```jsx
function HelloComponent(props) /* context */{
  return React.createElement(
    "div",
    null,
    "Hello ",
    props.name
  );
}
```



## react 组件通信



父传子 props 

子传父 ： 父组件 向子组件  传一个函数  通过函数回调  拿到从子组件 传回来的 值 

```jsx
// 父组件 函数 传给子组件 
getItemPrice(e) {
    this.setState({
      price: e
    });
  }

<Child getPrice={this.getItemPrice.bind(this)} />


//子组件  调用 

this.props.getPrice(e);
```



兄弟间传参 // 通过父组件进行传参 



祖孙传参 

```jsx
 const PriceContext = React.createContext('price')  // 父组件
 
 // provider 创建数据源  // comsumer 接收数据
 
<PriceContext.Provider value={100}>  //创建数据源
</PriceContext.Provider>

<PriceContext.Consumer>
    { /*这里是一个函数*/ }
    {
        price => <div>price：{price}</div>
    }
</PriceContext.Consumer>
```





## key  diff 算法 同层算法 



通过key 值 判断  元素 是新创建还是 被移动  减少 不必要的 元素渲染



## ref  访问 dom 

字符串

```jsx
<div ref="myref" />;
this.refs.myref.innerHTML = "hello";
```

ref 对象 

```jsx
<div ref={this.myRef} />;  // this.myRef = React.createRef();
const node = this.myRef.current;
```

函数 

```jsx
<div ref={element => this.myref = element} />;
const node = this.myref   / this.myRef = React.createRef();
```

### 使用 useRef !!!

```jsx
 <div ref={myref}></div>  // const myref = useRef()
 const node = myref.current;  // 获取 ref对象属性 
```



## csss 上



vue  更好  vue 牛逼 ！！ 

更简洁  

- style 标签 
- scoped 全局局部 
- lang 预处理器 

### react 上

```js
style={div1}
const div1 = {  // 写成函数
  width: "300px",
  margin: "30px auto",
  backgroundColor: "#44014C",  //驼峰法
  minHeight: "200px",
  boxSizing: "border-box"
}; 
// 但是容易混乱 
```

或者

### 使用 app.module.css 

可以 进行模块化的 css 文件导入 

### 上 unocss  ！！



## redux  也就是 pinia 全局存储 



配置  store 

会使用 到 reducer 函数 进行 



```js
const store = createStore(reducer)
store.dispatch({
  type: "INCREMENT"
})
const reducer = (state = initialState, action) => {
}
```

结合 react  使用 

```js
<Provider store = {store}>
    <App />
<Provider>
```



## react-router 路由  实现无刷新下 切换页面 



```jsx
<Route>
    
属性如下
```

- path 属性：用于设置匹配到的路径
  component 属性：设置匹配到路径后，渲染的组件
  render 属性：设置匹配到路径后，渲染的内容
  exact 属性：开启精准匹配，只有精准匹配到完全一致的路径，才会渲染对应的组件



```jsx
Link NavLink（增加样式属性）  通过路径跳转
```



### 参数传递 

三种形式 

动态路由：  /detail/:id

获取参数如下   相当于 param 参数 

```jsx
console.log(props.match.params.xxx)
```

search： /detail2?name=why&age=18

相当于 query 参数 

```jsx
console.log(props.location.search)
```

to 传入对象 

```jsx
<NavLink to={{
    pathname: "/detail2", 
    query: {name: "kobe", age: 30},
    state: {height: 1.98, address: "洛杉矶"},
    search: "?apikey=123"
  }}>
  详情2
</NavLink>
获取参数 
console.log(props.location)
```



## 路由模式 

hash 模式  url 后面是 #   **HashRouter**

​		 hash 不会发送请求，而是会触发 window 对象上的 hashchange 事件  监听 url 变化 

history 模式  允许操作浏览器 会话历史记录  **BrowserRouter**



使用方式： 作为最顶层 包裹其他组件 

```jsx
<Router>
        <Route path="/login" component={Login}/>
        <Route path="/backend" component={Backend}/>
        <Route path="/admin" component={Admin}/>
        <Route path="/" component={Home}/>
</Router>
```





## jsx 渲染成 js  jsx ->（Babel） 虚拟dom ->（render渲染）真实dom 



createElement 创建元素 

type ： 标签

attributes 属性 class 

children : 子节点 



### **触发 render**

类组件 触发 setstate 

props 来自父组件或者 祖先组件的state 发生改变 





## diff 算法



高效对比 新旧虚拟dom 找到变化之处 



**tree 层**  

同层级 节点比较 

只有删除 ，创建操作 



**component 层** 

同一个类的组件 ，继续往下 diff  

如果不是 一个类的  直接删除 组件下的所有子节点 创建新的 



**element 层**

key 



































