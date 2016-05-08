**`프론트엔드 개발자를 위한 자바스크립트 완벽 가이드`를 요약 정리 위키입니다.**
https://jsfiddle.net/chiyodad/2bz0vt84/3/ 참고
```html
<div id="debug"></div>
```
```javascript
var debug = {
  obj : document.getElementById("debug"),
  log : function(v){
     return debug.obj.innerHTML += (v && typeof v == 'object' ? JSON.stringify(v) : v + '') +"<br/>" ;
  }
}
```

> 더 좋은 웹용 디버거는 hika 님 소스 [참고](https://github.com/hikaMaeng/broadcast/blob/gh-pages/lesson1/index.html)
 
# 5장 참조 타입
## 5.5 Function 타입

### 함수 선언 방법
* 함수 선언 문법
```javascript
function sum(num1, num2){
  return num1 + num2 ;
}
```

* 함수 표현식
```javascript
var sum = function(num1, num2){
  return num1+num2;
};
```

변수 sum 이 함수를 참조하므로 별도의 함수 이름이 필요 없다. 
마지막에 세미콜론이 필요함.

* `Function` 생성자 이용.
```javascript
var sum = Function("num1", "num2", "return num1 + num2"); //비권장용법
```
표현식으로 평가 후 생성자 문자열을 한 번 더 평가하므로 성능에 좋지 않다.
함수는 객체 이며 함수 이름은 단순히 그를 가리키는 포인터일 뿐임을 잘 보여줌.

### 5.5.1 함수 오버로딩 불가능
```javascript
var addSomeNumber = function(num){
  return num + 100;
}

addSomeNumber = function(num){
  return num + 200;
}

console.log(addSomeNumber(100)); // 300
```
두 번째 함수를 생성하는 순간 변수 addSomeNumber의 내용을 덮어 쓴다.

### 5.5.2 함수 선언 vs 함수 표현식
> 7장에서 함수 표현식을 자세히 다룸

```javascript
console.log(sum(10, 10)); //20, 정상 수행
function sum(num1, num2){
  return num1 + num2;
} 

console.log(sum(10, 10)); //error 발생
var sumNums = function(num1, num2){
  return num1 + num2;
}
```
함수 선언식의 경우 JS 엔진이 호이스팅(Hoisting, 끌어올림) 하여 처음에 실행 컨텍스트에 추가함.
함수 표현식의 경우 sumNums 평가 시점에 함수가 생성되므로 코드 앞에서 수행 불가 : unexpected identifier 에러 발생

### 5.5.3 값처럼 쓰는 함수
함수 이름은 단지 변수일 뿐이다. 함수도 다른 `값`이 올 수 있는 자리에 어디든 올 수 있다.

```javascript
function callSomeFunction(someFunc, someArg){
  return someFunc(someArg);
}

function add10(num){
  return num + 10 ;
}

alert(callSomeFunction(add10, 10)); //20

function getGreeting(name){
  return "Hello, "+ name ;
}

alert(callSomeFunction(getGreeting, "David"));
```

좀 더 실용적인 예시
객체로 이루어진 배열을 임의의 객체 프로퍼티 기준으로 정렬
> `sort()` 함수에 대한 설명은 [MDN -  Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) 참고

```javascript
var debug = {
  obj : document.getElementById("debug"),
  log : function(objArg){
     return debug.obj.innerHTML += '\n'+objArg.toString() ;
  }
}

function createComparisonFunction(propertyName){
  console.log(propertyName);
  return function(obj1, obj2){
    var val1 = obj1[propertyName];
    var val2 = obj2[propertyName];
     console.log(val1 + " : " + val2);
    if(val1 < val2){
      return -1 ;
    } else if(val1 > val2){
      return 1;
    } else {
      return 0 ;
    }
  }
}

var data = [ { name : "David", age : 35}, {name : "Auster", age:45}] ;

data.sort(createComparisonFunction("name"));
alert(data[0].name);

data.sort(createComparisonFunction("age"));
alert(data[0].name);

```

### 5.5.4 함수의 내부 구조 (내부 객체)

* arguments
* this
* caller (ES5 이후)

#### argument
* 함수에 전달된 인자를 모두 포함하는 배열의 일종.
* 함수 매개변수를 표현하는 것이 주요 목적
* callee : arguments 객체의 소유자 함수를 가리키는 포인터

```javascript
function factorial(num){
  return num <= 1 ? 1 : num * factorial(num-1)
}
``` 
재귀 함수 수행시 `factorial`이라는 함수의 이름이 절대 변경되어서는 안된다. 
> 함수 이름 변경시 내부 로직도 수정해야함!

```javascript
function factorial(num){
  return num <= 1 ? 1 : num * arguments.callee(num-1)
}

debug.log(factorial(5));
``` 
`factorial`이라는 이름에 대한 의존성이 사라짐

```javascript
var trueFactorial = factorial;

factorial = function(){
  return 0;
}
```

#### this
* 함수가 실행 중인 컨텍스트 객체에 대한 참조
* 웹페이지 전역 스코프에서 호출하면 window 

```javascript
window.color = "red";
var o = { color : "blue" } ;

function sayColor(){
  alert(this.color); //"red"
}

o.sayColor = sayColor;
o.sayColor(); //"blue"
```

#### caller (ES5 이후)

* 해당 함수를 호출한 함수에 대한 참조 정보를 저장함.
* 전역 스코프에서 호출하면 `null` 이 저장함.

```javascript
debug.log("#### caller");

function outer(){
  inner();
  innerCallee();
}

function inner(){
  debug.log("inner.caller : "+ inner.caller); 
}

function innerCallee(){
  debug.log("callee.caller : " + arguments.callee.caller); // strict mode 에서는 에러 발생
}

outer();
```

### 5.5.5 함수 프로퍼티와 메서드
* length : 넘겨받을 인자의 수
* prototype : 모든 참조타입의 인스턴스 메서드가 존재

* apply() 
* call() 
* bind()

* toLocaleString()
* toString()
* valueOf()


#### length

```javascript
debug.log("### 5.5.5");
debug.log("#### length");

function sayName(name){
  alert(name);
}

function sum(num1, num2){
  return num1 + num2 ;
}

function sayHi(){
  alert("hi");
}

debug.log(sayName.length); //1
debug.log(sum.length); //2
debug.log(sayHi.length); //0
```

#### prototype
모든 참조 타입 인스턴스 메서드가 존재함 (6장 참조)
> ex) toString, valueOf()

#### apply() 와 call()
##### apply(this, arg)
apply() 메서드는 매개변수로 소유자 함수에 넘길 this와 매개변수 배열을 받는다.
두 번째 매개 변수는 Array의 인스턴스이거나 arguments의 객체일 수도 있다.

```javascript 

function sum(num1, num2){
  debug.log(arguments.callee.caller);
  return num1 + num2 ;
}

function callSum1(num1, num2){
  return sum.apply(this, arguments); //arguments 객체 
}

function callSum2(num1, num2){
  return sum.apply(this, [num1, num2]); // array 
}

console.log(callSum1(10, 10));
console.log(callSum2(10, 10));
```

##### call(this, arg1, arg2 ...)
call()은 기본적으로 apply()와 동일한 기능을 수행하지만 인자 전달 방식이 다르다.

```javascript
debug.log("#### call()");

function sum(num1, num2){
  debug.log(arguments.callee.caller);
  return num1 + num2 ;
}

function callSum(num1, num2){
  return sum.call(this, num1, num2); // 펼쳐서 줘야 함
}

debug.log(callSum(10, 10)); //20
```
apply 와 call은 비슷하지만 인수 전달 방식이 다르므로 대상 함수에 따라 구현하여 쓴다.


##### apply 와 call 을 이용한 context change
```javascript
debug.log("#### apply(), call() 로 this 바꾸기");

window.color ="red" ;
var o = { color : "blue"}

function sayColor(){
  debug.log(this.color);
}

sayColor(); //red
sayColor.call(this); //red
sayColor.call(window);//red
sayColor.call(o); //blue
```

#### bind() (ES5 이후)
22장에 보충 설명

```javascript
window.color ="red" ;
var o = { color : "blue"}

function sayColor(){
  debug.log(this.color);
}

var objSayColor = sayColor.bind(o);
objSayColor() //"blue"
```

#### toLocaleString(), toString(), valueOf()
* toLocaleString(), toString() : 함수 코드 자체를 string 으로 변환하여 반환(디버깅용으로만 사용할 것)
* valueOf() : 함수 자체를 반환


# 22장 고급 테크닉
## 22.1 고급 함수
### 22.1.1 안전한 타입 탐지
```javacript
```