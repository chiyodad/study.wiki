** 프론트엔드 개발자를 위한 자바스크립트 완벽 가이드를 요약 정리 위키입니다. **
# 5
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
```javascript

> 변수 sum 이 함수를 참조하므로 별도의 함수 이름이 필요 없다. 
> 마지막에 세미콜론이 필요함.

* `Function` 생성자 이용.
```javascript
var sum = Function("num1", "num2", "return num1 + num2"); //비권장용법
```
> 표현식으로 평가 후 생성자 문자열을 한 번 더 평가하므로 성능에 좋지 않다.
> 함수는 객체 이며 함수 이름은 단순히 그를 가리키는 포인터일 뿐임을 잘 보여줌.