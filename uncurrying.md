反柯里化的作用在与扩大函数的适用性，使本来作为特定对象所拥有的功能的函数可以被任意对象所用.
即把如下给定的函数签名
```javascript
obj.func(arg1, arg2)
```
转化成一个函数形式，签名如下：
```javascript
func(obj, arg1, arg2)
```
对反柯里化更通俗的解释可以是 函数的借用，是函数能够接受处理其他对象，通过借用泛化、扩大了函数的使用范围。
uncurrying更常见的用法是对 Javascript 内置的其他方法的 借调 而不用自己都去实现一遍。
```JavaScript
var uncurrying= function (fn) {
    return function () {
        var args=[].slice.call(arguments,1);
        return fn.apply(arguments[0],args);        
    }    
};
```
```JavaScript
var test="a,b,c";
console.log(test.split(","));

var split=uncurrying(String.prototype.split);   
console.log(split(test,','));                   //[ 'a', 'b', 'c' ]


```









----------call------------
function test(){
return Array.prototype.slice.call(arguments,1,2);
}
test([1],2,3)
[2]
----------apply------------
function test2(){
return Array.prototype.slice.apply(arguments,[1,2]);
}
test([1],2,3)
[2]