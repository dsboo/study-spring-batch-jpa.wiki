## 함수 호출과 this

### argument 객체

- 엄격한 언어와 달리 함수를 호출할 때 함수 형식에 맞춰 인자를 넘기지 않아도 에러가 발생하지 않음

````JAVASCRIPT
function fun(arg1, arg2){
    console.log(arg1, arg2);
}

fun(); // undefined undefined
fun(1); // 1 undefined
fun(1, 2); // 1, 2
fun(1, 2, 3); // 1, 2
````

- 자바스크립트는 함수를 호출할 때, 인수들과 암묵적으로 arguments 객체가 내부로 전달되며 arguments 객체에는 인자들이 배열형태로 저장되어 있음
- 해당 객체는 실제 배열이 아닌 유사 배열 객체임에 주의
- 따라서 이 속성을 이용해 아래와 같이 가변인자를 받을 수 있다.

````JAVASCRIPT
function fun(){
    var result = 0;
    for(var i = 0; i < arguments.length; i++){
        result += arguments[i];
    }

    return result;
}

console.log(fun(1, 2)); // 3
console.log(fun(1, 2, 3)); // 6
````

### 호출패턴과 this 바인딩

## 프로토타이프 체이닝

### 프로토타입의 두가지 의미

### 객체 리터럴 방식으로 생성된 객체의 프로토타입 체이닝

### 생성자 함수로 생성된 객체의 프로토타입 체이닝

### 프로토타입 체이닝의 종점

### 기본 데이터 타입 확장

### 프로토타입도 자바스크립트 객체다

### 프로토타입 메서드와 this 바인딩

### 디폴트 프로토타입은 다른 객체로 변경이 가능하다.

### 객체의 프로퍼티 읽기나 메서드를 실행할 때만 프로토타입 체이닝이 동작한다.

