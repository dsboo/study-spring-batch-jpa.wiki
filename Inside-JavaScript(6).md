## 객체지향 프로그래밍

자바스크립트에서는 클래스, 생성자, 메서드도 모두 함수로 구현이 가능하다.

```JAVASCRIPT
function Person(arg) {
        this.name = arg;

        this.getName = function() {
                return this.name;
        }

        this.setName = function(value) {
                this.name = value;
        }
}

var me = new Person("zzoon");
console.log(me.getName());

me.setName("iamhjoo");
console.log(me.getName());
```

위와 같이 객체를 생성하면 메모리의 낭비가 많아 아래와 같이 생성

```JAVASCRIPT

function Person(arg) {
        this.name = arg;
}

Person.prototype.getName = function() {
        return this.name;
}

Person.prototype.setName = function(value) {
        this.name = value;
}

var me = new Person("me");
var you = new Person("you");
console.log(me.getName());
console.log(you.getName());

```

## 상속

자바스크립트는 프로토타입을 이용한 상속과 클래스 기반의 상속이 가능하다.

### 프로토타입을 이용한 상속

아래 함수는 인자로 들어온 o의 자식객체를 생성하는 함수이다. 리터럴 타입을 이용한 생성

```JAVASCRIPT

function create_object(o){
    function F(){
        F.prototype = o; //부모객체를 프로토타입으로 지정함으로써 상속을 구현한다.
        return new F();
    }
}

```

jQuery의 extend함수는 사용자에게 유연하게 기능을 확장해 주는 것만이 아닌 자식 클래스를 확장할 때 유용하게 사용된다.

### 클래스 기반의 상속

클래스(함수 생성자) 기반의 상속 또한 위와 유사하게 프로토타입 체이닝을 이용한다.

```
function Person(arg) {
    this.name = arg;
}

Function.prototype.method = function(name, func) {
    this.prototype[name] = func;
}

Person.method("setName", function(value) {
    this.name = value;
});
Person.method("getName", function() {
    return this.name;
});

function Student(arg) {
}

function F() {}; //빈 함수를 정의하여 객체간을 독립적으로 만들어 준다.
F.prototype = Person.prototype;
Student.prototype = new F();
Student.prototype.constructor = Student;
Student.super = Person.prototype;

var me = new Student();
me.setName("zzoon");
console.log(me.getName());
```

## 캡슐화

C++, JAVA는 접근제어자를 통해 정보를 은닉하지만, 자바스크립트는 var 키워드를 통해 private와 같은 용도로 사용한다.

```JAVASCRIPT
 var Person = function(arg) { 
        var name = arg ? arg : "zzoon" ;
        
        return {
                getName : function() {
                        return name;
                },
                setName : function(arg) {
                        name = arg; // 접근하는 private 멤버가 변수나 배열일 경우, 얕은 복사이므로 변경될 수 있다.
                }
        };
 }
 
 var me = Person(); /* or var me = new Person(); */
 console.log(me.getName());

```