
　
# 📌this 바인딩
- this는 js에서 현재 실행 중인 함수의 컨텍스트를 나타내는 키워드이다.
- 함수가 호출되는 방식에 따라 this가 가리키는 값이 달라진다.

　
## 1.일반 함수에서의 this
- this는 전역 객체를 가리킨다.
- 브라우저에서는 window / Node.js에서는 global을 가리킨다.

```js
function example() {
  console.log(this);  // window (브라우저에서는 전역 객체)
}
example();
```

　
## 2.객체의 메서드에서의 this
- 메서드 안에서 this는 그 메서드를 호출한 객체를 가리킨다.
```js
const obj = {
  name: '초미',
  greet: function() {
    console.log(this.name);  // '초미'가 출력됨
  }
};
obj.greet();
```

　
## 3.생성자 함수에서의 this
- 생성자 함수에서 this는 새로 생성되는 인스턴스 객체를 가리킨다.
```js
function Person(name) {
  this.name = name;
}

const person1 = new Person('린슈젠');
console.log(person1.name);  // '린슈젠' 출력
```

　
## 4.화살표 함수에서의 this
- 화살표 함수는 this를 바인딩하지 않는다. 대신 상위 스코프의 this를 가리킨다. 즉, 화살표 함수는 상위 함수의 this를 상속받는다.
```js
const obj = {
  name: '초미',
  greet: function() {
    setTimeout(() => {
      console.log(this.name);  // '초미' 출력
    }, 1000);
  }
};
obj.greet();
```

위의 예시에서 setTimeout 안의 화살표 함수는 greet 함수의 this를 그대로 사용하기 때문에 '초미'로 출력된다. 만약 화살표 함수가 아닌 일반함수였다면 undefined로 출력 되었을 것이다.

　
## 5. call,apply,bind를 사용한 this
- call,apply는 this를 호출 시 명시적으로 지정할 수 있게 한다.
- bind는 함수를 호출할 때가 아니라, 함수 자체의 this를 미리 설정할 수 있다.
```js
function greet() {
  console.log(this.name);
}

const person = { name: '초미' };

greet.call(person);  // '초미'
greet.apply(person);  // '초미'

const boundGreet = greet.bind(person);
boundGreet();  // '초미'

```