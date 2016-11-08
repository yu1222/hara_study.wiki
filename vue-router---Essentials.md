# Essentials

# [Getting Started](http://router.vuejs.org/en/essentials/getting-started.html)

> 이 가이드의 샘플 코드는 [ES2015](https://github.com/lukehoban/es6features)를 이용하고 있다.

Vue.js + vue-router 를 이용하여 SPA를 작성하는 것은 아주 간단하다. Vue.js 를 이용하여, 컴포넌트로 된 어플리케이션을 이미 구성해보았다. 거기에 vue-router를 추가할 때, 라우터 할 컴포넌트의 지도를 구성하고, 렌더링할 위치를 vue-router에게 알려주는 것이 우리가 해야할 모든 것이다. 여기 기본적인 예제가 있다.

> 모든 예제는 vue가 템플릿을 파싱할 수 있는 standalone 버전을 이용하였다. 자세한 것은 [여기](http://vuejs.org/guide/installation.html#Standalone-vs-Runtime-only-Build)를 보면 된다.

### HTML

``` html
<div id="app">
  <h1>Hello App!</h1>
  <p>
    <!-- 네비게이션을 위해 router-link 컴포넌트를 사용 / `to` prop 으로 링크를 전달 / <router-link> 는 기본적으로 `<a>` 태그로 렌더링됨 -->
    <router-link to="/foo">Go to Foo</router-link>
    <router-link to="/bar">Go to Bar</router-link>
  </p>
  <!-- 라우터로 매치된 컴포넌트는 여기에 렌더링 될 것 -->
  <router-view></router-view>
</div>
```

### JavaScript

``` js
// 0. 만약 모듈 시스템을 사용한다면, Vue.use(VueRouter)를 호출

// 1. 라우트 컴포넌트를 정의. 다른 파일을 임포트 할 수도 있다.
const Foo = { template: '<div>foo</div>' }
const Bar = { template: '<div>bar</div>' }

// 2. routes 를 정의. 각 라우트는 컴포넌트와 매핑 될 것. 
// "component" 는 컴포넌트 옵션 객체나 Vue.extend()를 통해 생성된 실제 컴포넌트 생성자임
// 중첩된 라우터는 나중에 이야기 할 것임.
const routes = [
  { path: '/foo', component: Foo },
  { path: '/bar', component: Bar }
]

// 3. `routes` 옵션을 전달하여 라우터 인스턴스를 생성함. 여기에 추가적인 옵션도 전달할 순 있음.
const router = new VueRouter({
  routes // short for routes: routes
})

// 4. 루트 인스턴스를 생성하고 마운트함. app 이 라우터를 알고 있게 만들도록 라우터 옵션으로 라우터를 인젝션해줌
const app = new Vue({
  router
}).$mount('#app')

// 자, 이제 그럼 app 이 시작됨!
```

[동작하는 예제](http://jsfiddle.net/yyx990803/xgrjzsup/)를 체크아웃 받아 볼 수도 있다.

`<router-link>`는 타겟이 라우터와 매치될 때, 자동적으로 `.router-link-active` 클래스를 가진다는 걸 주의하자. 이것에 대해 좀 더 알기 원하면 [API 레퍼런스](http://router.vuejs.org/en/api/router-link.html)를 보면 된다.

---

# [Dynamic Route Matching](http://router.vuejs.org/en/essentials/dynamic-matching.html)

굉장히 자주 같은 컴포넌트에 지정된 패턴으로 라우팅을 매핑시킬 필요가 있을 것이다. 예들 들면, 다른 유저 ID 지만 모든 유저들을 위해 렌더링되어야 하는 `User` 컴포넌트를 가질 지도 모른다. `vue-router` 에서는 매핑되는 경로의 동적인 세그먼트를 이용할 수 있다.

``` js
const User = {
  template: '<div>User</div>'
}

const router = new VueRouter({
  routes: [
    // 콜론으로 시작하는 동적인 세그먼트
    { path: '/user/:id', component: User }
  ]
})
```

현재 URL이 `/user/foo`와  `/user/bar` 와 같다면, 둘 다 같은 라우트와 매핑될 것이다.

동적인 세그먼트는 콜론(`:`)으로 제공된다. 라우트가 매치될 때, 동적인 세그먼트의 값은 모든 컴포넌트에서 `this.$route.params`로 노출될 것이다. 그러므로, 현재 유저 ID를 그릴 수 있다. `User`의 템플릿을 다음 코드처럼 업데이트함으로.. 

``` js
const User = {
  template: '<div>User {{ $route.params.id }}</div>'
}
```

동작하는 예제를 [여기](http://jsfiddle.net/yyx990803/4xfa2f19/)에서 체크아웃 할 수 있다.

같은 라우트에서 여러개의 동적인 세그먼트를 가질 수 있고, `$route.params`의 해당하는 필드에 매핑될 것이다. 다음 예제를 보자. 

| 패턴 | 매치된 경로 | $route.params |
|---------|------|--------|
| /user/:username | /user/evan | `{ username: 'evan' }` |
| /user/:username/post/:post_id | /user/evan/post/123 | `{ username: 'evan', post_id: 123 }` |

`$route.params` 뿐만 아니라, `$route` 객체 또한 `$route.query`(URL의 query가 있다면), `$route.hash` 등과 같은 유용한 정보를 가진다. 자세한 내용은 [API 레퍼런스](http://router.vuejs.org/en/api/route-object.html)를 보면 된다.

### Reacting to Params Changes

params와 함께 라우트를 사용할 때 주의해야할 한가지는, 유저가 `/user/foo`에서  `/user/bar`로 이동할 때 **동일한 컴포넌트 인스턴스가 재사용될 것이다**. 두 라우트는 같은 컴포넌트를 그리기 때문에, 이전 인스턴스를 제거하고 새로운 인스턴스를 생성하는 것보다 효율적이다. **그러나, 컴포넌트의 라이프사이클 훅이 호출되지 않을 것임을 의미한다**.

동일한 컴포넌트의 params 변화에 반응하기 위해서, 단순히 `$route` 객체를 와치할 수 있다.

``` js
const User = {
  template: '...',
  watch: {
    '$route' (to, from) {
      // react to route changes...
    }
  }
}
```

### Advanced Matching Patterns

`vue-router` 는 경로 매칭 엔진으로써 [path-to-regexp](https://github.com/pillarjs/path-to-regexp)을 사용한다. 그래서 선택적인 동적 세그먼트, 0이나 그 이상, 1 이나 그 이상의 자격 요건, 커스텀 정규식 패턴 등 많은 고급 매칭 패턴을 제공한다. 이런 고급 패턴을 위한 [문서](https://github.com/pillarjs/path-to-regexp#parameters)와 `vue-router`에서 고급 패턴을 사용한 [예제](https://github.com/vuejs/vue-router/blob/dev/examples/route-matching/app.js)를 체크아웃 할 수 있다.

### Matching Priority

가끔 같은 URL이 여러개의 라우트와 매칭될 지도 모른다. 이런 경우에 매칭 우선순위는 라우트 정의의 순서(더 먼저 정의된 라우트가 더 높은 우선순위를 가진다)에 의해 결정된다.

---

# [Nested Routes](http://router.vuejs.org/en/essentials/nested-routes.html)

실제 앱 UI는 일반적으로 깊은 레벨로 중첩된 컴포넌트로 구성되어진다. URL의 세그먼트가 중첩된 컴포넌트의 어떤 구조와 부합하는 것 또한 매우 일반적이다. 다음 예제를 보자.

```
/user/foo/profile                     /user/foo/posts
+------------------+                  +-----------------+
| User             |                  | User            |
| +--------------+ |                  | +-------------+ |
| | Profile      | |  +------------>  | | Posts       | |
| |              | |                  | |             | |
| +--------------+ |                  | +-------------+ |
+------------------+                  +-----------------+
```

`vue-router`에서, 중첩된 라우트 설정을 이용해서 이 관계를 나타내는 것은 매우 간단하다.

이전 챕터에서 생성했던 app 이다.

``` html
<div id="app">
  <router-view></router-view>
</div>
```

``` js
const User = {
  template: '<div>User {{ $route.params.id }}</div>'
}

const router = new VueRouter({
  routes: [
    { path: '/user/:id', component: User }
  ]
})
```

`<router-view>`는 탑 레벨 outlet(분출구?)이다. 이것은 탑 레벨 라우트와 매치된 컴포넌트를 그린다. 비슷하게, 렌더링된 컴포넌트는 또한 중첩된 `<router-view>` 를 포함할 수 있다. 예를 들어, `User` 컴포넌트의 템플릿 안에 `<router-view>` 하나를 추가해보자.

``` js
const User = {
  template: `
    <div class="user">
      <h2>User {{ $route.params.id }}</h2>
      <router-view></router-view>
    </div>
  `
}
```

이 중첩된 outlet 안에 컴포넌트를 그리기 위해서, `VueRouter` 생성자 설정의 `children` 옵션을 사용할 필요가 있다.

``` js
const router = new VueRouter({
  routes: [
    { path: '/user/:id', component: User,
      children: [
        {
          // UserProfile will be rendered inside User's <router-view>
          // when /user/:id/profile is matched
          path: 'profile',
          component: UserProfile
        },
        {
          // UserPosts will be rendered inside User's <router-view>
          // when /user/:id/posts is matched
          path: 'posts',
          component: UserPosts
        }
      ]
    }
  ]
})
```

**`/`로 시작하는 중첩된 경로는 루트 경로로 다뤄지는 걸 주의하자. 이것은 중첩된 URL을 가지지 않고도 중첩된 컴포넌트를 활용할 수도 있게 만든다.**

`children` 옵션이 단지 `routes`같은 또 다른 라우트 설정 객체의 배열임을 볼 수 있다. 그러므로, 필요한만큼 중첩된 뷰를 가질 수 있다.

위 예제의 설정으로, `/user/foo`로 접근 시 `User` outlet 안에는 아무것도 그려지지 않을 것이다. 왜냐하면 하위 경로가 매치되는 게 없기 때문이다. 아마 뭔가 거기에 그리지길 원할 것이다. 이 경우에는 빈 하위경로를 제공할 수 있다.

``` js
const router = new VueRouter({
  routes: [
    {
      path: '/user/:id', component: User,
      children: [
        // UserHome will be rendered inside User's <router-view>
        // when /user/:id is matched
        { path: '', component: UserHome },

        // ...other sub routes
      ]
    }
  ]
})
```

이 예제의 돌아가는 데모는 [여기](http://jsfiddle.net/yyx990803/L7hscd8h/)에서 볼 수 있다.

---

# [Programmatic Navigation](http://router.vuejs.org/en/essentials/navigation.html)

선언적인 탐색을 위한 앵커 태그를 생성하기 위해서 `<router-link>`를 사용하는 것 외에도, 라우터 인스턴스 메소드를 이용하여 프로그래밍적으로 할 수 있다.

#### `router.push(location)`

다른 URL로 이동하기 위해, `router.push`를 사용한다. 이 메소드는 히스토리 스텍에 새로운 엔트리를 푸시하는데, 그래서 유저가 브라우저의 뒤로가기 버튼을 클릭하면 이전 URL으로 돌아갈 것이다.

`router.push()`는 `<router-link>`를 클릭 했을 때 내부적으로 호출되는 메소드이다. 그래서 `<router-link :to="...">` 클릭하는 것은 `router.push(...)`를 호출하는 것과 동일하다.

| 선언적인 방법 | 프로그래밍적 방법 |
|-------------|--------------|
| `<router-link :to="...">` | `router.push(...)` |

인자는 문자열 경로나 location descriptor 객체가 될 수 있다. 다음 예제를 보자.

``` js
// literal string
router.push('home')

// object
router.push({ path: 'home' })

// named route
router.push({ name: 'user', params: { userId: 123 }})

// with query, resulting in /register?plan=private
router.push({ path: 'register', query: { plan: 'private' }})
```

#### `router.replace(location)`

`router.push`와 비슷한 동작을 하지만, 차이점은 새로운 히스토리 엔트리를 추가하지 않고 이동한다는 것이다. `replace`라는 이름에서 유추할 수 있듯 - 현재 엔트리를 대체한다.

| 선언적인 방법 | 프로그래밍적 방법 |
|-------------|--------------|
| `<router-link :to="..." replace>` | `router.replace(...)` |


#### `router.go(n)`

이 메소드는 파라미터로 하나의 정수값을 받는다. 파라미터는 히스토리 스텍에서 몇 단계나 앞으로 혹은 뒤로 갈지 나타낸다. `window.history.go(n)`과 비슷하다.

다음 예제를 보자.

``` js
// go forward by one record, the same as history.forward()
router.go(1)

// go back by one record, the same as history.back()
router.go(-1)

// go forward by 3 records
router.go(3)

// fails silently if there aren't that many records.
router.go(-100)
router.go(100)
```

#### History Manipulation (히스토리 조작)

`router.push`, `router.replace`, `router.go`가 [`window.history.pushState`, `window.history.replaceState`, `window.history.go`](https://developer.mozilla.org/en-US/docs/Web/API/History)와 대응하며, `window.history` API를 모방한다는 것을 눈치챘을 수도 있다. 

그러므로, [브라우저 History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API)가 이미 익숙하다면 vue-router로 히스토리를 다루는 것은 매우 쉬울 것이다.

vue-router 네비게이션 메소드(`push`, `replace`, `go`)는 모든 라우터 모드(`history`, `hash`, `abstract`)에서 지속적으로 동작한다는 것은 언급할 가치가 있다.

---

# [Named Routes](http://router.vuejs.org/en/essentials/named-routes.html)

라우트에 연결하거나 네비게이션 동작 시에 특히, 이름으로 라우트를 식별하는 것은 더 편리하다. 라우터 인스턴스를 생성할 때에 `routes` 옵션에서 이름을 줄 수 있다.

``` js
const router = new VueRouter({
  routes: [
    {
      path: '/user/:userId',
      name: 'user',
      component: User
    }
  ]
})
```

이름붙여진 라우트를 연결하기 위해, `router-link` 컴포넌트의 `to`prop에 객체를 전달할 수 있다.

``` html
<router-link :to="{ name: 'user', params: { userId: 123 }}">User</router-link>
```

이것은 `router.push()`로 프로그래밍적으로 사용되는 동일한 객체이다.

``` js
router.push({ name: 'user', params: { userId: 123 }})
```

두가지 경우 모두 라우터는 `/user/123` 경로로 이동할 것이다.

전체 예제는 [여기](https://github.com/vuejs/vue-router/blob/dev/examples/named-routes/app.js)에 있다.

---

# [Named Views](http://router.vuejs.org/en/essentials/named-views.html)

가끔 중첩된 뷰 대신에 여러개의 뷰를 동시에 보여줄 필요가 있을 수 있다. 예를 들면, `sidebar`뷰와 `main`뷰를 가지는 레이아웃을 생성하는 것처럼.. 이것이 이름붙여진 뷰를 만든 이유이다. 뷰에서 하나의 outlet을 가지는 것 대신에, 여러개이면서 각각 이름을 가지는 뷰를 가질 수도 있다. 이름이 없는 `router-view`은 `default`를 이름으로 가질 것이다.

``` html
<router-view class="view one"></router-view>
<router-view class="view two" name="a"></router-view>
<router-view class="view three" name="b"></router-view>
```

뷰는 컴포넌트를 이용하여 렌더링된다. 그러므로 여러개의 뷰는 동일한 경로에 대한 여러개의 컴포넌트를 필요로 한다. `components`(s를 포함) 옵션을 사용해야하는 걸 기억하자.

``` js
const router = new VueRouter({
  routes: [
    {
      path: '/',
      components: {
        default: Foo,
        a: Bar,
        b: Baz
      }
    }
  ]
})
```

돌아가는 예제는 [여기](https://jsfiddle.net/posva/6du90epg/)에서 볼 수 있다.

---

# [Redirect and Alias](http://router.vuejs.org/en/essentials/redirect-and-alias.html)

### Redirect

리다이렉트 또한 `routes` 설정에서 처리된다. `/a` 에서 `/b` 로 리다이렉트 하는 예제이다.

``` js
const router = new VueRouter({
  routes: [
    { path: '/a', redirect: '/b' }
  ]
})
```

리다이렉트는 이름 붙여진 라우트를 타겟으로도 할 수 있다.

``` js
const router = new VueRouter({
  routes: [
    { path: '/a', redirect: { name: 'foo' }}
  ]
})
```

또한 동적인 리다이렉트를 위한 함수를 사용할 수도 있다.

``` js
const router = new VueRouter({
  routes: [
    { path: '/a', redirect: to => {
      // the function receives the target route as the argument
      // return redirect path/location here.
    }}
  ]
})
```

또 다른 발전된 사용법에 대한 [예제](https://github.com/vuejs/vue-router/blob/dev/examples/redirect/app.js)를 체크아웃해볼 수 있다.

### Alias

리다이렉트는 유저가 `/a`에 접근 시 URL을 `/b`로 대체해서 `/b`로 매치되도록 만드는 것을 의미한다. 그러나 별명(alias)는 무엇일까?

**`/a`의 별명을 `/b`로 하는 것은 유저가 `/b`에 접근 시 URL은 `/b`로 남지만 유저가 `/a`에 접근한 것과 같이 매치될 것을 의미한다.**

위 이야기를 라우트 설정에서 표현하면 다음과 같다.

``` js
const router = new VueRouter({
  routes: [
    { path: '/a', component: A, alias: '/b' }
  ]
})
```


별명은 설정의 중첩된 구조로 제한되는 것 대신에, 임의의 URL에 UI 구조를 매핑할 수 있는 자유를 제공한다.

발전된 사용법을 위한 [예제](https://github.com/vuejs/vue-router/blob/dev/examples/route-alias/app.js)를 볼 수 있다.

---

# [HTML5 History Mode](http://router.vuejs.org/en/essentials/history-mode.html)

`vue-router`를 위한 기본 모드는 _해쉬 모드(hash mode)_ 이다. 이것은 전체 URL을 모방하기 위해 URL 해쉬를 사용하며, 그래서 URL이 바뀔 때 페이지가 리로드되지 않을 것이다.

해시를 제거하기 위해, 라우터의 **히스토리 모드(history mode)**를 사용할 수 있다. 이것은 페이지 리로드없이 URL을 이동하기 위해 `history.pushState` API를 활용한다.

``` js
const router = new VueRouter({
  mode: 'history',
  routes: [...]
})
```

히스토리 모드를 사용할 때, URL은 **일반적**으로 보일 것이다. 예를 들어, `http://oursite.com/user.id`처럼. 아름답지 않은가!

하지만, 문제가 있다 : 우리가 만든 앱이 적절한 서버 설정이 없는 싱글 페이지 클라이언트 사이드 앱이기 때문에, 유저가 곧바로 브라우저에서 `http://oursite.com/user/id`에 접근한다면 404 에러를 발생할 것이다. 이건 어글리하다.

하지만 걱정마라, 이 이슈를 해결하기 위해 서버에 간단한 catch-all 폴백 라우트를 하나만 추가하면 된다. 만약 URL이 어떤 정적인 자산에 매치되는 게 없다면, 앱에 있는 `index.html` 페이지가 제공될 것이다. 다시, 아름답지 않은가!

## Example Server Configurations

#### Apache

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

#### nginx

```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

#### Node.js (Express)

Node.js/Express를 위해, [connect-history-api-fallback 미들웨어](https://github.com/bripkens/connect-history-api-fallback) 사용을 고려해볼 수 있다.

## Caveat

주의해야 할 것이 있다 : 서버가 모든 찾지 못한 경로에 대해 404 에러를 리포트하지 않고, `index.html` 파일을 제공하게 될 것이다. 이 이슈를 해결하기 위해, Vue 앱에서 404 페이지를 보여주기 위해 catch-all 라우트를 도입해야만 한다.

``` js
const router = new VueRouter({
  mode: 'history',
  routes: [
    { path: '*', component: NotFoundComponent }
  ]
})
```

그렇지 않으면, 만약 Node.js 서버를 사용한다면, 들어온 URL과 매치되는 라우트가 없다면 404를 응답하도록 서버 사이드에서 라우터를 이용한 콜백을 사용할 수도 있다.

