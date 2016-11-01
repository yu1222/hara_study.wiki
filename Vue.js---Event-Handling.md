# Event Handling

## Listening to Events

DOM 이벤트를 듣고 트리거되었을 때 어떤 자바스크립트가 동작하기 원할 때 `v-on` 디렉티브를 사용할 수 있다.

다음 예제를 보자.

``` html
<div id="example-1">
  <button v-on:click="counter += 1">Add 1</button>
  <p>The button above has been clicked {{ counter }} times.</p>
</div>
```
``` js
var example1 = new Vue({
  el: '#example-1',
  data: {
    counter: 0
  }
})
```

## Method Event Handlers

많은 이벤트 핸들러를 위한 로직은 점점 더 복잡해질텐데, 자바스크립트에서 `v-on` 어트리뷰트의 값을 간단하게 유지하는 건 가능하지 않다. 그렇기 때문에 `v-on`은 호출하기를 원하는 메소드의 이름도 허용한다.

다음 예제를 보자.

``` html
<div id="example-2">
  <!-- `greet` is the name of a method defined below -->
  <button v-on:click="greet">Greet</button>
</div>
```

``` js
var example2 = new Vue({
  el: '#example-2',
  data: {
    name: 'Vue.js'
  },
  // define methods under the `methods` object
  methods: {
    greet: function (event) {
      // `this` inside methods points to the Vue instance
      alert('Hello ' + this.name + '!')
      // `event` is the native DOM event
      alert(event.target.tagName)
    }
  }
})

// you can invoke methods in JavaScript too
example2.greet() // -> 'Hello Vue.js!'
```

## Methods in Inline Handlers

메소드 이름으로 곧바로 바인딩하는 대신에, 인라인 자바스크립트 구문(statement)으로 메소드를 사용할 수도 있다.

``` html
<div id="example-3">
  <button v-on:click="say('hi')">Say hi</button>
  <button v-on:click="say('what')">Say what</button>
</div>
```
``` js
new Vue({
  el: '#example-3',
  methods: {
    say: function (message) {
      alert(message)
    }
  }
})
```

가끔 원본 DOM 이벤트를 인라인 핸들러 구문에서 접근할 필요가 있을 수 있다. 특별한 변수인 `$event` 를 사용해서 메소드에 전달할 수 있다.

``` html
<button v-on:click="warn('Form cannot be submitted yet.', $event)">Submit</button>
```

``` js
// ...
methods: {
  warn: function (message, event) {
    // now we have access to the native event
    if (event) event.preventDefault()
    alert(message)
  }
}
```

## Event Modifiers

이벤트 핸들러 안에서 `event.preventDefault()` 나 `event.stopPropagation()`을 호출하는 건 굉장히 일반적이다. 메소드 안에서 쉽게 호출할 수 있지만, 메소드가 DOM 이벤트를 상세하게 다루는 것보다는 순수하게 데이터 로직에 대한 부분만 있다면 더 좋을 것이다.

이런 문제를 해결하기 위해, Vue는 `v-on`에 **이벤트 수정자(event modifiers)** 를 제공한다. 수정자는 디렉티브에 뒷쪽에 점(.) 표시를 덧붙여서 나타낸다.

- `.stop`
- `.prevent`
- `.capture`
- `.self`

``` html
<!-- the click event's propagation will be stopped -->
<a v-on:click.stop="doThis"></a>

<!-- the submit event will no longer reload the page -->
<form v-on:submit.prevent="onSubmit"></form>

<!-- modifiers can be chained -->
<a v-on:click.stop.prevent="doThat"></a>

<!-- just the modifier -->
<form v-on:submit.prevent></form>

<!-- use capture mode when adding the event listener -->
<div v-on:click.capture="doThis">...</div>

<!-- only trigger handler if event.target is the element itself -->
<!-- i.e. not from a child element -->
<div v-on:click.self="doThat">...</div>
```

## Key Modifiers

키보드 이벤트를 들을 때, 주로 키 코드를 체크할 필요가 있다. Vue는 키 이벤트를 들을 때, `v-on`을 위한 키 수정자를 추가할 수 있도록 한다.

``` html
<!-- only call vm.submit() when the keyCode is 13 -->
<input v-on:keyup.13="submit">
```

모든 키코드를 기억하는 건 번거롭기 때문에, Vue는 자주 사용되는 키를 위한 약어를 제공한다.

``` html
<!-- same as above -->
<input v-on:keyup.enter="submit">

<!-- also works for shorthand -->
<input @keyup.enter="submit">
```

키 수정자 약어의 모든 항목들이다.

- enter
- tab
- delete (captures both "Delete" and "Backspace" keys)
- esc
- space
- up
- down
- left
- right

전역 `config.keyCodes` 객체를 통해서 [커스텀 키 수정자 약어를 정의](http://vuejs.org/api/#keyCodes) 할 수도 있다.

``` js
// enable v-on:keyup.f1
Vue.config.keyCodes.f1 = 112
```

---
### keyCodes

- **타입:** `{ [key: string]: number }`

- **기본값:** `{}`

- **사용법:**

  ``` js
  Vue.config.keyCodes = {
    v: 86,
    f1: 112,
    mediaPlayPause: 179
  }
  ```

  v-on 을 위한 커스텀 키 약어를 정의한다.
---

## Why Listeners in HTML?

이러한 이벤트 접근 방식이 "관심사의 분리"에 대한 좋은 옛 규칙을 위반하는 것이 우려될 수 있다. 안심해라 - 모든 Vue 핸들러 함수와 표현식은 엄격하게 현재 뷰를 다룰 ViewModel과 바인딩되기 때문에, 유지보수의 어려움은 발생하지 않는다. 사실, `v-on`을 사용하는 것은 몇가지 장점이 있다.

1. 단순히 HTML 템플릿만 쓱 보면 JS안에 핸들러 함수 구현을 찾기가 쉽다.

2. JS 안에 이벤트 리스너를 수동으로 붙여줄 필요가 없기때문에, ViewModel 코드가 순수한 로직이며 DOM에서 자유롭게(DOM-free) 된다. 이것은 테스트하기 쉽게 만든다.

3. ViewModel이 제거되었을 때, 모든 이벤트 리스너가 자동적으로 제거된다. 이것들을 직접 깨끗하게 치워줄 걱정을 하지 않아도 된다.

