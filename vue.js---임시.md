# Introduction

## What is Vue.js?

Vue (/vjuː/. **view** 와 같은 발음)는 유저 인터페이스 구축을 위한 **프로그래시브 프레임워크**입니다. 다른 하나의 거대한 프레임워크와는 달리, Vue는 처음부터 점진적으로 채택할 수 있도록 디자인되었다. 코어 라이브러리는 View 레이어에만 초점을 맞추고 있고, 다른 라이브러리와 통합하여 사용하기도 쉽다. 반면에, Vue 는 [모던 툴](https://vuejs.org/guide/single-file-components.html)과 [지원 라이브러리](https://github.com/vuejs/awesome-vue#libraries--plugins)를 결합하여 사용하면 SPA 도 완벽하게 만들 수 있다. 

만약 당신이 경험이 풍부한 프론트엔드 개발자이고, Vue와 다른 라이브러리/프레임워크와 비교하려면 [다른 프레임워크와 비교](https://vuejs.org/guide/comparison.html)([비슷한 번역글](http://www.haruair.com/blog/3605)) 글을 읽어보면 좋다.

## Getting Started

Vue.js를 시험해보기 위한 가장 쉬운 방법은 [JSFiddle Hello World 예제](https://jsfiddle.net/chrisvfritz/4tpzm3e1/)이다. 다른 탭을 열어보고, 몇가지 기본적인 예제를 따라할 수 있다. 만약 패키지 매니저로 다운로드/인스톨하는 걸 원한다면, [설치 페이지](https://vuejs.org/guide/installation.html)를 방문하자.

## Declarative Rendering

Vue.js 의 핵심은 간단한 템플릿 문법을 이용하여 선언적으로 데이터를 렌더링 할 수 있는 시스템이다.

``` html
<div id="app">
  {{ message }}
</div>
```
``` js
var app = new Vue({
  el: '#app',
  data: {
    message: 'Hello Vue!'
  }
})
```

자, 첫 Vue 앱을 만들어보았다. 문자열 템플릿을 렌더링하는 것과 비슷해보이지만, Vue는 많은 작업을 했다. 데이터와 DOM을 연결시켜서, 모든 것이 **reactive** 하다. 어떻게 알 수 있을까? 그냥 브라우저 콘솔을 열고 `app.message` 값을 바꿔보면 된다. 그럼 렌더링된 예제가 그 값으로 업데이트되는 걸 볼 수 있다.

텍스트 삽입 방식 외에도 엘리먼트 attribute도 바인딩 할 수 있다.

``` html
<div id="app-2">
  <span v-bind:title="message">
    Hover your mouse over me for a few seconds to see my dynamically bound title!
  </span>
</div>
```
``` js
var app2 = new Vue({
  el: '#app-2',
  data: {
    message: 'You loaded this page on ' + new Date()
  }
})
```

여기 뭔가 새로운 게 있다. `v-bind` 어트리뷰트는 **directive** 라고 불린다. 디렉티브는 `v-` 프리픽스로, 짐작하는 것 처럼 렌더링된 DOM에 특별한 리액티브한 동작을 지원하는 Vue가 제공하는 특별한 어트리뷰트라는 걸 가리킨다. 기본적으로 "Vue 인스턴스의 `message` 프로퍼티와 함께 엘리먼트의 `title` 어트리뷰트는 최신을 유지한다" 는 의미이다.

콘솔에 다시 `app2.message = 'some new message'`를 입력하면, 바인딩된 HTML (이 경우는 `title` 어트리뷰트)가 업데이트되는 걸 볼 수 있다.

## Conditionals and Loops

엘리먼트의 존재를 토글하는 것도 꽤 간단하다.

``` html
<div id="app-3">
  <p v-if="seen">Now you see me</p>
</div>
```

``` js
var app3 = new Vue({
  el: '#app-3',
  data: {
    seen: true
  }
})
```

이어서 콘솔에 `app3.seen = false`를 입력한다면, 메시지가 사라지는 걸 볼 수 있다.

이 예제는 텍스트나 어트리뷰트와 데이터를 바인딩 할 수 있을 뿐아니라, DOM의 **구조**와도 데이터를 바인딩 할 수 있는 것을 보여준다. 게다가, Vue는 Vue에 의해 엘리먼트가 추가/업데이트/삭제될 때, 자동으로 적용할 수 있는 강력한 [트랜지션 효과](https://vuejs.org/guide/transitions.html)를 제공한다.

또 다른 디렉티브와 특별한 기능들이 있다. 예를 들면, `v-for` 디렉티브는 배열로 구성된 데이터를 이용하여 아이템 리스트를 보여주는 데 사용할 수 있다.

``` html
<div id="app-4">
  <ol>
    <li v-for="todo in todos">
      {{ todo.text }}
    </li>
  </ol>
</div>
```
``` js
var app4 = new Vue({
  el: '#app-4',
  data: {
    todos: [
      { text: 'Learn JavaScript' },
      { text: 'Learn Vue' },
      { text: 'Build something awesome' }
    ]
  }
})
```

콘솔에 `app4.todos.push({ text: 'New item' })`를 입력하면, 리스트에 추가된 새 아이템을 볼 수 있다.

## Handling User Input

앱과 사용자가 상호작용을 할 수 있도록, `v-on` 디렉티브를 사용하여 Vue 인스턴스의 메소드를 호출하는 이벤트 리스너를 등록할 수 있다.

``` html
<div id="app-5">
  <p>{{ message }}</p>
  <button v-on:click="reverseMessage">Reverse Message</button>
</div>
```
``` js
var app5 = new Vue({
  el: '#app-5',
  data: {
    message: 'Hello Vue.js!'
  },
  methods: {
    reverseMessage: function () {
      this.message = this.message.split('').reverse().join('')
    }
  }
})
```

DOM을 건드리지 않고, 앱의 상태를 간단하게 업데이트하는 이 메소드를 주목할만하다. - 모든 DOM 조작은 Vue에 의해 처리되고, 작성한 코드는 근본적인 로직에 초점을 맞출 수 있다.

Vue는 또한 입력 폼과 앱 상태 사이에 양방향 바인딩을 할 수 있도록 하는 `v-model` 디렉티브를 제공한다.

``` html
<div id="app-6">
  <p>{{ message }}</p>
  <input v-model="message">
</div>
```
``` js
var app6 = new Vue({
  el: '#app-6',
  data: {
    message: 'Hello Vue!'
  }
})
```

## Composing with Components

컴포넌트 시스템은 Vue의 중요한 개념 중 하나인데, 왜냐하면 큰 규모의 어플리케이션을 작고, 독립적이고, 재사용 가능한 컴포넌트 단위로 구축할 수 있도록 추상화하기 때문이다. 만약 이것에 대해 생각한다면, 대부분의 타입의 어플리케이션 인터페이스를 컴포넌트 트리로 추상화 할 수 있을 것이다.

![Component Tree](https://vuejs.org/images/components.png)

Vue에서, 컴포넌트는 기본적으로 미리 정의 된 옵션을 갖는 Vue의 인스턴스다. Vue의 컴포넌트를 등록하는 것은 간단하다.

``` js
// Define a new component called todo-item
Vue.component('todo-item', {
  template: '<li>This is a todo</li>'
})
```

다른 컴포넌트의 템플릿을 작성할 수 있다.

``` html
<ul>
  <!--
  Create an instance of the todo-item component
  for each todo in a todos array
  -->
  <todo-item v-for="todo in todos"></todo-item>
</ul>
```

그러나 모든 todo를 같은 텍스트로 렌더링하는 것은 엄청 흥미로운 건 아닐 것이다. 부모 스코프로부터 자식 컴포넌트에 데이터를 전달할 수 있다. [prop](/guide/components.html#Props) 을 허용할 수 있도록 컴포넌트 정의를 수정해보자.

``` js
Vue.component('todo-item', {
  // The todo-item component now accepts a
  // "prop", which is like a custom attribute.
  // This prop is called todo.
  props: ['todo'],
  template: '<li>{{ todo.text }}</li>'
})
```

`v-bind`를 사용하여 각 반복 컴포넌트에 todo를 전달할 수 있다.

``` html
<div id="app-7">
  <ol>
    <!--
    Now we provide each todo-item with the todo object
    it's representing, so that its content can be dynamic
    -->
    <todo-item v-for="todo in todos" v-bind:todo="todo"></todo-item>
  </ol>
</div>
```
``` js
var app7 = new Vue({
  el: '#app-7',
  data: {
    todos: [
      { text: 'Learn JavaScript' },
      { text: 'Learn Vue' },
      { text: 'Build something awesome' }
    ]
  }
})
```

이 예제는 단지 인위적인 예제이지만, 어플리케이션을 2개의 작은 유닛으로 분리하여 관리하고, 각 유닛은 props 인터페이스를 통해 부모로 부터 잘 분리했다. 부모 앱에 영향을 주지 않고, 더 복잡한 템플릿과 로직을 가진 `<todo-item>` 컴포넌트로 개선할 수 있다.

큰 어플리케이션에서, 전체 앱을 개발 관리할 수 있는 컴포넌트로 나눌 필요가 있다. 이후에 더 많은 컴포넌트에 대해 이야기 할 것이지만 [later in the guide](https://vuejs.org/guide/components.html), 여기에 앱의 템플릿이 컴포넌트와 어떻게 보이는 지에 대한 (가상의) 예제가 있다. 

``` html
<div id="app">
  <app-nav></app-nav>
  <app-view>
    <app-sidebar></app-sidebar>
    <app-content></app-content>
  </app-view>
</div>
```

### Relation to Custom Elements

Vue 컴포넌트가 [Web Components Spec](http://www.w3.org/wiki/WebComponents/) 의 일부분인 **커스텀 엘리먼트** 와 굉장히 비슷하다는 것을 볼 수 있다. 왜냐하면 Vue의 컴포넌트 문법이 이 스펙을 대략적인 모델로 하고 있기 때문이다. 예를 들면, Vue 컴포넌트는 [Slot API](https://github.com/w3c/webcomponents/blob/gh-pages/proposals/Slots-Proposal.md) 와 `is` 라는 특별한 어트리뷰트를 도입했다. 그러나, 몇가지 큰 차이점이 있다.

1. 웹 컴포넌트 스펙은 여전히 드래프트 상태이며, 모든 브라우저에서 네이티브로 구현되지 않았다. 반면에, Vue 컴포넌트는 어떤 폴리필도 필요하지 않으며, IE9 이상 모든 브라우저를 지원하여 잘 동작한다. 필요한 경우, Vue 컴포넌트는 네이티브 커스텀 엘리먼트 내부를 래핑 할 수도 있다.

2. Vue 컴포넌트는 기본 커스텀 엘리먼트에서 제공하지 않는 중요한 기능을 제공하는데, 특히 크로스-컴포넌트 데이터 흐름, 커스텀 이벤트 통신과 빌드 툴 통합을 할 수 있다.

## Ready for More?

간단하게 Vue.js 코어의 가장 기본적인 기능을 소개했다 - 가이드의 나머지 부분은 세부 사항과 다양한 고급 기능을 포함하니, 다 읽어보자.

---

##Todo 앱 예제

[예제](//jsfiddle.net/yyx990803/4dr2fLb7/embedded/)

## 각종 흥미로운 링크

* https://medium.com/the-vue-point/vue-2-0-is-here-ef1f26acf4b8#.qrd9sqmj5 
    - 2.0으로 업데이트 되면서 성능이 좋아졌다더라
* https://medium.com/@sachagreif/the-state-of-javascript-front-end-frameworks-1a2d8a61510#.mr2sxbc5d 
    - 3000명한테 조사했는데, 의외로 아는 사람도 많고 만족도도 높다더라
* http://anyonecanlearntocode.com/blog_posts/why-vue-not-react-is-the-new-jquery?utm_source=javascriptweekly&utm_medium=email 
    - vue.js 가 새로운 jQuery처럼 될지도? 쉬워서