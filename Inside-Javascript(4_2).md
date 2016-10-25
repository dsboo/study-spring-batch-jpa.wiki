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

자바스크립트는 함수를 호출할 때, arguments 객체와 this인자가 전달되며, 함수가 호출되는 방식에 따라 this가 바인딩되는 방식이 다르다.

- 객체의 메서드 호출할 때 this 바인딩 
  => 해당 메서드를 호출한 객체로 바인딩(자바와 동일)

````JAVASCRIPT
var myObject = {
    name : 'foo',
    sayName : function(){
        console.log(this.name);
   }
};

var otherObject = { name: 'bar'};

otherObject.sayName = myObject.sayName;

myObject.sayName();  // foo
otherObject.sayName(); // bar
````

- 함수를 호출할 때 this 바인딩

자바스크립트에서 함수를 호출하면 함수 내부의 this는 전역 객체가 바인딩되면, 브라우저에서 실행하게되면 window 객체가 바인딩된다.
그리고 자바스크립트는 내부함수 호출패턴을 정의해 놓지 않았기 때문에, 함수 내부에 정의된 내부함수의 this 또한 위와 같이 전역객체가 된다.

- 생성자 함수를 호출할 때 this 바인딩

자바스크립트는 다른 언어와 달리 생성자 형식이 정해진 것이 아니라 기존 함수에 new 연산자를 붙여서 호출하면 해당 함수는 생성자 함수로 동작한다.
따라서 자바스크립트에서 생성자 역할을 하는 함수의 첫문자는 대문자로 쓰기를 권고한다.

new 연산자로 함수를 생성자로 호출하면 아래와 같은 순서로 동작

1. 빈 객체 생성 및 this 바인딩
   => 생성자 함수 내부에서는 생성된 빈 객체를 this로 활용
2. this를 통한 프로퍼티 생성
3. 생성된 객체 리턴
   => 리턴값이 명시되어 있지 않아도 this객체가 리턴됨,(일반함수에서 return이 없으면 undefined라 리턴됨)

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
