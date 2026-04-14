# TS 进阶

好了 相信你已经学完了上一个md TS核心语法 今天我们来讲一下 TS 的进阶基础



## 函数重载

这里首先要知道 其实在 JS 中是不支持函数重载的 但是 TS 为了更加高效的复用代码 就添加了这个功能
啥叫重载 其实就是同一个名称的函数，但是返回参数或者是传入参数不同，这就是函数重载

下面举一个例子

```ts
//重载签名1：当传入 string 时，返回 string
fuction hello (name: string): string 

//重载签名2：当传入 number 时，返回 string
fuction hello (age: number): string

//实现签名：实际处理逻辑，必须兼容上面两种情况
fuction hello (value: string | number): string{
	if (typeof value === 'string')
    {
        return '你好 我的名字是' + value
    } 
    else if (typeof value === 'number')
    {
        return '你好 我的年龄是' + value
    }
    else
    {
        return '非法格式'
    }
}

hello('abc')
hello(18)
```



## 接口继承

上一个md我们已经简单的介绍了一下接口 接口除了可以设置一些类型的设置以外 也可以拿来继承
其实也很简单 就跟java继承一样

```ts
interface Parent {
    name: string
    age: number
}

interface Child extends Parent { //注意这里使用了 extend 关键字
	birthday: string  //当你 extends Parent 时 你就已经自动有了父类的属性了
}

const myObj: Child = {//所以这里需要填入三个属性
	name: 'pzt'
    age: 19
    birthday: '20202020'
}
```



## 类的修饰符

类是我们在实际开发中常用的代码组织形式 所以 TS 针对类设计了很多新功能

现在我们一步一步开始讲解
现在先设置一个简单的类

```ts
class Article{
    //构造方法
      constructor(title: string , content: string){
        this.title = title
        this.content = content
    }
}

//注意 如果在 JS 中 你这样子写是完全没有问题的 但是在 TS 中 这样子写就会满屏报错 为啥呢
//这是因为 TS 要求类属性必须要先声明才能使用
//其实这里就跟java很像了 那么我们现在需要怎么做才能正确书写呢 

class Article{
    title: string
	content: string
    
      constructor(title: string , content: string){
        this.title = title
        this.content = content
    }
}
//先声明再去使用 现在就完全没有问题了
```

现在问题来了：`title` 和 `content` 默认是 `public` 的，意味着外部可以随意访问和修改。但在实际业务中，我们可能希望某些属性不能被外部直接访问。
其实就是跟Java差不多

TypeScript 提供了三种访问修饰符：

#### 1. public - 公开的（默认）

```ts
class Article {
  public title: string      // 显式声明为 public
  public content: string    // 可以不写，默认就是 public
  
  constructor(title: string, content: string) {
    this.title = title
    this.content = content
  }
}

const article = new Article('TypeScript教程', '内容...')
console.log(article.title)   // 外部可以访问
article.title = '新标题'      // 外部可以修改
```

#### 2. private - 私有的

```ts
class Article {
  public title: string
  private content: string    // 私有属性，只能在类内部访问
  
  constructor(title: string, content: string) {
    this.title = title
    this.content = content
  }
  
  // 通过公开方法间接访问私有属性
  public getContent(): string {
    return this.content  // 类内部可以访问
  }
  
  private validateContent(): boolean {  // 私有方法
    return this.content.length > 0
  }
}

const article = new Article('TS教程', '详细内容')
console.log(article.title)       // 可以访问
// console.log(article.content)  // 报错：私有属性不能访问
// article.validateContent()     // 报错：私有方法不能调用
console.log(article.getContent()) // 通过公开方法获取
```

#### 3. protected- 受保护的

```ts
class Article {
  public title: string
  protected content: string   // 受保护属性，子类可以访问
  
  constructor(title: string, content: string) {
    this.title = title
    this.content = content
  }
}

class DraftArticle extends Article {
  private draftStatus: string = '草稿'
  
  public showInfo(): void {
    console.log(this.title)    // public - 可以访问
    console.log(this.content)  // protected - 子类可以访问
    // console.log(this.draftStatus) // 自己的私有属性
  }
}

const draft = new DraftArticle('草稿标题', '草稿内容')
console.log(draft.title)        // public - 可以访问
// console.log(draft.content)    // protected - 外部不能访问
draft.showInfo()                // 可以正常工作
```

#### 4.redonly 只读修饰符

有些属性一旦设置就不应该被修改：

```ts
class Article {
  public readonly id: number      // 只读属性
  public title: string
  private readonly createdAt: Date  // 私有只读
  
  constructor(id: number, title: string) {
    this.id = id
    this.title = title
    this.createdAt = new Date()
  }
  
  public updateTitle(newTitle: string): void {
    this.title = newTitle  // 普通属性可以修改
    // this.id = 2          // 只读属性不能修改
    // this.createdAt = new Date() // 只读属性不能修改
  }
  
  public getCreateTime(): string {
    return this.createdAt.toISOString()  // 可以读取
  }
}

const article = new Article(1, 'TS教程')
console.log(article.id)      // 1 - 可以读取
// article.id = 2            // 不能修改
```

#### 5.static 静态成员

属于类本身而不是实例的属性和方法：

```ts
class Article {
  // 实例属性（每个实例独立）
  public title: string
  private views: number = 0
  
  // 静态属性（所有实例共享）
  static totalArticles: number = 0
  private static readonly MAX_ARTICLES: number = 1000
  
  constructor(title: string) {
    this.title = title
    
    // 每创建一个文章，总数+1
    Article.totalArticles++
    
    if (Article.totalArticles > Article.MAX_ARTICLES) {
      throw new Error('超过最大文章数量限制')
    }
  }
  
  // 实例方法
  public addView(): void {
    this.views++
  }
  
  public getViews(): number {
    return this.views
  }
  
  // 静态方法（工具方法）
  static getTotalArticles(): number {
    return Article.totalArticles
  }
  
  static isValidTitle(title: string): boolean {
    return title.length > 0 && title.length <= 100
  }
}

// 使用静态成员
console.log(Article.totalArticles)     // 0
console.log(Article.getTotalArticles()) // 0
console.log(Article.isValidTitle('标题')) // true

// 创建实例
const article1 = new Article('文章1')
const article2 = new Article('文章2')

console.log(Article.getTotalArticles()) // 2

// 实例不能访问静态成员
// console.log(article1.totalArticles)  // undefined
// article1.getTotalArticles()           // 报错
```

### 参数属性语法

现在你会不会觉得卧槽好麻烦啊 每次都得先声明再赋值 其实TS还提供了一种参数属性语法

```ts
class Article2 {
  constructor(
    public title: string,      // 自动声明并初始化 public title
    public content: string,    // 自动声明并初始化 public content
    private views: number,     // 自动声明并初始化 private views
    protected author?: string  // 可选参数也支持
  ) {}
}
```

现在是不是简洁多了！！！！



## 存取器

这里其实是啥呢 你可以理解为 java 设置类的时候创建的 getter 跟 setter 方法
但是 TS 提供了一种单独的设置方法
现在我给你讲解一下

```ts
class User {
	private _password: string = '' //这里一般来说我们建议在私有属性的名称前缀加上一个_ 但是具体情况还是要看大家做项目的时候的代码规范文档
	
    get password(): string {
        return '******' //这里我们不希望他看到我们的密码 所以一般都是返回*
    }
    
    set password(newPass: string) {
		this._password = newPass //这里就是可以设置新密码 但是不可读取密码
	}
}
//其实就是设置对应的 getter 跟 setter 
```



## 抽象类

这里其实就跟java没啥区别了
首先我声明一下为啥需要抽象类以防有些同学没有学过java的
这里你需要记住的概念是：抽象类只能是父类
拿手机举一个例子吧
我现在是小米手机品牌
我刚出道的时候是不是只有小米系列还没有后来的红米系列
那么这个时候我构造一个类

```ts
abstract class Phone{ //这里是不是相当于一个父类 因为我不能预测我以后会推出红米系列
	abstract name: sting //这里就定义了一个属性
}

class Xiaomi extends Phone{
    name: string = xiaomi //现在我推出了小米系列
}

//若干年后 我又推出了红米系列
class Redmi extends Phone{
    name: string = Redmi //现在你能理解为啥要有抽象类了吧
}
```



## 类实现接口

哎呦我去了 学了java的真是享大福了
这个跟java也没啥区别
其实就是类通过implements 关键词来实现接口
我就举一个例子吧

```ts
interface Animal {
    name: string
    get sound(): string
}

class Dog implements Animal {//注意 实现接口的时候必须要所有方法跟属性都得覆盖
    name: string = 'Dog'
    get sound () {
        return '旺旺旺'
    }
}

//当然你也可以实现多个接口
interface B {
    age: number
}

class Dog implements Animal , B {
    name: string = 'Dog'
    age: number = 2
    get sound () {
        return '旺旺旺'
    }
}
```



## 泛型类

泛型类允许你创建**可以处理多种类型**的类，同时保持类型安全。简单说就是把类型作为参数传给类
首先抛出一个问题

```ts
// 没有泛型：每种类型都要写一个类
class NumberStorage {
  private data: number[] = []
  
  add(item: number): void {
    this.data.push(item)
  }
  
  get(index: number): number {
    return this.data[index]
  }
}

class StringStorage {
  private data: string[] = []
  
  add(item: string): void {
    this.data.push(item)
  }
  
  get(index: number): string {
    return this.data[index]
  }
}

//使用 any：失去类型安全
class AnyStorage {
  private data: any[] = []
  
  add(item: any): void {
    this.data.push(item)
  }
  
  get(index: number): any {
    return this.data[index]
  }
}

const storage = new AnyStorage()
storage.add(123)
storage.add('hello')
const item = storage.get(0)  // item 类型是 any，没有类型保护
item.toUpperCase()  // 运行时错误：number 没有 toUpperCase
```

那么如何使用泛型类解决呢

```ts
// 泛型类：既复用代码，又保持类型安全
class Storage<T> {
  private data: T[] = []
  
  add(item: T): void {
    this.data.push(item)
  }
  
  get(index: number): T {
    return this.data[index]
  }
  
  getAll(): T[] {
    return [...this.data]
  }
}

// 使用不同类型的 Storage
const numberStorage = new Storage<number>()
numberStorage.add(123)
numberStorage.add(456)
// numberStorage.add('hello')  // ❌ 报错：不能添加 string
const num = numberStorage.get(0)  // num 类型是 number

const stringStorage = new Storage<string>()
stringStorage.add('hello')
stringStorage.add('world')
const str = stringStorage.get(0)   // str 类型是 string
```

下面我介绍一下基本语法

```ts
class 类名<泛型参数, 泛型参数2, ...> {
  // 可以使用泛型参数作为类型
  private property: T
  
  constructor(value: T) {
    this.property = value	
  }
  
  method(param: T): T {
    return param
  }
}
```



# 完结撒花

好了 现在ts进阶也告一段落 以后如果我有空还会写一点ts的文档的 祝大家学习顺利 加油！！！