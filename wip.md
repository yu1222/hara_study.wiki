## RegExp lookbehind assertions

- [“RegExp Lookbehind Assertions”](https://github.com/tc39/proposal-regexp-lookbehind) 제안
- Gorkem Yakin, Nozomu Katō, Daniel Ehrenberg 들이 제안한 것
- 탐색 검증(lookaround assertion) 은 현재 위치의 주변이 어떤 모습이어야 하는지 지정하는 정규식 내부 구조인데, 다른 효과는 없었음. 그래서 이걸 zero-width assertion 이라고 부르기도 함
- 현재 자바스크립트가 제공하는 탐색검증은 사전 검증인데, 현재 위치 이후에 오는 것이 일치하는 지 검증하는 것
- 이 챕터에서는 현재 위치보다 선행되는 것과 매치되는 지 검증하는 사후 검증(lookbehind assertion) 제안을 설명함

### Lookahead assertions

- 정규표현식 내 Lookahead assertion 의 의미는 다음에 오는 것이 일치해야만 하며, 다른 일은 발생하지 않는다. 그것은, 아무것도 캡쳐되지 않으며 검증은 일치된 전체 문자열에 기여하지 않는 것임

- 예제를 봅시다.
```
const RE_AS_BS = /aa(?=bb)/;
```
- 'aabb' 문자열이 매치되지만, 일치된 전체 문자열에 bb는 포함되지 않음
```
const match1 = RE_AS_BS.exec('aabb');
console.log(match1[0]); // 'aa'
```
- 게다가, 아래 예제처럼 b가 2개가 아니면 매치되지 않음
```
const match2 = RE_AS_BS.exec('aab');
console.log(match2); // null
```
- 부정 lookahead assertion 은 다음에 오는 부분이 반드시 매치되지 않아야 하는 걸 의미한다. 아래 예제처럼
```
> const RE_AS_NO_BS = /aa(?!bb)/;
> RE_AS_NO_BS.test('aabb')
false
> RE_AS_NO_BS.test('aab')
true
> RE_AS_NO_BS.test('aac')
true
```

### Lookbehind assertions

- lookahead assertions 랑 비슷하게 동작하지만, 반대 방향으로 동작함

#### Positive lookbehind assertions

- 현재 위치의 문자열이 반드시 검증과 매치되야 함
```
const RE_DOLLAR_PREFIX = /(?<=\$)foo/g;
'$foo %foo foo'.replace(RE_DOLLAR_PREFIX, 'bar');
    // '$bar %foo foo'
```
- 앞에 달러표기가 있는 'foo'만 대치되는 걸 볼 수 있고, 달러표기는 매치의 부분으로 포함되지 않은 것도 볼 수 있음
- 기존에 같은 결과를 얻으려면 요렇게 했어야 했음
```
const RE_DOLLAR_PREFIX = /(\$)foo/g;
'$foo %foo foo'.replace(RE_DOLLAR_PREFIX, '$1bar');
    // '$bar %foo foo'
```
- 아래 예제처럼 접두사가 이전 매치된 일부분이라면, 동작하지 않음
```
> 'a1ba2ba3b'.match(/(?<=b)a.b/g)
[ 'a2b', 'a3b' ]

```

#### Negative lookbehind assertions

- 부정인 경우엔 현재 위치가 검증에 선행되지 않은 경우에만 매치됨
```
const RE_NO_DOLLAR_PREFIX = /(?<!\$)foo/g;
'$foo %foo foo'.replace(RE_NO_DOLLAR_PREFIX, 'bar');
    // '$foo %bar bar'
```

### 결론

```
replace()
match() (especially if the regular expression has the flag /g)
split() (note the space at the beginning of ' b,c'):

> 'a, b,c'.split(/,(?= )/)
[ 'a', ' b,c' ]
```

### 추가 읽을거리

- [V8 JavaScript Engine: RegExp lookbehind assertions](https://v8project.blogspot.de/2016/02/regexp-lookbehind-assertions.html)
- [Section “Manually Implementing Lookbehind” in “Speaking JavaScript”](http://speakingjs.com/es5/ch19.html#regexp-look-behind)




