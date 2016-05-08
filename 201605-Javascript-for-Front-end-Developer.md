**`프론트엔드 개발자를 위한 자바스크립트 완벽 가이드`를 요약 정리 위키입니다.**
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
