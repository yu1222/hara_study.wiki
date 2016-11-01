# Form Input Bindings

## Basic Usage

폼 입력과 textarea 엘리먼트에 양방향 데이터 바인딩을 생성하기 위해 `v-model` 디렉티브를 사용할 수 있다. 이것은 자동적으로 입력 타입에 기반하여 엘리먼트를 업데이트하는 올바른 방법을 선택한다. 약간 마법같지만, `v-model`은 기본적으로 유저의 입력 이벤트에 대한 데이터 업데이트와 더불어 몇가지 엣지 케이스를 위한 특별한 관리를 위한 문법 설탕이다.

<p class="tip">`v-model`은 input 이나 textarea에 제공되는 기본 값을 신경쓰지 않는다. 항상 진짜 공급자(source of truth)인 Vue 인스턴스 데이터만 처리할 것이다.</p>

### Text

``` html
<input v-model="message" placeholder="edit me">
<p>Message is: {{ message }}</p>
```

### Multiline text

``` html
<span>Multiline message is:</span>
<p style="white-space: pre">{{ message }}</p>
<br>
<textarea v-model="message" placeholder="add multiple lines"></textarea>
```

<p class="tip">textareas에 (<code>&lt;textarea&gt;{{text}}&lt;/textarea&gt;</code>)를 삽입하면 동작하지 않는다. 대신에 <code>v-model</code>을 쓰도록 하자.</p>

### Checkbox

하나의 체크박스는 boolean 값:

``` html
<input type="checkbox" id="checkbox" v-model="checked">
<label for="checkbox">{{ checked }}</label>
```

여러 개의 체크박스는 같은 배열을 바인딩:

``` html
<input type="checkbox" id="jack" value="Jack" v-model="checkedNames">
<label for="jack">Jack</label>
<input type="checkbox" id="john" value="John" v-model="checkedNames">
<label for="john">John</label>
<input type="checkbox" id="mike" value="Mike" v-model="checkedNames">
<label for="mike">Mike</label>
<br>
<span>Checked names: {{ checkedNames }}</span>
```

``` js
new Vue({
  el: '...',
  data: {
    checkedNames: []
  }
})
```

### Radio


``` html
<input type="radio" id="one" value="One" v-model="picked">
<label for="one">One</label>
<br>
<input type="radio" id="two" value="Two" v-model="picked">
<label for="two">Two</label>
<br>
<span>Picked: {{ picked }}</span>
```

### Select

단일 선택:

``` html
<select v-model="selected">
  <option>A</option>
  <option>B</option>
  <option>C</option>
</select>
<span>Selected: {{ selected }}</span>
```

여러 개 선택 (배열을 바인딩):

``` html
<select v-model="selected" multiple>
  <option>A</option>
  <option>B</option>
  <option>C</option>
</select>
<br>
<span>Selected: {{ selected }}</span>
```

`v-for`로 그려진 동적인 옵션:

``` html
<select v-model="selected">
  <option v-for="option in options" v-bind:value="option.value">
    {{ option.text }}
  </option>
</select>
<span>Selected: {{ selected }}</span>
```
``` js
new Vue({
  el: '...',
  data: {
    selected: 'A',
    options: [
      { text: 'One', value: 'A' },
      { text: 'Two', value: 'B' },
      { text: 'Three', value: 'C' }
    ]
  }
})
```

## Value Bindings

라디오, 체크박스, 셀렉트 옵션에 대한 `v-model` 바인딩 값은 일반적으로 정적인 문자열(혹은 체크박스를 위한 boolean)이다.

``` html
<!-- `picked` is a string "a" when checked -->
<input type="radio" v-model="picked" value="a">

<!-- `toggle` is either true or false -->
<input type="checkbox" v-model="toggle">

<!-- `selected` is a string "abc" when selected -->
<select v-model="selected">
  <option value="abc">ABC</option>
</select>
```

그러나 가끔 Vue 인스턴스의 동적인 프로퍼티의 값을 바인딩하기 원할 수도 있다. `v-bind`가 그렇게 할 수 있도록 해준다. 게다가, `v-bind`를 사용하면 문자열이 아닌 입력값도 바인딩 할 수 있다.

### Checkbox

``` html
<input
  type="checkbox"
  v-model="toggle"
  v-bind:true-value="a"
  v-bind:false-value="b">
```

``` js
// when checked:
vm.toggle === vm.a
// when unchecked:
vm.toggle === vm.b
```

### Radio

``` html
<input type="radio" v-model="pick" v-bind:value="a">
```

``` js
// when checked:
vm.pick === vm.a
```

### Select Options

``` html
<select v-model="selected">
  <!-- inline object literal -->
  <option v-bind:value="{ number: 123 }">123</option>
</select>
```

``` js
// when selected:
typeof vm.selected // -> 'object'
vm.selected.number // -> 123
```

## Modifiers

### `.lazy`

기본적으로, `v-model`은 각 `input` 이벤트 후에 데이터를 동기화 한다. `lazy` 수정자를 추가하면 `change` 이벤트 후에 동기화할 수 있다.
(`change fires less often than input – it only fires when the changes are committed by the user.` - [mdn](https://developer.mozilla.org/en-US/docs/Web/Events/input))

``` html
<!-- synced after "change" instead of "input" -->
<input v-model.lazy="msg" >
```

### `.number`

만약 유저 입력값을 자동적으로 숫자로 타입 캐스팅하길 원한다면, 관리하는 입력의 `v-model`에 `number` 수정자를 사용할 수 있다.

``` html
<input v-model.number="age" type="number">
```

이것은 자주 유용한데, 왜냐하면 `type="number"`가 있어도 HTML input 엘리먼트의 값은 항상 문자열로 반환되기 때문이다.

### `.trim`

만약 유저 입력값이 자동적으로 트림(trim)되기 원한다면, 관리하는 입력의 `v-model`에 `trim` 수정자를 추가하면 된다.

```html
<input v-model.trim="msg">
```

