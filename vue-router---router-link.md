# `<router-link>`

* `<router-link>` 는 라우터가 내장된 앱의 네비게이션을 위한 컴포넌트이다.
* `<router-link>` 가 하드코딩된 `<a href="...">`보다 더 선호되는 이유는?

	- HTML5 history 모드와 해쉬 모드에서 같은 방법으로 동작한다. 만약 모드를 바꾸기로 결정했다거나, IE9에서 폴백으로 해시모드가 되어도, 아무것도 바꿀 필요가 없다는 것이다.
	- HTML5 history 모드에서, `router-link`는 클릭 이벤트를 가로챌 것이며, 브라우저는 페이지를 리로드 시도를 하지 않는다.
	- HTML5 history 모드의 `base` 옵션을 사용했을 때, URL에 `to` prop을 넣지 않아도 된다.


### Props

- **to**

  - type: `string | Location`

  - 필수값

  - 링크의 타겟 라우트(경로)를 제공한다. 클릭되었을 때, `to` prop의 값은 내부적으로 `router.push()`로 전달될 것이다. 그래서 값은 문자열이나 로케이션 디스크립터 객체일 수 있다.

  ``` html
  <!-- literal string -->
  <router-link to="home">Home</router-link>
  <!-- renders to -->
  <a href="home">Home</a>

  <!-- javascript expression using v-bind -->
  <router-link v-bind:to="'home'">Home</router-link>

  <!-- Omitting v-bind is fine, just as binding any other prop -->
  <router-link :to="'home'">Home</router-link>

  <!-- same as above -->
  <router-link :to="{ path: 'home' }">Home</router-link>

  <!-- named route -->
  <router-link :to="{ name: 'user', params: { userId: 123 }}">User</router-link>

  <!-- with query, resulting in /register?plan=private -->
  <router-link :to="{ path: 'register', query: { plan: 'private' }}">Register</router-link>
  ```

- **replace**

  - type: `boolean`

  - default: `false`

  - `replace` prop을 설정하는 것은 클릭되었을 때, `router.push()` 대신에 `router.replace()`를 호출하겠다는 것이다. 그래서 네비게이션은 히스토리 레코드에 남지 않는다.

  ``` html
  <router-link :to="{ path: '/abc'}" replace></router-link>
  ```

- **append**

  - type: `boolean`

  - default: `false`

  - `append` prop을 설정하는 것은 항상 현재 경로에 상대 경로로 이어붙이겠다는 것이다. 예를 들어, `/a`에서 상대적인 링크 `b`로 이동하도록 했을 때, `append`가 없다면 `/b`로 이동할테지만, `append`가 있다면 `/a/b`로 이동하게 된다.

  ``` html
  <router-link :to="{ path: 'relative/path'}" append></router-link>
  ```

- **tag**

  - type: `string`

  - default: `"a"`

  - 가끔 `<router-link>`가 `<li>`와 같은 다른 태그로 그려지길 원할 수 있다. 그러면 그려지길 원하는 태그를 특정하도록 `tag` prop을 사용하면 된다. 이것은 여전히 이동을 위해 클릭 이벤트를 들을 것이다.

  ``` html
  <router-link to="/foo" tag="li">foo</router-link>
  <!-- renders as -->
  <li>foo</li>
  ```

- **active-class**

  - type: `string`

  - default: `"router-link-active"`

  - 액티브 CSS 클래스를 설정하는 것은 링크가 활성화되었을 때에 적용된다. 디폴트 값 또한 라우터 생성자 옵션의 `linkActiveClass`를 통해서 전역으로 설정할 수 있다.

- **exact**

  - type: `boolean`

  - default: `false`

  - 기본 액티브 클래스 매칭 동작은 **포괄적인 매치(inclusive match)**이다. 예를 들어, `<router-link to="/a">`는 현재 경로가 `/a`로 시작하면 다 액티브 클래스를 가질 것이다. 만약 `<router-link to="/">`가 있다면 이건 모든 경로에서 활성화될 것이다. 이런 걸 막기위해 **완전 매치 모드(exact match mode)**가 있고, `exact` prop을 사용하면 된다.

  ``` html
  <!-- this link will only be active at / -->
  <router-link to="/" exact>
  ```


### Applying Active Class to Outer Element

가끔 액티브 클래스를 `<a>` 태그 대신에 바깥의 엘리먼트에 적용하고 싶을 수 있다. 이런 경우에, 내부에 `<a>`태그를 포함한 바깥의 엘리먼트를 `<router-link>`를 사용하여 그리면 된다.

``` html
<router-link tag="li" to="/foo">
  <a>/foo</a>
</router-link>
```

이 경우 `<a>`에 실제 링크가 적용되지만, 액티브 클래스는 바깥의 `<li>`에 적용될 것이다.