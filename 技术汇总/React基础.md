# JSX概念和本质

**什么是JSX**

JSX是JavaScript和XML的缩写，表示在**JS代码中编写HTML模板结构**。

**JSX中使用JS表达式**

在JSX中可以通过**大括号语法‘{}’**识别JavaScript中的表达式。

1.使用引号传递字符串

2.使用JavaScript变量

3.函数调用和方法调用	

<img src="C:\Users\李钏\AppData\Roaming\Typora\typora-user-images\image-20250121212224235.png" alt="image-20250121212224235" style="zoom:50%;" />



# useState

`useState`是一个React Hook(函数)，它允许我们向组件添加一个**状态变量**，从而控制组件的渲染效果。

```react
const [count, setCount] = useState(0) //解构
```

1.useState是一个函数，返回值是一个数组

2.数组中的第一个参数是状态变量，第二个参数是set函数--用来修改状态变量

3.useState函数中的参数将作为count 的初始值

*注意：修改对象状态要直接替换掉对应的状态变量而不是修改，即传入新值。

```react
function handleClick(){
    setCount((count) => count + 1); #传入新值（√）
    count ++; #修改状态变量（×）
}
```



# 组件通信

父组件传子组件：

```react

function Son (props){// props=>{name}，通过解构的方式接收
    //props对象里面包含了父组件传递过来的所有数据
    return <div>son,{props.name}<div/>
    //return <div>son,{name}<div/>
}

function App (){
    const name = "this is app name"
    return (
    	<Son name={name}/>
    )
}

export default App
```

1.props可传递任意的数据

2.props是只读对象，子组件只**能读取props中的数据**，并不能直接进行修改。

子组件传父组件：

```react
function Son ({onGetMsg}){
    //将onGetMsg解构出来
    const sonMsg = 'this is son msg'
    return(
        <button onClick={() => onGetMsg(sonMsg)}>send</button>
    )
}

function App (){
    const getMsg = (msg) => {log(msg)}
    return (
    	<Son onGetMsg={getMsg}/>
    )
}

export default App
```

# useEffect

`useEffect`是一个React Hook(函数)，用于在React组件中创建不是由事件（用户本身）引起而是**由渲染本身引起的操作**。如AJAX请求，更改DOM等等。

```react
语法：
useEffect(()=>{ },[])
```

参数1是一个函数，可以把它叫做副作用函数，在函数内部可以放置要执行的操作
参数2是一个数组（可选依赖项），在数组里放置依赖项，不同依赖项会影响第一个参数的执行，当为空数组的时候，副作用函数只会在组件渲染完毕之后**执行一次**。

<img src="C:\Users\李钏\AppData\Roaming\Typora\typora-user-images\image-20250207194301007.png" alt="image-20250207194301007" style="zoom:50%;" />





# Redux

Redux 是一个非常流行的 JavaScript 状态管理库，它可以帮助我们更好地管理应用程序的状态。在 Redux 中，有三个核心概念：Actions、Reducers 和 Store。

## Actions

Action 是一个对象，用于描述发生了什么事情。它包含一个 `type` 属性和一些其他属性，这些属性可以用于描述发生的事件。例如，我们可以创建一个 `ADD_TODO` 的 Action，来描述当用户添加一个新的待办事项时发生的事件。

```javascript
const ADD_TODO = 'ADD_TODO';

const addTodoAction = {
  type: ADD_TODO,
  text: 'Learn Redux',
  completed: false
};
```

在这个例子中，`ADD_TODO` 是一个字符串常量，用于描述 Action 的类型。`addTodoAction` 是一个 Action 对象，它包含了 `type` 属性和其他属性，用于描述添加待办事项的事件。

## Reducers

Reducer 是一个函数，用于处理 Action 并更新应用程序的状态。它接收两个参数：当前状态和一个 Action 对象。Reducer 根据 Action 的类型来决定如何更新状态，并返回一个新的状态对象。

例如，我们可以创建一个 Reducer 来处理 `ADD_TODO` Action，并在状态中添加一个新的待办事项。

```javascript
// www.javascriptcn.com code example
const initialState = {
  todos: []
};

function todoReducer(state = initialState, action) {
  switch (action.type) {
    case ADD_TODO:
      return {
        ...state,
        todos: [
          ...state.todos,
          {
            text: action.text,
            completed: action.completed
          }
        ]
      };
    default:
      return state;
  }
}
```

在这个例子中，`initialState` 是一个包含 `todos` 属性的对象，用于描述应用程序的初始状态。`todoReducer` 是一个处理 `ADD_TODO` Action 的 Reducer 函数。当接收到 `ADD_TODO` Action 时，它会创建一个新的状态对象，其中包含了一个新的待办事项。如果接收到其他类型的 Action，则返回当前状态对象。

## Store

Store 是一个包含状态（state）和 Reducer 的对象。它是 Redux 应用程序的中心，用于管理应用程序的状态。Store 提供了一些方法，用于更新状态、订阅状态的变化以及取消订阅。

例如，我们可以创建一个 Store 来管理待办事项的状态并使用 `todoReducer` 处理所有的 Action。

```javascript
import { createStore } from 'redux';

const store = createStore(todoReducer);
```

在这个例子中，`createStore` 是一个 Redux 提供的函数，用于创建一个新的 Store 对象。我们将 `todoReducer` 作为参数传递给 `createStore` 函数，用于处理所有的 Action。现在，我们可以使用 Store 的一些方法来更新状态、订阅状态的变化以及取消订阅。

```javascript
// www.javascriptcn.com code example
// 更新状态
store.dispatch({
  type: ADD_TODO,
  text: 'Learn Redux',
  completed: false
});

// 订阅状态的变化
store.subscribe(() => {
  console.log(store.getState());
});

// 取消订阅
const unsubscribe = store.subscribe(() => {
  console.log(store.getState());
});

unsubscribe();
```

在这个例子中，我们使用 `store.dispatch` 方法来更新状态，将一个新的 `ADD_TODO` Action 发送到 Store 中。我们还使用 `store.subscribe` 方法来订阅状态的变化，并在状态变化时打印状态对象。最后，我们使用 `unsubscribe` 函数取消订阅。

# Redux Toolkit

![image-20250208171622770](C:\Users\李钏\AppData\Roaming\Typora\typora-user-images\image-20250208171622770.png)

使用Redux 创建store：

![image-20250208172533408](C:\Users\李钏\AppData\Roaming\Typora\typora-user-images\image-20250208172533408.png)

使用store数据：

![image-20250208172854634](C:\Users\李钏\AppData\Roaming\Typora\typora-user-images\image-20250208172854634.png)



 ![image-20250209151557471](C:\Users\李钏\AppData\Roaming\Typora\typora-user-images\image-20250209151557471.png)



# Router

[ReactRouter——路由配置、路由跳转、带参跳转、新route配置项_react router-CSDN博客](https://blog.csdn.net/DogEgg_001/article/details/139449907)
