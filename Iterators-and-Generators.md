# 이터레이터와 제네레이터

* 많은 프로그래밍 언어들이 `for`문 방식에서 이터레이터 객체 방식으로 옮겨가는 추세이며,<br>ES6에서 자바스크립트에도 추가됨
* 이터레이터는 새로운 배열 메소드, 새 타입의 컬렉션(Set, Map 등)과 결합하여 <br>데이터를 효율적으로 처리할 수 있게 함
    * `for-of` 문, 전개 연산자(`...`), 비동기 프로그래밍 등에 사용
* 자바스크립트에 이터레이터가 추가된 이유와 과정부터 이해해보자.

## 반복문의 문제점

```js
var colors = ["red", "green", "blue"];

for (var i = 0, len = colors.length; i < len; i++) {
    console.log(colors[i]);
}
```	

* `for`문은 변수 `i`를 사용하여 `colors` 배열의 인덱스를 순회하고,<br>`i`가 `len`에 저장된 배열의 길이보다 더 크지 않으면 반복 실행시마다 증가시킨다.
* 반복문의 문제
    * 중첩해서 사용하고 여러 개의 변수를 유지할 필요가 있을 때 복잡도 증가
        * 복잡도가 증가하면 에러 발생이 쉬움
    * 하나의 `for`문을 작성하기 위해 많은 양의 기본 코드가 필요함
        * 이러한 특성은 더 많은 에러의 잠재적 원인이 될 수 있음
        * 유사한 코드가 여러 장소에 반복될 수 있기 때문
* 이터레이터는 복잡도를 감소시키고, 위의 에러가 발생하기 쉬운 특성을 제거함

## 이터레이터란?

* 이터레이터는 반복을 위해 설계된 특별한 인터페이스를 가진 객체
* 모든 이터레이터 객체는
    * `next()` 메소드를 가지며 객체를 리턴함
    * 리턴하는 객체는 2개의 프로퍼티를 가짐
        * `value`- 다음 값
        * `done`- 더 리턴할 값이 없을 때 `true` 리턴하는 Boolean 값
    * 이터레이터는 값 컬렉션의 위치에 대한 내부 포인터를 유지하고<br>각 `next()` 메소드 호출 시 다음 값을 리턴함.
        * 마지막 값이 리턴된 다음, `next()`를 호출하면 <br>`done`은 `true`이고 `value`는 데이터와 관련된 마지막 정보이거나 `undefined`
* 다음 예제는 ES5 를 사용하여 이터레이터를 만든 것

```js
function createIterator(items) {

    var i = 0;

    return {
        next: function() {

            var done = (i >= items.length);
            var value = !done ? items[i++] : undefined;

            return {
                done: done,
                value: value
            };

        }
    };
}

var iterator = createIterator([1, 2, 3]);

console.log(iterator.next());           // "{ value: 1, done: false }"
console.log(iterator.next());           // "{ value: 2, done: false }"
console.log(iterator.next());           // "{ value: 3, done: false }"
console.log(iterator.next());           // "{ value: undefined, done: true }"

// 이후 모든 호출
console.log(iterator.next());           // "{ value: undefined, done: true }"
```
* 위 코드 설명
    * `createIterator()` 함수는 `next()` 메소드를 가진 객체를 리턴함
    * 메소드가 호출될 때마다  `items` 배열의 다음값이 `value`로 리턴됨
    * `i`가 3일때 `done`은 `true`가 되고, 삼항 연산자에 의해 `value`에는 `undefined`가 할당
    * 마지막 데이터가 사용된 후 이터레이터의 `next()`가 호출되면,<br>ES6 이터레이터의 마지막 수행 결과로 이 두 특별한 값이 전달
* ES6에서 정한 규칙을 맞춰서 이터레이터를 만드는 것은 좀 복잡함
* 다행히 ES6에서는 제너레이터를 제공하여 훨씬 간단하게 이터레이터 객체를 만들 수 있음