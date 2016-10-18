##함수정의
자바스크립트의 함수정의 방식은 아래와 같이 3가지 방식이 있다.
* 함수 선언문
* 함수 표현식
* Function() 생성자 함수

###함수리터럴
```JAVASCRIPT
/* 
   function - 키워드로 함수정의 시작
   add - 함수명
   (x,y) - 매개변수 리스트
   return x + y - 함수가 실행되었을 때 수행되는 코드
*/
function add(x, y){
   return x + y;
}
```

### 함수 선언문
위의 함수리터럴로 함수를 생성하는 것을 의미하며, 반드시 함수명이 존재한다.

### 함수 표현식
* 함수표현식에서는 함수명을 생략(익명함수) 가능하다.
* 함수명은 재귀호출을 위해 필요하다.
* 함수표현식으로 함수를 선언할 때, 선언 맨마지막에 세미콜론 사용을 강력하게 권고하고 있다.

```JAVASCRIPT
var add = function(x, y){
    return x + y;
};

var plus = add;

console.log(add(3,4));
console.log(add(5,6));
```

### Function() 생성자 함수
일반적으로 자주 사용되지 않는다.

```JAVASCRIPT
var add = new Function('x', 'y', 'return x + y');
console.log(add(3,4));
```

### 함수 호이스팅
* 함수 선언문 형태로 정의한 함수의 유효 범위는 코드의 맨 처음부터 시작한다는 것을 의미
* 따라서 함수를 선언하기 전에도 함수의 사용이 가능
* 이것은 소스 독해 및 디버깅을 어렵게 함
* 따라서 함수표현식으로 함수 선언을 권장한다.

## 함수 객체
자바스크립트는 함수도 객체로 취급하므로 프로퍼티를 가질 수 있다.

```JAVASCRIPT
function add(x, y){
    return x + y;
}

add.result = add(3,2);
add.status='OK';
```