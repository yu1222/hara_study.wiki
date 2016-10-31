# List Rendering

## `v-for`

We can use the `v-for` directive to render a list of items based on an array. The `v-for` directive requires a special syntax in the form of `item in items`, where `items` is the source data array and `item` is an **alias** for the array element being iterated on:

배열을 기반으로 하는 아이템들의 리스트를 그리는 데 `v-for` 디렉티브를 사용할 수 있다. `v-for` 디렉티브는 특별한 문법을 요구하는데, `item in items` 의 형태로, `items`는 기반 데이터 배열이고, `item`은 반복되어 지는 배열의 요소를 위한 **별칭(alias)**이다.

### Basic Usage

``` html
<ul id="example-1">
  <li v-for="item in items">
    {{ item.message }}
  </li>
</ul>
```

``` js
var example1 = new Vue({
  el: '#example-1',
  data: {
    items: [
      { message: 'Foo' },
      { message: 'Bar' }
    ]
  }
})
```

Inside `v-for` blocks we have full access to parent scope properties. `v-for` also supports an optional second argument for the index of the current item.

`v-for` 블럭 안에서 부모 스코프 프로퍼티들에 모두 접근할 수 있다. `v-for`는 또한 현재 아이템의 인덱스를 선택적인 두번째 인자로 제공한다.

``` html
<ul id="example-2">
  <li v-for="(item, index) in items">
    {{ parentMessage }} - {{ index }} - {{ item.message }}
  </li>
</ul>
```

``` js
var example2 = new Vue({
  el: '#example-2',
  data: {
    parentMessage: 'Parent',
    items: [
      { message: 'Foo' },
      { message: 'Bar' }
    ]
  }
})
```

You can also use `of` as the delimiter instead of `in`, so that it is closer to JavaScript's syntax for iterators:

`in` 대신에 구분자로써 `of`를 사용할 수도 있다. 이것은 자바스크립트의 반복자(iterator)를 위한 문법과 유사하다.

``` html
<div v-for="item of items"></div>
```

### Template v-for

Similar to template `v-if`, you can also use a `<template>` tag with `v-for` to render a block of multiple elements. For example:

`v-if`를 템플릿에서 쓴 것과 유사하게, 여러 개의 엘리먼트 블럭을 그리기 위해 `v-for`와 함께 `<template>` 태그를 사용할 수 있다. 다음 예제를 보자.

``` html
<ul>
  <template v-for="item in items">
    <li>{{ item.msg }}</li>
    <li class="divider"></li>
  </template>
</ul>
```

### Object v-for

You can also use `v-for` to iterate through the properties of an object.

객체의 프로퍼티를 반복하는 데에 `v-for`를 사용할 수도 있다.

``` html
<ul id="repeat-object" class="demo">
  <li v-for="value in object">
    {{ value }}
  </li>
</ul>
```

``` js
new Vue({
  el: '#repeat-object',
  data: {
    object: {
      FirstName: 'John',
      LastName: 'Doe',
      Age: 30
    }
  }
})
```

You can also provide a second argument for the key:

키를 두번째 인자로 제공한다.

``` html
<div v-for="(value, key) in object">
  {{ key }} : {{ value }}
</div>
```

And another for the index:

그리고 인덱스도 제공한다.

``` html
<div v-for="(value, key, index) in object">
  {{ index }}. {{ key }} : {{ value }}
</div>
```

<p class="tip">When iterating over an object, the order is based on the key enumeration order of `Object.keys()`, which is **not** guaranteed to be consistent across JavaScript engine implementations.</p>

<p class="tip">객체를 반복할 때, 순서는 `Object.keys()`의 키 열거 순서를 기반으로 한다. 이 것은 자바스크립트 엔진 구현에 따라 일관성이 보장되지 **않는다**.</p>

### Range v-for

`v-for` can also take an integer. In this case it will repeat the template that many times.

`v-for` 은 숫자를 가질 수 있다. 이 경우에 그만큼 템플릿을 반복할 것이다.

``` html
<div>
  <span v-for="n in 10">{{ n }}</span>
</div>
```

### Components and v-for

> This section assumes knowledge of [Components](/guide/components.html). Feel free to skip it and come back later.

> 이 섹션은 [Components](http://vuejs.org/guide/components.html)의 지식이 있는 걸 가정한다. 맘편히 스킵하고 나중에 돌아와도 된다.

You can directly use `v-for` on a custom component, like any normal element:

일반적인 엘리먼트처럼, 커스텀 컴포넌트에 바로 `v-for`를 사용 할 수 있다.

``` html
<my-component v-for="item in items"></my-component>
```

However, this won't automatically pass any data to the component, because components have isolated scopes of their own. In order to pass the iterated data into the component, we should also use props:

그러나, 컴포넌트에 어떤 데이터가 자동적으로 보내지지는 않는다. 왜냐하면 컴포넌트는 자기만의 독립된 스코프를 가지기 때문이다. 컴포넌트 안에 반복되는 데이터를 전달하기 위해서, props를 사용하면 된다.

``` html
<my-component
  v-for="(item, index) in items"
  v-bind:item="item"
  v-bind:index="index">
</my-component>
```

The reason for not automatically injecting `item` into the component is because that makes the component tightly coupled to how `v-for` works. Being explicit about where its data comes from makes the component reusable in other situations.

컴포넌트의 `item`을 자동적으로 주입할 수 없는 이유는 컴포넌트가 `v-for` 동작 방식에 긴밀하게 결합하게 만들기 때문이다. 다른 상황에서 재사용 가능한 컴포넌트를 만드는 데이터가 어디서 온 것인지 명확하게 만든다.

Here's a complete example of a simple todo list:

여기 간단한 todo 리스트 예제가 있다.

``` html
<div id="todo-list-example">
  <input
    v-model="newTodoText"
    v-on:keyup.enter="addNewTodo"
    placeholder="Add a todo"
  >
  <ul>
    <li
      is="todo-item"
      v-for="(todo, index) in todos"
      v-bind:title="todo"
      v-on:remove="todos.splice(index, 1)"
    ></li>
  </ul>
</div>
```

``` js
Vue.component('todo-item', {
  template: '\
    <li>\
      {{ title }}\
      <button v-on:click="$emit(\'remove\')">X</button>\
    </li>\
  ',
  props: ['title']
})

new Vue({
  el: '#todo-list-example',
  data: {
    newTodoText: '',
    todos: [
      'Do the dishes',
      'Take out the trash',
      'Mow the lawn'
    ]
  },
  methods: {
    addNewTodo: function () {
      this.todos.push(this.newTodoText)
      this.newTodoText = ''
    }
  }
})
```

## key

When Vue.js is updating a list of elements rendered with `v-for`, it by default uses an "in-place patch" strategy. If the order of the data items has changed, instead of moving the DOM elements to match the order of the items, Vue will simply patch each element in-place and make sure it reflects what should be rendered at that particular index. This is similar to the behavior of `track-by="$index"` in Vue 1.x.

Vue.js는 `v-for`로 그려진 엘리먼트의 리스트를 업데이트할 때, 기본적으로 "현재 위치에서 패치(in-place patch)" 정책을 사용한다. 만약 아이템 데이터의 순서가 변경되었다면, 아이템의 순서에 매치되는 DOM 엘리먼트를 움직이는 대신에, Vue는 간단하게 현재 위치에서 각 엘리먼트를 패치하고 특정 인덱스에 그려져야 하는 지를 확인할 것이다. 이것은 Vue 1.x 의 `track-by="$indes"` 의 동작과 비슷하다.

This default mode is efficient, but only suitable **when your list render output does not rely on child component state or temporary DOM state (e.g. form input values)**.

기본적인 유형은 효율적이지만, **하위 컴포넌트나 임시적인 DOM 상태(예를 들면, 폼 입력 값)에 의존하지 않는 결과를 리스트가 그리는** 경우에는 아니다.

To give Vue a hint so that it can track each node's identity, and thus reuse and reorder existing elements, you need to provide a unique `key` attribute for each item. An ideal value for `key` would be the unique id of each item. This special attribute is a rough equivalent to `track-by` in 1.x, but it works like an attribute, so you need to use `v-bind` to bind it to dynamic values (using shorthand here):

각 노드의 id를 추적하고, 존재하는 엘리먼트를 재사용하고 재정렬할 수 있도록 Vue에게 힌트를 제공하기 위해, 각 아이템을 위한 유니크한 `key` 어트리뷰트를 제공할 필요가 있다. `key`를 위한 이상적인 값은 각 아이템의 유니크 id가 될 것이다. 이 특별한 어트리뷰트는 1.x의 `track-by`와 비슷하지만, 이것은 어트리뷰트처럼 동작하고, 동적인 값을 바인딩하는 `v-bind`를 사용할 필요가 있다(여기서는 약어를 사용한다).

``` html
<div v-for="item in items" :key="item.id">
  <!-- content -->
</div>
```

It is recommended to provide a `key` with `v-for` whenever possible, unless the iterated DOM content is simple, or you are intentionally relying on the default behavior for performance gains.

반복되는 DOM 컨텐츠가 간단하거나 의도적으로 성능 향상을 위한 기본 동작에 의존하는 게 아니라면, 가능하다면 `v-for`는 `key`를 제공하는 걸 추천한다.

Since it's a generic mechanism for Vue to identify nodes, the `key` also has other uses that are not specifically tied to `v-for`, as we will see later in the guide.

Vue가 노드를 식별하기 위한 일반적인 메커니즘이기 때문에, `key`는 `v-for`와 특별하게 묶여있지 않은 다른 경우에도 사용된다. 이것은 나중에 가이드에서 보게 될 것이다.

## Array Change Detection

### Mutation Methods

Vue wraps an observed array's mutation methods so they will also trigger view updates. The wrapped methods are:

Vue는 지켜보는 배열의 변화를 주는 메소드를 랩핑하며, 뷰 업데이트를 트리거할 것이다. 랩핑된 메소드는 다음과 같다.

- `push()`
- `pop()`
- `shift()`
- `unshift()`
- `splice()`
- `sort()`
- `reverse()`

You can open the console and play with the previous examples' `items` array by calling their mutation methods. For example: `example1.items.push({ message: 'Baz' })`.

콘솔을 열어 이전 예제의 `items` 배열에 다음 메소드들을 호출해 볼 수 있다. 예를 들면, `example1.items.push({ message: 'Baz' })`.

### Replacing an Array

Mutation methods, as the name suggests, mutate the original array they are called on. In comparison, there are also non-mutating methods, e.g. `filter()`, `concat()` and `slice()`, which do not mutate the original Array but **always return a new array**. When working with non-mutating methods, you can just replace the old array with the new one:

변경 메소드는 그 이름에서 유추할 수 있듯이, 호출된 원본 배열을 변경한다. 반면에, 변경하지 않는 메소드도 있다. 예를 들면, `filter()`, `concat()`, `slice()`이다. 원본 배열을 변경하지는 않지만 **항상 새로운 배열을 반환한다**. 변경하지 않는 메소드와 함께 동작할 때, 단지 이전 배열을 새로운 배열로 대체할 수 있다.

``` js
example1.items = example1.items.filter(function (item) {
  return item.message.match(/Foo/)
})
```

You might think this will cause Vue to throw away the existing DOM and re-render the entire list - luckily, that is not the case. Vue implements some smart heuristics to maximize DOM element reuse, so replacing an array with another array containing overlapping objects is a very efficient operation.

Vue가 존재하는 DOM을 버리고 전체 리스트를 다시 그리기 때문이라고 생각할 수 있지만 - 다행히, 그건 아니다. Vue는 DOM 엘리먼트를 최대한 재사용하도록 스마트 휴리스틱하게 동작한다. 그래서 배열을 중복 객체를 포함한 다른 배열로 대체하는 것은 매우 효율적인 작업이다.

### Caveats

Due to limitations in JavaScript, Vue **cannot** detect the following changes to an array:

자바스크립트의 한계 때문에, Vue는 배열의 다음과 같은 변화를 **탐지할 수 없다**.

1. When you directly set an item with the index, e.g. `vm.items[indexOfItem] = newValue`
2. When you modify the length of the array, e.g. `vm.items.length = newLength`

1. 인덱스를 가지고 아이템에 곧바로 값을 설정할 때. 예를 들면, `vm.items[indexOfItem] = newValue`
2. 배열의 길이를 수정할 때. 예를 들면, `vm.items.length = newLength`

To overcome caveat 1, both of the following will accomplish the same as `vm.items[indexOfItem] = newValue`, but will also trigger state updates in the reactivity system:

경고 1을 극복하기 위한 다음 두가지는 모두 `vm.items[indexOfItem] = newValue` 와 같은 작업을 하지만 리액티비티 시스템에서 상태 업데이트를 트리거한다. 

``` js
// Vue.set
Vue.set(example1.items, indexOfItem, newValue)
```
``` js
// Array.prototype.splice`
example1.items.splice(indexOfItem, 1, newValue)
```

To deal with caveat 2, you can also use `splice`:

경고 2를 처리하기 위해, `splice`를 사용할 수 있다.

``` js
example1.items.splice(newLength)
```

## Displaying Filtered/Sorted Results

Sometimes we want to display a filtered or sorted version of an array without actually mutating or resetting the original data. In this case, you can create a computed property that returns the filtered or sorted array.

가끔 변경이나 원본 데이터를 리셋하지 않고 배열을 필터링하거나 정렬한 버전을 보여주길 원한다. 이 경우, 필터링이나 정렬된 배열을 반환하는 계산된 프로퍼티를 생성할 수 있다.

For example:

다음 예제를 보자.

``` html
<li v-for="n in evenNumbers">{{ n }}</li>
```

``` js
data: {
  numbers: [ 1, 2, 3, 4, 5 ]
},
computed: {
  evenNumbers: function () {
    return this.numbers.filter(function (number) {
      return number % 2 === 0
    })
  }
}
```

Alternatively, you can also just use a method where computed properties are not feasible (e.g. inside nested `v-for` loops):

계산된 프로퍼티가 가능하지 않은 곳에는 메소드를 대신 사용할 수도 있다. (예를 들면, 중첩 `v-for` 루프 안)

``` html
<li v-for="n in even(numbers)">{{ n }}</li>
```

``` js
data: {
  numbers: [ 1, 2, 3, 4, 5 ]
},
methods: {
  even: function (numbers) {
    return numbers.filter(function (number) {
      return number % 2 === 0
    })
  }
}
```
