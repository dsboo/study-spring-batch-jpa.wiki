## 객체지향 프로그래밍

자바스크립트에서는 클래스 생성다 메서드도 모두 함수로 구현이 가능하다.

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
