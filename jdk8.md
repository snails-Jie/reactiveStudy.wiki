## java箭头函数，lambda表达式
// 1. 不需要参数,返回值为 5  <br/>
() -> 5  <br/>
  
// 2. 接收一个参数(数字类型),返回其2倍的值  <br/>
x -> 2 * x  <br/>
  
// 3. 接受2个参数(数字),并返回他们的差值  <br/>
(x, y) -> x – y  <br/>
  
// 4. 接收2个int型整数,返回他们的和 <br/> 
(int x, int y) -> x + y  <br/>
  
// 5. 接受一个 string 对象,并在控制台打印,不返回任何值(看起来像是返回void) <br/> 
(String s) -> System.out.print(s) <br/>
## :: 用法 (类名：：方法名 )  
  1 person -> person.getAge();  等于  Person：：getAge <br/>
  2 new HashMap<>() 等于 HsahMap :: new <br/>