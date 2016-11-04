# 4. [Core ES6 features](http://exploringjs.com/es6/ch_core-features.html)

* ES6 의 핵심 기능에 대해 설명한다.
* 채택하기 쉽거나, 저자가 관심가지는 기능이라고 한다.
* 기능 설명은 ES5 코드를 통해 설명한다.

## 4.1 From `var` to `let`/`const`

* ES5에서 변수를 `var`를 통해 선언하고, 함수 스코프에 기반한다. 
* `var`의 행동은 때때로 혼란스럽다. 예제를 보자.

```javascript
var x = 3;
function func(randomize) {
    if (randomize) {
        var x = Math.random(); // (A) scope: 전체 함수
        return x;
    }
    return x; // A줄의 x에 접근
}
func(false); // undefined
```

* `func()`가 `undefined`를 반환하는 게 놀라울 수 있다. 무슨 일이 일어나는 건지 더 정확하게 반영한 코드는 아래와 같다.

```javascript
var x = 3;
function func(randomize) {
    var x;
    if (randomize) {
        x = Math.random();
        return x;
    }
    return x;
}
func(false); // undefined
```

* ES6에서는 변수를 `let`이나 `const`를 통해서 선언할 수 있다.
* 블록 스코프를 갖는다. 
* `let`은 `var`의 블록스코프 버전과 비슷하다. `const`는 마치 `let`처럼 동작하지만 값을 변경할 수 없다.
* `let`과 `const`는 더욱 엄격하게 동작하고, 더 많은 에러(예: 선언되기 전에 변수에 접근하면)를 던진다.
* 블록 스코프는 코드 조각의 유효 범위가 더 지역적으로 유지 되도록 돕는다. (블록 스코프는 4.2에서 다룸)
* 다른 언어들을 보면, 블록 스코프는 함수 스코프보다 더 많이 사용되는데, 이것은 자바스크립트와 다른 프로그래밍 언어 사이의 이동을 쉽게 한다.

* 첫 버전에서 `var`를 `let`으로 바꾸면, 다른 동작을 볼 수 있다.

```javascript
let x = 3;
function func(randomize) {
    if (randomize) {
        let x = Math.random();
        return x;
    }
    return x;
}
func(false); // 3
```

* 동작이 달라질 수 있으니, 작성된 코드에서 `var`를 무조건 `let`이나 `const`로 변경 할 수는 없다.
* 저자가 제안하는 것
    * const를 선호해라. 변경되지 않는 모든 변수들은 const을 사용할 수 있다.
    * 반면에 let은 값이 변하는 변수를 위해 사용해라.
    * var를 피해라.

* 자세한 내용 : [Variables and scoping](http://exploringjs.com/es6/ch_variables.html#ch_variables) 챕터

## 4.2 From IIFEs to blocks

* ES5에서 변수 `tmp`를 블록으로 스코프를 제한할 때, IIFE(즉시 호출 함수 표현식)으로 불리는 패턴을 사용했다.

```javascript
(function () {  // 열기 IIFE
    var tmp = ···;
    ···
}());  // 닫기 IIFE

console.log(tmp); // ReferenceError
```

* ES6에서는, 블록과 `let`선언(또는 `const` 선언)으로 간단하게 사용할 수 있다.

```javascript
{  // 블록 열기
    let tmp = ···;
    ···
}  // 블록 닫기

console.log(tmp); // ReferenceError
```

* 자세한 내용 : [Avoid IIFEs in ES6](http://exploringjs.com/es6/ch_callables.html#sec_iifes-in-es6) 챕터

## 4.3 From concatenating strings to template literals

* ES6에서, 자바스크립트는 문자열 삽입과 멀티라인 문자열을 위한 리터럴을 제공한다.

### 4.3.1 String interpolation

* ES5에서는 값과 문자열 조각을 결합하여, 값을 문자열에 넣었다.

```javascript
function printCoord(x, y) {
    console.log('('+x+', '+y+')');
}
```

* ES6에서는 템플릿 리터럴을 통해 값을 문자열에 추가할 수 있다:

```javascript
function printCoord(x, y) {
    console.log(`(${x}, ${y})`);
}
```

### 4.3.2 Multi-line strings

* 템플릿 리터럴은 멀티라인 문자열을 표현하는데 도움을 준다.
* ES5에서는 멀티라인을 표현하기 위해 아래와 같이 구현했다. 

```javascript
var HTML5_SKELETON =
    '<!doctype html>\n' +
    '<html>\n' +
    '<head>\n' +
    '    <meta charset="UTF-8">\n' +
    '    <title></title>\n' +
    '</head>\n' +
    '<body>\n' +
    '</body>\n' +
    '</html>\n';
```

* 백슬래쉬를 통해 뉴라인을 이스케이프 한다면, 좀 더 보기 좋다.(그러나 여전히 명시적으로 뉴라인을 추가해야 했다.)

```javascript
var HTML5_SKELETON = '\
    <!doctype html>\n\
    <html>\n\
    <head>\n\
        <meta charset="UTF-8">\n\
        <title></title>\n\
    </head>\n\
    <body>\n\
    </body>\n\
    </html>';
```

* ES6 템플릿 리터럴은 여러줄에 걸쳐 있을 수 있다.

```javascript
const HTML5_SKELETON = `
    <!doctype html>
    <html>
    <head>
        <meta charset="UTF-8">
        <title></title>
    </head>
    <body>
    </body>
    </html>`;
```

* 자세한 내용 : [Template literals and tagged templates](http://exploringjs.com/es6/ch_template-literals.html#ch_template-literals) 챕터

## 4.4 From function expressions to arrow functions

* ES5에서, 함수 표현식을 사용할 때 `this`를 주의 해야 한다. 
* 다음 예제에서 헬퍼 변수 역할로 `_this`를 생성하였기 때문에 `UiComponent`의 `this`를 (B)에서 접근 할수 있다.

```javascript
function UiComponent() {
    var _this = this; // (A)
    var button = document.getElementById('myButton');
    button.addEventListener('click', function () {
        console.log('CLICK');
        _this.handleClick(); // (B)
    });
}
UiComponent.prototype.handleClick = function () {
    ···
};
```

* ES6에서 화살표 함수(arrow function)를 사용하면, 이 때 `this`(A줄)를 복사해둘 필요가 없다.

```javascript
function UiComponent() {
    var button = document.getElementById('myButton');
    button.addEventListener('click', () => {
        console.log('CLICK');
        this.handleClick(); // (A)
    });
}
```

* 화살표 함수는 표현식의 값을 반환하는 짧은 콜백에 특히 편리하다.
* ES5에서, 아래 예제와 같은 콜백은 비교적 장황하다.

```javascript
var arr = [1, 2, 3];
var squares = arr.map(function (x) { return x * x });
```

* ES6에서, 화살표 함수를 이용하면 간결하게 쓸 수 있다.

```javascript
const arr = [1, 2, 3];
const squares = arr.map(x => x * x);
```

* 파라미터 정의 시, 파라미터가 1개일 때는 괄호도 뺄 수 있다. `(x) => x * x` 와 `x => x * x` 둘다 허용된다.

* 자세한 내용 : [Arrow functions](http://exploringjs.com/es6/ch_arrow-functions.html#ch_arrow-functions) 챕터

## 4.5 Handling multiple return values

* 특정 함수나 메소드는 다중 값을 배열이나 객체를 통해 반환한다.
* ES5에서 다중 값 접근을 원하면, 항상 중간 변수 생성이 필요했다.
* ES6에서는 해체(destructuring)를 통해 중간 변수를 사용하지 않을 수 있다.

### 4.5.1 Multiple return values via arrays

* `exec()`는 유사배열을 통해 캡쳐된 그룹을 반환한다.
* ES5에서는 그룹 중에서 일부만 필요하더라도, 중간 변수 (아래 예제의 `matchObj`)가 필요했다.

```javascript
var matchObj =
    /^(\d\d\d\d)-(\d\d)-(\d\d)$/
    .exec('2999-12-31');
var year = matchObj[1];
var month = matchObj[2];
var day = matchObj[3];
```

* ES6에서는 해체(destructuring)를 이용하여 위 코드를 단순하게 만들 수 있다.

```javascript
const [, year, month, day] =
    /^(\d\d\d\d)-(\d\d)-(\d\d)$/
    .exec('2999-12-31');
```

* 배열 패턴의 시작부분인 빈 슬롯은 인덱스가 0인 배열 요소를 건너뛴다.

### 4.5.2 Multiple return values via objects

* 메소드인 `Object.getOwnPropertyDescriptor()`는 _프로퍼티 디스크립터(property descriptor)_를 반환하고, 디스크립터 객체는 그 프로퍼티의 다중 값을 갖는다.
* ES5에서 객체 중 하나의 프로퍼티만 원한다 하더라도, 여전히 중간 변수(아래 예제 `propDesc`)가 필요했다.

```javascript
var obj = { foo: 123 };

var propDesc = Object.getOwnPropertyDescriptor(obj, 'foo');
var writable = propDesc.writable;
var configurable = propDesc.configurable;

console.log(writable, configurable); // true true
```

* ES6에서 해체를 사용할 수 있다.

```javascript
const obj = { foo: 123 };

const {writable, configurable} =
    Object.getOwnPropertyDescriptor(obj, 'foo');

console.log(writable, configurable); // true true
```

* `{writable, configurable}` 는 다음의 약어 이다.
```javascript
{ writable: writable, configurable: configurable }
```

* 자세한 내용 : [Destructuring](http://exploringjs.com/es6/ch_destructuring.html#ch_destructuring) 챕터

## 4.6 From `for` to `forEach()` to `for-of`

* ES5 이전에는, 배열을 다음 예제처럼 순환했다.

```javascript
var arr = ['a', 'b', 'c'];
for (var i=0; i<arr.length; i++) {
    var elem = arr[i];
    console.log(elem);
}
```

* ES5에서는, 배열 메소드 `forEach()` 를 사용할 수 있었다.

```javascript
arr.forEach(function (elem) {
    console.log(elem);
});
```

* `for` 루프는 당신이 정지 할 수 있는 장점이 있지만, `forEach()`는 간결하다는 장점이 있다.
* ES6에서는 `for-of` 루프는 두 장점을 모두 갖는다.

```javascript
const arr = ['a', 'b', 'c'];
for (const elem of arr) {
    console.log(elem);
}
```

* 각 배열의 원소의 인덱스나 값을 원한다면 새로운 배열 메소드 `entires()`와 해체, `for-of`를 사용하여 할 수 있다:

```javascript
for (const [index, elem] of arr.entries()) {
    console.log(index+'. '+elem);
}
```

* 자세한 내용 : [The for-of loop](http://exploringjs.com/es6/ch_for-of.html#ch_for-of) 챕터

## 4.7 Handling parameter default values

* ES5에서 파라미터의 기본값은 아래 예제처럼 지정했다.

```javascript
function foo(x, y) {
    x = x || 0;
    y = y || 0;
    ···
}
```

* ES6는 더 좋은 문법이 있다.

```javascript
function foo(x=0, y=0) {
    ···
}
```

* ES6에서 추가적인 이득은 파라미터 기본값은 단지 `undefined`에 의해 유발되는데, ES5 이전에서는 거짓인 값(falsy)에 의해 유발된다.

* 자세한 내용 : [Parameter default values](http://exploringjs.com/es6/ch_parameter-handling.html#sec_parameter-default-values) 챕터

## 4.8 Handling named parameters

* 자바스크립트에서 파라미터에 이름을 붙이는 일반적인 방법은 객체리터럴을 통한 것 이다(_옵션 객체 패턴_).

```javascript
selectEntries({ start: 0, end: -1 });
```

* 이 접근의 두가지 이점은 코드가 스스로를 잘 설명할 수 있고, 임의로 파라미터를 생략하기 더 쉽다는 것이다.
* ES5에서 `selectEntries()`를 다음과 같이 구현할 수 있다.

```javascript
function selectEntries(options) {
    var start = options.start || 0;
    var end = options.end || -1;
    var step = options.step || 1;
    ···
}
```

* ES6에서 파라미터 정의 시 해체 사용할 수 있고 코드는 더욱 간단해진다.

```javascript
function selectEntries({ start=0, end=-1, step=1 }) {
    ···
}
```

### 4.8.1 Making the parameter optional

* ES5에서 파라미터 `options`을 선택적으로 만들기 위해서 (A)라인을 추가 해야 한다:

```javascript
function selectEntries(options) {
    options = options || {}; // (A)
    var start = options.start || 0;
    var end = options.end || -1;
    var step = options.step || 1;
    ···
}
```

* ES6에서 파라미터 기본값으로 `{}`을 지정 할 수 있다:

```javascript
function selectEntries({ start=0, end=-1, step=1 } = {}) {
    ···
}
```

* 자세한 내용 : [Simulating named parameters](http://exploringjs.com/es6/ch_parameter-handling.html#sec_named-parameters) 챕터

## 4.9 From arguments to rest parameters

* ES5에서 함수(또는 메소드)가 임의의 개수의 인자를 받기를 원한다면, 반드시 특별한 변수인 `arguments`를 사용해야 한다:

```javascript
function logAllArguments() {
    for (var i=0; i < arguments.length; i++) {
        console.log(arguments[i]);
    }
}
```

* ES6에서 나머지 파라미터(아래 예제의 `args`)는 `...`연산자를 통해 선언 할 수 있다.

```javascript
function logAllArguments(...args) {
    for (const arg of args) {
        console.log(arg);
    }
}
```

* 뒤에 오는 파라미터에만 관심이 있다면 나머지 파라미터를 쓰면 더 좋을 것이다.

```javascript
function format(pattern, ...args) {
    ···
}
```

* ES5에서 같은 케이스를 다루려면 좀 번거로울 것이다.

```javascript
function format() {
    var pattern = arguments[0];
    var args = [].slice.call(arguments, 1);
    ···
}
```

* 나머지 파라미터는 코드를 읽기 쉽게 만들어 준다.
    * 파라미터 정의를 보는 것만으로, 함수가 가지는 파라미터 가변적인 인자가 있는 지 알 수 있다.

* 자세한 내용 : [Rest parameters](http://exploringjs.com/es6/ch_parameter-handling.html#sec_rest-parameters) 챕터

## 4.10 From `apply()` to the spread operator (`...`)

* ES5에서 배열을 `apply()`을 통해 파라미터로 변환했다.
* ES6은 이 목적을 위해 펼침 연산자(spread operator)를 갖는다.

### 4.10.1 Math.max()

* `Math.max()`는 인자 중에 제일 큰 걸 반환한다. 이것은 임의의 개수의 인자로는 동작하지만, 배열은 동작하지 않는다.

* ES5 – `apply()`

```javascript
> Math.max.apply(null, [-1, 5, 11, 3])
11
``

* ES6 – spread operator

```javascript
> Math.max(...[-1, 5, 11, 3])
11
```

### 4.10.2 `Array.prototype.push()`

* `Array.prototype.push()` 는 모든 인자를 덧붙인다. 배열을 분해해서 넣지 않는다.

* ES5 – `apply()`

```javascript
var arr1 = ['a', 'b'];
var arr2 = ['c', 'd'];

arr1.push.apply(arr1, arr2);
    // arr1는 ['a', 'b', 'c', 'd']
```

* ES6 – spread operator

```javascript
const arr1 = ['a', 'b'];
const arr2 = ['c', 'd'];

arr1.push(...arr2);
    // arr1는 ['a', 'b', 'c', 'd']
```

* 자세한 내용 : [The spread operator (...)](http://exploringjs.com/es6/ch_parameter-handling.html#sec_spread-operator) 챕터

## 4.11 From `concat()` to the spread operator (`...`)

* 펼침 연산자는 또한 피연산자의 내용을 (파괴하지 않고) 배열 원소로 바꿀 수 있다. 배열 메소드 `concat()`의 대안이 될 수 있다.

* ES5 – `concat()`

```javascript
var arr1 = ['a', 'b'];
var arr2 = ['c'];
var arr3 = ['d', 'e'];

console.log(arr1.concat(arr2, arr3));
    // [ 'a', 'b', 'c', 'd', 'e' ]
```

* ES6 – spread operator

```javascript
const arr1 = ['a', 'b'];
const arr2 = ['c'];
const arr3 = ['d', 'e'];

console.log([...arr1, ...arr2, ...arr3]);
    // [ 'a', 'b', 'c', 'd', 'e' ]
```

* 자세한 내용 : [The spread operator (...)](http://exploringjs.com/es6/ch_parameter-handling.html#sec_spread-operator) 챕터

## 4.12 From function expressions in object literals to method definitions

* 자바스크립트에서 메소드는 값이 함수인 프로퍼티 이다.
* ES5 객체 리터럴에서, 메소드는 다른 프로퍼티 처럼 생성된다. 이 프로퍼티 값은 함수 표현식을 통해 제공된다.

```javascript
var obj = {
    foo: function () {
        ···
    },
    bar: function () {
        this.foo();
    }, // trailing comma is legal in ES5
}
```

* ES6은 메소드 정의를 갖고, 메소드 생성에 대한 특별한 문법을 갖는다.

```javascript
const obj = {
    foo() {
        ···
    },
    bar() {
        this.foo();
    },
}
```
* 자세한 내용 : [Method definitions](http://exploringjs.com/es6/ch_oop-besides-classes.html#object-literal-method-definitions) 챕터

## 4.13 From constructors to classes

* ES6 클래스는 보통 함수 생성자 문법보다 더 편리 하다.

### 4.13.1 Base classes

* ES5에서는 생성자 함수를 직접 구현했다.

```javascript
function Person(name) {
    this.name = name;
}
Person.prototype.describe = function () {
    return 'Person called '+this.name;
};
```

* ES6에서 클래스는 생성자 함수에 대한 약간 더 편리한 문법을 제공한다.

```javascript
class Person {
    constructor(name) {
        this.name = name;
    }
    describe() {
        return 'Person called '+this.name;
    }
}
```
* 특히 메소드 정의에 대한 간결한 문법을 보면..
    * function 키워드는 필요치 않다.
    * 클래스의 부분들 사이에 콤마도 없다.

### 4.13.2 Derived classes

* ES5에서는 하위 클래스를 만드는 것은 복잡하고 특히 부모 생성자와 부모 프로퍼티를 참조 하는 것이 복잡했다.
* 아래 예제는 `Person`에 하위 생성자 `Employee`를 생성하는 고전적인 방법을 보여준다.

```javascript
function Employee(name, title) {
    Person.call(this, name); // super(name)
    this.title = title;
}
Employee.prototype = Object.create(Person.prototype);
Employee.prototype.constructor = Employee;
Employee.prototype.describe = function () {
    return Person.prototype.describe.call(this) // super.describe()
           + ' (' + this.title + ')';
};
```

* ES6는 `extends` 절을 통한 서브클래스 생성을 지원한다.

```javascript
class Employee extends Person {
    constructor(name, title) {
        super(name);
        this.title = title;
    }
    describe() {
        return super.describe() + ' (' + this.title + ')';
    }
}
```

* 자세한 내용 : [Classes](http://exploringjs.com/es6/ch_classes.html#ch_classes) 챕터

## 4.14 From custom error constructors to subclasses of `Error`

* ES5에서는 예외, `Error`에 대한 내장(built-in) 생성자로 서브클래스를 만드는것은 불가능했다. 
* 아래 예제는 생성자 `MyError`에게 스택 트래이스처럼 중요한 기능을 전달하는 차선책(work-around)을 보여준다.

```javascript
function MyError() {
    // Use Error as a function
    var superInstance = Error.apply(null, arguments);
    copyOwnPropertiesFrom(this, superInstance);
}
MyError.prototype = Object.create(Error.prototype);
MyError.prototype.constructor = MyError;
```

* ES6에서 모든 내장 생성자는 서브클래스를 만들수 있고, 아래 예제가 위 ES5코드와 같은 동작을 할 수 있는 이유이다.

```javascript
class MyError extends Error {
}
```

* 자세한 내용 : [Subclassing built-in constructors](http://exploringjs.com/es6/ch_classes.html#subclassing-builtin-constructors) 챕터

## 4.15 From objects to Maps

* 임의의 구조 `object`(map 같은.. 자료구조)를 사용하는 것은 항상 자바 스크립트에서 임시방편이었다.
* 더 안전한 방법은 프로토타입이 `null`인 객체를 통한 것 이다. 이 때도 문자열 '__proto__' 가 없는지 확인해야 한다. 왜냐하면 그 프로퍼티는 많은 자바스크립트 엔진에서 특별한 기능을 유발하기 때문이다.
* ES5에서는, 아래 예제처럼 맵으로써 객체 `dict`을 사용한 함수 `countWords`를 보여준다.

```javascript
var dict = Object.create(null);
function countWords(word) {
    var escapedWord = escapeKey(word);
    if (escapedWord in dict) {
        dict[escapedWord]++;
    } else {
        dict[escapedWord] = 1;
    }
}
function escapeKey(key) {
    if (key.indexOf('__proto__') === 0) {
        return key+'%';
    } else {
        return key;
    }
}
```

* ES6에서 내장 자료 구조 `Map`을 사용할 수 있다. 단점은 맵 안에서 값을 증가시키는 것은 조금 불편해진 것이다.

```javascript
const map = new Map();
function countWords(word) {
    const count = map.get(word) || 0;
    map.set(word, count + 1);
}
```

* 맵의 장점은 키로 문자열 뿐 아니라 아무값을 키로 사용할 수 있다.

* 자세한 내용 : [The dict Pattern: Objects Without Prototypes Are Better Maps](http://speakingjs.com/es5/ch17.html#dict_pattern) 섹션 & [Maps and Sets](http://exploringjs.com/es6/ch_maps-sets.html#ch_maps-sets) 챕터

## 4.16 New string methods

* ES6 표준 라이브러리는 문자열에 관한 여러개의 새로운 메소드를 제공한다.

* `indexOf` → `startsWidth`

```javascript
if (str.indexOf('x') === 0) {} // ES5
if (str.startsWith('x')) {} // ES6
```

* `indexOf` → `endsWith`

```javascript
function endsWith(str, suffix) { // ES5
  var index = str.indexOf(suffix);
  return index >= 0
    && index === str.length-suffix.length;
}
str.endsWith(suffix); // ES6
```

* `indexOf` → `includes`

```javascript
if (str.indexOf('x') >= 0) {} // ES5
if (str.includes('x')) {} // ES6
```

* `join` → `repeat` (ES5 방법은 문자열 반복하는 꼼수(hack))

```javascript
new Array(3+1).join('#') // ES5
'#'.repeat(3) // ES6
```

* 자세한 내용 : [New string features](http://exploringjs.com/es6/ch_strings.html#ch_strings) 챕터

## 4.17 New Array methods

* ES6에서 몇가지 새로운 배열 메소드가 있다.

### 4.17.1 From `Array.prototype.indexOf` to `Array.prototype.findIndex`

* 후자는 `NaN`을 발견하는데 사용 할 수 있지만 전자는 발견하지 못한다.

```javascript
const arr = ['a', NaN];

console.log(arr.indexOf(NaN)); // -1
console.log(arr.findIndex(x => Number.isNaN(x))); // 1
```

* 또한, `Number.isNaN()`은 `NaN`을 확인하는 안전한 방법을 제공한다. (왜냐하면 이것은 숫자가 아닌 걸 숫자로 강제로 변환하지 않기 때문이다.)

```javascript
> isNaN('abc')
true
> Number.isNaN('abc')
false
```

### 4.17.2 From `Array.prototype.slice()` to `Array.from()` or the spread operator

* ES5에서는 `Array.prototype.slice()`는 유사 배열을 배열로 변경하는데 사용했다.
* ES6에서는 `Array.from()`을 사용한다.

```javascript
var arr1 = Array.prototype.slice.call(arguments); // ES5
const arr2 = Array.from(arguments); // ES6
```

* 값이 이터러블(배열같은 DOM 데이터 구조처럼)이면 펼침 연산자(`...`)를 사용하여 배열로 만들 수 있다.

```javascript
const arr1 = [...'abc'];
    // ['a', 'b', 'c']
const arr2 = [...new Set(['b', 'b', 'a', 'b'])];
    // ['b', 'a']
```

### 4.17.3 From `apply()` to `Array.prototype.fill()`

* ES5에서는, `apply()`를 `undefined`로 채워진 임의의 길이의 배열을 생성하는 꼼수로 사용할 수 있었다.

```javascript
// ES5: same as Array(undefined, undefined)
var arr1 = Array.apply(null, new Array(2));
    // [undefined, undefined]
```

* ES6에서는, `fill()` 로 더 간편하게 쓸 수 있다.

```javascript
const arr2 = new Array(2).fill(undefined);
    // [undefined, undefined]
```

* 만약 임의의 값으로 채운 배열을 생성하길 원한다면, `fill()` 이 훨씬 편하다.

```javascript
// ES5
var arr3 = Array.apply(null, new Array(2))
    .map(function (x) { return 'x' });
    // ['x', 'x']

// ES6
const arr3 = new Array(2).fill('x');
    // ['x', 'x']
```
* `fill()`은 모든 배열의 요소를 주어진 값으로 대체한다. 구멍들이 마치 요소처럼 처리된다.

* 자세한 내용 : [Creating Arrays filled with values](http://exploringjs.com/es6/ch_arrays.html#sec_creating-filled-arrays) 섹션

## 4.18 From CommonJS modules to ES6 modules

* ES5에서는, AMD 문법 또는 CommonJS 문법 기반인 모듈 방식이 대개 "[the revealing module pattern](http://christianheilmann.com/2007/08/22/again-with-the-module-pattern-reveal-something-to-the-world/)"같은 수동적인 방법을 교체 하고 있었다.
* ES6는 내장으로 모듈을 지원한다.
    * 유감스럽게도 아직 네이티브로 제공하는 자바스크립트 엔진은 없다. 그러나 browserify, webpack, jspm 같은 툴을 사용하면, future-proof한 코드를 사용할 수 있게 된다.

### 4.18.1 Multiple exports

#### 4.18.1.1 Multiple exports in CommonJS

* CommonJS에서 여러 개체를 익스포트는 다음과 같다.

```javascript
//------ lib.js ------
var sqrt = Math.sqrt;
function square(x) {
    return x * x;
}
function diag(x, y) {
    return sqrt(square(x) + square(y));
}
module.exports = {
    sqrt: sqrt,
    square: square,
    diag: diag,
};

//------ main1.js ------
var square = require('lib').square;
var diag = require('lib').diag;

console.log(square(11)); // 121
console.log(diag(4, 3)); // 5
```

* 한편으로, 객체로 전체 모듈을 임포트할 수 있고, 그것을 통해 `square`나 `diag`에 접근할 수 있다.

```javascript
//------ main2.js ------
var lib = require('lib');
console.log(lib.square(11)); // 121
console.log(lib.diag(4, 3)); // 5
```

#### 4.18.1.2 Multiple exports in ES6

* ES6에서, 다중 익스포트는 네임드 익스포트(named exports)로 불리고 아래 예제처럼 쓴다.

```javascript
//------ lib.js ------
export const sqrt = Math.sqrt;
export function square(x) {
    return x * x;
}
export function diag(x, y) {
    return sqrt(square(x) + square(y));
}

//------ main1.js ------
import { square, diag } from 'lib';
console.log(square(11)); // 121
console.log(diag(4, 3)); // 5
```

* 객체로 모듈 임포트 하는 문법은 다음((A) 라인)에서 볼 수 있다:

```javascript
//------ main2.js ------
import * as lib from 'lib'; // (A)
console.log(lib.square(11)); // 121
console.log(lib.diag(4, 3)); // 5
```

### 4.18.2 Single exports

#### 4.18.2.1 Single exports in CommonJS

* Node.js는 CommonJS를 확장하였고 `module.exports`를 통해 모듈로 부터 하나의 값으로 익스포트 하게 한다.

```javascript
//------ myFunc.js ------
module.exports = function () { ··· };

//------ main1.js ------
var myFunc = require('myFunc');
myFunc();
```

#### 4.18.2.2 Single exports in ES6

* ES6에서, `exprot default`를 통해 같은 동작을 한다.

```javascript
//------ myFunc.js ------
export default function () { ··· } // no semicolon!

//------ main1.js ------
import myFunc from 'myFunc';
myFunc();
```

* 자세한 내용 : [Modules](http://exploringjs.com/es6/ch_modules.html#ch_modules) 챕터

## 4.19 What to do next

* 뒤 챕터에서는 기능 하나씩 쭉 소개한다.
