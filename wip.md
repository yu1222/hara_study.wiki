## RegExp lookbehind assertions

- [“RegExp Lookbehind Assertions”](https://github.com/tc39/proposal-regexp-lookbehind) 제안
- Gorkem Yakin, Nozomu Katō, Daniel Ehrenberg 들이 제안한 것
- 탐색 검증(lookaround assertion) 은 현재 위치의 주변이 어떤 모습이어야 하는지 지정하는 정규식 내부 구조
- zero-width assertion 인데, 검증부는 캡쳐되지 않기 때문에 폭이 없다는 뜻
- 현재 자바스크립트가 제공하는 탐색검증은 Lookahead assertions
- 이 챕터에서는 현재 위치보다 선행되는 것과 매치되는 지 검증하는 lookbehind assertion 제안을 설명함

### Lookahead assertions

- 정규표현식 내 Lookahead assertion 의 의미는 검증식이 앞에 나온 패턴을 꾸밉니다. 다시 말해 말로 풀이하면 "바로 뒤에 ...가 있어야 함(또는 없어야 함)"이라는 의미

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
- 즉, 검증식이 뒤에 나온 패턴을 꾸며 "바로 앞에 ...가 있어야 함(또는 없어야 함)"이라는 의미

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


---

## s (dotAll) flag for regular expression

- Mathias Bynens 가 제안한 것

### 살펴보기

- 현재, 정규 표현식에서의 온점(.)은 라인을 끝내는 문자는 매치되지 않음
```
> /^.$/.test('\n')
false
```
- 이 스펙은 정규 표현식 /s 플래그를 변경하는 것임. 아래처럼
```
> /^.$/s.test('\n')
true
```

### Limitations of the dot (.) in regular expressions

- 한계 2가지
  - 첫째, 이모지 같은 non-BMP 문자가 제대로 매치되지 않음
  ```
  > /^.$/.test('😀')
  false
  ```
  이건 u (unicode) 플래그로 고쳐질 수 있음
  ```
  > /^.$/u.test('😀')
  true
  ```
  - 두번째, 온점은 라인을 끝내는 문자와 매치되지 않음
  ```
  > /^.$/.test('\n')
  false
  ```
  - 현재로썬 [^] (문자가 아닌 걸 제외한 모든 문자)나 [\s\S] 같은 걸로 우회하는 게 유일하게 고칠 수 있는 방법이다.
  ```
  > /^[^]$/.test('\n')
  true
  > /^[\s\S]$/.test('\n')
  true
  ```

### Line terminators recognized by ECMAScript

- ECMAScript 의 줄 끝내는 문자에 관련된 부분은..
  - /s 플래그가 없는 모든 정규 표현식에서의 온점
  - /m 플래그를 사용한 경우, ^

-  ECMAScript 에서의 line terminators 들
  - U+000A LINE FEED (LF) (\n)
  - U+000D CARRIAGE RETURN (CR) (\r)
  - U+2028 LINE SEPARATOR
  - U+2029 PARAGRAPH SEPARATOR

- 라인 끝내는 문자로 여겨 지지 않는 몇몇 뉴라인스러운 문자도 있음.
  - U+000B VERTICAL TAB (\v)
  - U+000C FORM FEED (\f)
  - U+0085 NEXT LINE

- 플래그 없이 아래 3문자열은 .에 매치될 것
```
> /^...$/.test('\v\f\u{0085}')
true
```

### The proposal

- 이 제안은 정규 표현식 플래그 /s (singleline)를 도입하여 .이 라인 끝내는 문자랑 매치되게 함
```
> /^.$/s.test('\n')
true
```
- /s 의 긴 이름은 dotAll
```
> /./s.dotAll
true
> /./s.flags
's'
> new RegExp('.', 's').dotAll
true
> /./.dotAll
false
```

- dotAll vs. multiline
  - dotAll 은 . 에만 영향을 줌
  - multiline 은 ^ 과 $ 에만 영향을 줌


### FAQ

- 왜 플래그 이름이 /s 요?
  - 플래그가 하는 일에 대한 설명은 dotAll 임. 그래서 /a, /d 가 더 나은 이름이였을 것.. 하지만 다른 언어들에서 /s를 이미 쓰고 있음 (Perl, 파이썬, 자바, C# ...)
