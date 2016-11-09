# Advanced

# Navigation Guards

이름으로 추측하듯이, 네비게이션 가드는 `vue-router`에 의해 제공되며, 주로 리다이렉트시키거나 취소시켜서 네이게이션을 보호하는 데 사용된다. 라우트 네이게이션 과정 중에 훅을 걸 수 있는 몇가지 방법이 있는데, 글로벌(globally), 라우트마다(per-route), 컴포넌트에서(in-component)이다.

### Global Guards

`router.beforeEach`를 이용하여 Global before guards를 등록할 수 있다.

``` js
const router = new VueRouter({ ... })

router.beforeEach((to, from, next) => {
  // ...
})
```

Global before guards은 네비게이션이 트리거될 때마다 생성된 순서대로 호출된다. 가드는 비동기적으로 리졸브될 것이며, 네비게이션은 모든 훅이 리졸브되기 전까지 **팬딩(pending)**으로 처리된다.

모든 가드 함수는 3개의 인자를 받는다.

- **`to: Route`**: 이동할 타겟 [경로(Route) 객체](http://router.vuejs.org/en/api/route-object.html)

- **`from: Route`** : 이동해서 나가게 될 현재 경로

- **`next: Function`**: 이 함수는 반드시 훅을 **리졸브**하기 위해서 호출되어야 한다. 이 동작은 인자로 제공된 `next` 에 의존한다.

  - **`next()`**: 파이프라인으로 다음 훅으로 이동한다. 만약 남은 훅이 없다면, 네비게이션은 **확인(confirmed)**된다.

  - **`next(false)`**: 현재 네비게이션을 중단한다. 만약 브라우저 URL이 변경되었다면(유저가 수동으로 변경 혹은 뒤로가기 버튼을 통해), `from` 경로로 리셋될 것이다.

  - **`next('/')` 이나 `next({ path: '/' })`**: 다른 위치로 리다이렉트한다. 현재 네비게이션은 중단될것이며 새로운 네비게이션이 시작될 것이다.

**항상 `next` 함수를 호출해야 한다. 그렇지 않으면 훅은 영영 해결(resolve)되지 않을 것이다.**

또한 global after hook도 등록할 수 있다. 그러나 가드와는 다르게, 이런 훅은 `next` 함수를 가지지 않으며, 네비게이션에도 영향을 줄 수 없다.

``` js
router.afterEach((to, from) => {
  // ...
})
```

### Per-Route Guard

라우터의 설정 객체에 직접적으로 `beforeEnter` 가드를 정의할 수 있다.

``` js
const router = new VueRouter({
  routes: [
    {
      path: '/foo',
      component: Foo,
      beforeEnter: (to, from, next) => {
        // ...
      }
    }
  ]
})
```

이런 가드는 global before guards과 같은 특징을 갖는다.

### In-Component Guards

마지막으로, 라우트 컴포넌트 안에 `beforeRouteEnter`와 `beforeRouteLeave`를 이용하여 라우트 네비게이션 가드를 직접적으로 정의할 수 있다.

``` js
const Foo = {
  template: `...`,
  beforeRouteEnter (to, from, next) {
    // called before the route that renders this component is confirmed.
    // does NOT have access to `this` component instance,
    // because it has not been created yet when this guard is called!
  },
  beforeRouteLeave (to, from, next) {
    // called when the route that renders this component is about to
    // be navigated away from.
    // has access to `this` component instance.
  }
}
```

`beforeRouteEnter` 가드는 `this`에 접근이 **안된다**. 왜냐하면 가드는 네비게이션이 확인되기 전이며, 따라서 새로운 진입하는 컴포넌트는 아직 생성되기 전이기 때문이다.

그러나, `next`에 콜백을 전달함으로써 인스턴스에 접근할 수 있다. 콜백은 네비게이션이 확인될 때에 호출될 것이며, 컴포넌트 인스턴스는 인자로 받은 콜백으로 전달될 것이다.

``` js
beforeRouteEnter (to, from, next) {
  next(vm => {
    // access to component instance via `vm`
  })
}
```

`beforeRouteLeave` 안에서의 `this`에 직접적으로 접근할 수 있다. leave 가드는 일반적으로 유저가 저장하지 않은 편집을 두고 실수로 경로를 이동하는 걸 막는 데 사용된다. 네비게이션은 `next(false)`를 호출하여 취소할 수 있다.

# Route Meta Fields

라우트를 정의할 때, `meta` 필드를 포함할 수 있다.

``` js
const router = new VueRouter({
  routes: [
    {
      path: '/foo',
      component: Foo,
      children: [
        {
          path: 'bar',
          component: Bar,
          // a meta field
          meta: { requiresAuth: true }
        }
      ]
    }
  ]
})
```

`meta` 필드에 접근해서 뭘 해야할까?

먼저, `routes` 설정의 각 라우트 객체는 **라우트 레코드(route recode)**라고 불린다. 라우트 레코드는 중첩될지도 모른다. 그러므로 라우트가 매치될 때, 더 많은 라우트 레코드와 매치될 가능성도 있다.

예를 들어, 위의 라우트 설정에서, URL `/foo/bar`는 부모 라우트 레코드와 자식 라우트 레코드와 둘 다 매치될 것이다.

경로로 매치된 모든 라우트 레코드는 `$route.matched` 배열로써 `$route`객체에 노출된다(또한 네비게이션 가드의 라우트 객체에도). 그러므로, 라우트 레코드의 메타 필드를 확인하기 위해서는 `$route.matched`를 순회할 필요가 있다.

예제의 유즈케이스는 global navigation guard의 메타 필드를 확인하고 있다.

``` js
router.beforeEach((to, from, next) => {
  if (to.matched.some(record => record.meta.requiresAuth)) {
    // this route requires auth, check if logged in
    // if not, redirect to login page.
    if (!auth.loggedIn()) {
      next({
        path: '/login',
        query: { redirect: to.fullPath }
      })
    } else {
      next()
    }
  } else {
    next() // make sure to always call next()!
  }
})
```

# Transitions

`<router-view>`가 본질적으로 동적인 컴포넌트이기 때문에, `<transition>` 컴포넌트를 사용하여 같은 방법으로 트랜지션 효과를 적용할 수 있다.

``` html
<transition>
  <router-view></router-view>
</transition>
```

[`<transition>`에 관한 모든 것](http://vuejs.org/guide/transitions.html) 에서와 동일하게 동작한다.

### Per-Route Transition

위 사용법은 모든 라우트에 대해서 같은 트랜지션을 적용한다. 만약 각 라우트의 컴포넌트가 다른 트랜지션을 갖길 원한다면, `<transition>` 대신에 각 라우트 컴포넌트 안에 다른 이름으로 사용할 수 있다.

``` js
const Foo = {
  template: `
    <transition name="slide">
      <div class="foo">...</div>
    </transition>
  `
}

const Bar = {
  template: `
    <transition name="fade">
      <div class="bar">...</div>
    </transition>
  `
}
```

### Route-Based Dynamic Transition

타겟 라우트와 현재 라우트 사이에 관계를 기반으로 동적으로 사용할 트랜지션을 결정할 수도 있다.

``` html
<!-- use a dynamic transition name -->
<transition :name="transitionName">
  <router-view></router-view>
</transition>
```

``` js
// then, in the parent component,
// watch the $route to determine the transition to use
watch: {
  '$route' (to, from) {
    const toDepth = to.path.split('/').length
    const fromDepth = from.path.split('/').length
    this.transitionName = toDepth < fromDepth ? 'slide-right' : 'slide-left'
  }
}
```

전체 예제는 [여기](https://github.com/vuejs/vue-router/blob/dev/examples/transitions/app.js)에서 볼 수 있다.

# Data Fetching

가끔 라우트가 활성화될 때 서버로부터 데이터를 패치할 필요가 있다. 예를 들어, 유저 프로필을 그리기 전에, 서버로부터 유저의 데이터를 패치할 필요가 있을 것이다. 이런 데이터를 얻는 2가지 방법이 있다.

- **네비게이션 후에 패치** : 네비게이션 먼저 수행한 후, 새로 들어오는 컴포넌트의 라이프사이클 훅에서 데이터를 패치한다. 데이터가 패치되는 동안에 로딩 상태를 보여준다.

- **네비게이션 전에 패치** : 라우트 진입 가드에서 네비게이션 전에 데이터를 패치하며, 데이터가 패치된 다음 네비게이션을 수행한다.

기술적으로, 두가지 모드 가능한 선택이다 - 결국 타겟으로 하는 유저 경험(UX)에 의해 결정될 것이다.

## Fetching After Navigation

이 처리방법을 사용할 때, 이동하고 진입하는 컴포넌트를 즉시 그릴 것이며, 컴포넌트의 `created` 훅에서 데이터를 패치한다. 네트워크를 통해서 데이터가 오는 동안 로딩 상태를 보여줄 틈이 주어질 것이며, 또한 각 뷰를 위한 각기 다른 로딩 처리를 할수도 있다.

`$route.params.id`를 기반으로 하는 포스트를 위한 데이터를 패치할 필요가 있는 `Post` 컴포넌트가 있다고 가정해보자.

``` html
<template>
  <div class="post">
    <div class="loading" v-if="loading">
      Loading...
    </div>

    <div v-if="error" class="error">
      {{ error }}
    </div>

    <div v-if="post" class="content">
      <h2>{{ post.title }}</h2>
      <p>{{ post.body }}</p>
    </div>
  </div>
</template>
```

``` js
export default {
  data () {
    return {
      loading: false,
      post: null,
      error: null
    }
  },
  created () {
    // fetch the data when the view is created and the data is
    // already being observed
    this.fetchData()
  },
  watch: {
    // call again the method if the route changes
    '$route': 'fetchData'
  },
  methods: {
    fetchData () {
      this.error = this.post = null
      this.loading = true
      // replace getPost with your data fetching util / API wrapper
      getPost(this.$route.params.id, (err, post) => {
        this.loading = false
        if (err) {
          this.error = err.toString()
        } else {
          this.post = post
        }
      })
    }
  }
}
```

## Fetching Before Navigation

이 처리방법을 사용할 때, 새로운 경로로 실제로 이동하기 전에 데이터를 패치한다. 진입하는 컴포넌트의 `beforeRouteEnter` 가드 안에서 데이터 패치를 수행할 수 있고, 패치가 완료되었을 때만 `next`를 호출한다.

``` js
export default {
  data () {
    return {
      post: null,
      error: null
    }
  },
  beforeRouteEnter (to, from, next) {
    getPost(to.params.id, (err, post) => {
      if (err) {
        // display some global error message
        next(false)
      } else {
        next(vm => {
          vm.post = post
        })
      }
    })
  },
  // when route changes and this component is already rendered,
  // the logic will be slightly different.
  watch: {
    $route () {
      this.post = null
      getPost(this.$route.params.id, (err, post) => {
        if (err) {
          this.error = err.toString()
        } else {
          this.post = post
        }
      })
    }
  }
}
```

유저는 진입하는 뷰를 위한 리소스를 패치하는 동안에 현재 뷰에 머무를 것이다. 그러므로 데이터가 패치되는 동안에 프로그래스바나 어떤 종류의 인디케이터를 보여주는 걸 추천한다. 만약 데이터 패치가 실패했다면, 또한 어떤 종류의 전역 경고 메시지를 보여줄 필요가 있다.

# Scroll Behavior

클라이언트 사이드 라우팅을 사용할 때, 새로운 경로로 이동 시 맨 위로 스크롤하길 원할지도 모른다. 혹은 실제로 페이지가 리로드되는 것처럼 히스토리 엔트리의 스크롤 위치를 유지해주길 원할지도 모른다. `vue-router`는 이런 것들을 할 수 있도록 지원하며, 경로 이동 시 스크롤 동작을 완전히 커스터마이징 할 수도 있도록 해준다.

**주의 : 이 기능은 오직 HTML5 history 모드에서만 동작한다.**

라우터 인스턴스를 생성할 때, `scrollBehavior` 함수를 제공할 수 있다.

``` js
const router = new VueRouter({
  routes: [...],
  scrollBehavior (to, from, savedPosition) {
    // return desired position
  }
})
```

`scrollBehavior` 함수는 라우트 객체의 `to`와 `from`를 받는다. 세번째 인자인 `savedPosition`은 `popstate` 이동 시(브라우저의 앞/뒤로 가기 버튼으로 트리거 됨)에만 유효하다.

이 함수는 스크롤 위치 객체를 반환한다. 그 객체는 다음과 같은 형태이다.

- `{ x: number, y: number }`
- `{ selector: string }`

만약 falsy 값이나 빈 객체가 반환되면, 스크롤은 일어나지 않는다.
다음 예제를 보자.

``` js
scrollBehavior (to, from, savedPosition) {
  return { x: 0, y: 0 }
}
```

이 예제는 간단하게 모든 경로 이동을 위해 페이지 스크롤을 맨 위로 만들 것이다.

`savedPositon`을 반환하는 것은 앞/뒤로 가기 버튼으로 이동 시에 네이티브 같은 동작이 발생할 것이다.

``` js
scrollBehavior (to, from, savedPosition) {
  if (savedPosition) {
    return savedPosition
  } else {
    return { x: 0, y: 0 }
  }
}
```

만약 `scroll to anchor` 동작을 흉내내길 원한다면 다음과 같이 할 수 있다.

``` js
scrollBehavior (to, from, savedPosition) {
  if (to.hash) {
    return {
      selector: to.hash
    }
  }
}
```

또한 [라우트 메타 필드](http://router.vuejs.org/en/advanced/meta.html)를 사용하여 세심한 스크롤 동작 제이를 구현할 수 있다. 전체 예제는 [여기](https://github.com/vuejs/vue-router/blob/dev/examples/scroll-behavior/app.js)에서 볼 수 있다.

# Lazy Loading Routes

번들러를 이용해서 앱을 빌드할 때, 자바스크립트 빌드는 꽤 커질수 있고 그런식으로 페이지 로드 시간에 영향을 줄 수 있다. 만약 각 라우트 컴포넌트에 따라 청크를 쪼개고, 그 경로에 접근할 때에만 로드할 수 있다면, 좀 더 효율적일 것이다.

Vue의 [비동기적인 컴포넌트 기능](http://vuejs.org/guide/components.html#Async-Components)과 Webpack의 [코드 스플릿 기능](https://webpack.github.io/docs/code-splitting.html)을 조합하여, 라우트 컴포넌트를 레이지 로드 하는 것은 쉽다.

비동기적인 컴포넌트로써 라우트 컴포넌트를 정의하기만 하면 된다.

``` js
const Foo = resolve => {
  // require.ensure is Webpack's special syntax for a code-split point.
  require.ensure(['./Foo.vue'], () => {
    resolve(require('./Foo.vue'))
  })
}
```

AMD 스타일의 require를 사용한 선택가능한 코드 스플릿 문법도 있다. 그래서 단순화 시킬 수 있다.

``` js
const Foo = resolve => require(['./Foo.vue'], resolve)
```

라우트 설정에서 아무것도 변경할 필요 없이, 단지 평소처럼 `Foo`를 사용하면 된다.

``` js
const router = new VueRouter({
  routes: [
    { path: '/foo', component: Foo }
  ]
})
```

### Grouping Components in the Same Chunk

가끔 같은 경로 하위에 중첩된 모든 컴포넌트를 같은 비동기 청크에 그룹화하길 원할지도 모른다. 구현하기 위해서 `require.ensure`의 3번째 인자로 청크 이름을 제공함으로써 [이름붙여진 청크](https://webpack.github.io/docs/code-splitting.html#named-chunks)를 이용할 필요가 있다.

``` js
const Foo = r => require.ensure([], () => r(require('./Foo.vue')), 'group-foo')
const Bar = r => require.ensure([], () => r(require('./Bar.vue')), 'group-foo')
const Baz = r => require.ensure([], () => r(require('./Baz.vue')), 'group-foo')
```

Webpack은 같은 비동기 청크 안에 같은 청크 이름을 가진 모든 비동기 모듈을 그룹화할 것이다 - 이것은 또한 `require.ensure`을 위해서 명시적으로 의존성을 나열할 필요가 없다는 것을 의미한다(따라서 빈 배열을 전달함).

