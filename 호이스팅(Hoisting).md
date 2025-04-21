
　
# 호이스팅
자바스크립트에서 변수나 함수 선언이 코드의 최상단으로 끌어올려지는 것처럼 동작하는 특징을 이야기한다.

　
## ✅ 변수 호이스팅
### 📍 Var
```js
console.log(x); // undefined
var x = 5;
```
- 이렇게 x를 선언하기도 전에 콘솔에 찍으면 에러가 나야하는데, 그렇지 않고 undefined가 출력된다. 
- 실제로 자바스크립트가 인식하는 것은 아래와 같다.

```js
var x;
console.log(x); // undefined
x = 5;

```
### 📍 let,const
```js
console.log(y); // ❌ ReferenceError!
let y = 10;
```
let과 const에서도 호이스팅이 동일하게 일어나지만, TDZ(Temporal Dead Zone)이 있기 때문에 에러가 출력된다.

　
## ✅ 함수 호이스팅
### 📍 함수 선언문
```js
sayHi(); // Hello!

function sayHi() {
  console.log("Hello!");
}
```
함수 선언문은 통째로 호이스팅되어서 함수호출을 상단에 해도 잘 작동한다.

　
### 📍 함수 표현식
```js
sayBye(); // ❌ TypeError: sayBye is not a function

var sayBye = function () {
  console.log("Bye!");
};
```
- 이것은 변수처럼 취급이되어서 var sayBye;만 호이스팅되고, 함수 내용은 호이스팅 되지 않는다. 
- 그래서 sayBye는 처음에 undefined상태라서 실행하려고 하면 에러가 난다.