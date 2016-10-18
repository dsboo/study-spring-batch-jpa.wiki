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
```JAVASCRIPT
var add = function(x, y){
    return x + y;
}
```