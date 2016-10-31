# Conditional Rendering

## v-if

In string templates, for example Handlebars, we would write a conditional block like this:

Handlebars 같은 문자열 템플릿에서, 조건 블럭을 다음과 같이 쓸 수 있다.

``` html
<!-- Handlebars template -->
{{#if ok}}
  <h1>Yes</h1>
{{/if}}
```

In Vue, we use the `v-if` directive to achieve the same:

Vue 에서, `v-if` 디렉티브를 사용하여 같은 동작을 표현할 수 있다.

``` html
<h1 v-if="ok">Yes</h1>
```

It is also possible to add an "else" block with `v-else`:

또한 `else` 블럭을 추가하는 것도 `v-else`로 가능하다.

``` html
<h1 v-if="ok">Yes</h1>
<h1 v-else>No</h1>
```

### Template v-if

Because `v-if` is a directive, it has to be attached to a single element. But what if we want to toggle more than one element? In this case we can use `v-if` on a `<template>` element, which serves as an invisible wrapper. The final rendered result will not include the `<template>` element.

왜냐하면 `v-if`는 디렉티브이기 때문인데, 이것은 하나의 엘리먼트에만 소속될 수 있다. 그러나 만약 하나 이상의 엘리먼트를 토글하기 원한다면 어떻게 할까? 그런 경우에는 `v-if`를 보이지 않는 랩퍼(wrapper)로 제공되는 `<template>` 엘리먼트에 사용할 수 있다. 마지막으로 렌더링된 결과에는 `<template>` 엘리먼트가 포함되지 않을 것이다.

``` html
<template v-if="ok">
  <h1>Title</h1>
  <p>Paragraph 1</p>
  <p>Paragraph 2</p>
</template>
```

### v-else

You can use the `v-else` directive to indicate an "else block" for `v-if`:

`v-if`에 대한 "else 블럭"을 가리키는 `v-else` 디렉티브를 사용 할 수 있다.

``` html
<div v-if="Math.random() > 0.5">
  Now you see me
</div>
<div v-else>
  Now you don't
</div>
```

The `v-else` element must immediately follow the `v-if` element - otherwise it will not be recognized.

`v-else` 엘리먼트는 반드시 `v-if` 엘리먼트 바로 뒤에 따라와야 한다 - 그렇지 않으면 인식되지 않는다.

## v-show

Another option for conditionally displaying an element is the `v-show` directive. The usage is largely the same:

조건적으로 엘리먼트를 보여주는 또하나의 옵션은 `v-show` 디렉티브이다. 사용법은 거의 같다.

``` html
<h1 v-show="ok">Hello!</h1>
```

The difference is that an element with `v-show` will always be rendered and remain in the DOM; `v-show` simply toggles the `display` CSS property of the element.

차이점은 `v-show`를 가지는 엘리먼트는 항상 렌더링되고 DOM에 남아있다는 것이다; `v-show`는 간단하게 엘리먼트의 CSS 프로퍼티인 `display`를 토글하는 것이다.

<p class="tip">Note that `v-show` doesn't support the `<template>` syntax, nor does it work with `v-else`.</p>

<p class="tip">`v-show`는 `<template>` 문법을 지원하지 않고, `v-else` 와도 동작하지 않는 다는 걸 주의하자.</p>

## v-if vs. v-show

`v-if` is "real" conditional rendering because it ensures that event listeners and child components inside the conditional block are properly destroyed and re-created during toggles.

`v-if`는 "정말로" 조건적인 렌더링을 하는데, 왜냐하면 조건 블럭 안의 이벤트 리스너와 자식 컴포넌트가 제대로 제거되고 토글하면 다시 생성되는 걸 보장하기 때문이다.

`v-if` is also **lazy**: if the condition is false on initial render, it will not do anything - the conditional block won't be rendered until the condition becomes true for the first time.

`v-if`는 또한 **lazy**이다: 만약 조건이 첫 렌더링 시에 false 라면, 아무런 동작도 하지 않는다 - 조건 블럭은 조건이 처음으로 true가 되기 전까지 그려지지 않는다.

In comparison, `v-show` is much simpler - the element is always rendered regardless of initial condition, with just simple CSS-based toggling.

반면에, `v-show`는 더 간단하다 - 엘리먼트는 처음 조건과 상관없이 항상 그려지며, 단지 간단한 CSS 기반으로 토글링된다.

Generally speaking, `v-if` has higher toggle costs while `v-show` has higher initial render costs. So prefer `v-show` if you need to toggle something very often, and prefer `v-if` if the condition is unlikely to change at runtime.

일반적으로 말해서, `v-if`는 토글하는 데 드는 비용이 높고, `v-show`는 처음 그려지는 비용이 높다. 그래서 만약 매우 자주 토글을 할 필요가 있다면, `v-show`가 낫고, 만약 런타임에 조건이 거의 바뀌지 않는다면 `v-if`가 낫다. 
