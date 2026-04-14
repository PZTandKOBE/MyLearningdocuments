# 一：
## 1.什么是TS
>>ts是一门语言，这门语言与js相似。  
ts是js`类型`的超集。  
## 2.为什么要用TS
>>`.ts => .js`：编译时将变为js文件。  
ts：强类型语言  
**及时发现问题，不把问题放在运行后。**  
## 3.环境搭建
>>以管理员身份运行cmd。  x
输入`npm install -g typescript`下载安装。
# 二：
## 1.TS基本约束语法
>>字符串：`let str: string='hello';`**string要小写**  
数值：`let num: number=123;`  
布尔：`let bool: boolean=true;`  
any:`let a: any=true; a=123;`**任意类型**  
...null、undefined  
## 2.数组的约束写法
>>`let arr1: number[]=[1,2,3,4];`  
`let arr2: string[]=['a','b'];`  
`let arr3: Array<number>=[1,2,3];`  
`let arr4: (string|number)[]=[1,'2'];`//string或number类型出现在数组中  
`let arr5: [string,number]=['2',1];`//规定位置排序只能为stirng和number类型
# 三：
## 1.函数的参数和返回值约束
>>
```typescript
function fun(a:number,b:number):number//(返回值的类型)
{
    return a+b;
}
fun(a,b);
```
## 2.函数可选参数/缺省
>>符号：`？`  
附：对象属性缺省
```typescript
function fun(a:number,b?:number):number//(返回值的类型)
{   if(b){
    b=123;
    }
    return a;
}
fun(a,b);//b可有可无
```
## 3.箭头函数的约束
>>
```typescript
const fun:(paramsl:number,paramsl2:string)=>string//箭头函数的约束
 = (a:number,b:string):string//(返回值的类型)
 =>{
    return a+b;
}
fun(1,'2');
```
# 四：
## 1.interface接口
>>1.1：是一个自定义约束结构  
1.2：例子：
```typescript
interface Idata{
    a:number;
    b:string;
}
let obj:Idata={
    a:1,
    b:'你好'
}
```
# 五：
## 1.类
>>`class`关键字修饰（类似于Java）可进行约束  
## 2.修饰符
>>`public`、`protected`、`private`、`readonly`
## 3.抽象类
>>`abstract`
# 六：
## 1.什么是泛型
>>是指在定义函数、接口或类的时候，不预先指定具体的类型，而在使用的时候再指定类型的一种特性。
## 2.函数的泛型写法
>>
```typescript
function fun<T,U>(a:T,b:U):T/U{

}
fun<string,number>(1,'2');
------
interface Idata{
    length:number;
}
function fun<T extends Idata>(args:T):{
    return args.length;
}
fun<string>('123');
fun<number[]>([1,2,3]);
T、U是一个标识符
```
## 3.接口的泛型写法
>>
```typescript
interface Ires<T>{
    data:T;
    name:string;
    age:number;
}
let apple:Ires<string>={
    data:'123',
    name:"张三",
    age:123,
}
```