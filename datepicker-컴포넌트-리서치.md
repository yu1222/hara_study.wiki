## datepicker 컴포넌트 리서치

- vue-datepicker

- flatpickr

- vuikit

- http://dbushell.github.io/Pikaday/
- 중점적으로 볼 부분
    - 레이어와 인라인 모드
    - 다국어 지원 여부
    - 용량
    - 문서화가 되어 있는지
    - 멀티선택이 되는 지
    - 날짜를 disabled 할 수 있는 지
    - 커스터마이징 가능(원하는 주만 보여준다거나.. 확장성)
    - 단점이 있다면 무엇이고, 보완이 가능한지?
    - 룩을 벗기기 어렵다면 그건 단점임 

|  | vue-datepicker | flatpickr | vuikit
--- | --- |--- |--- |
사이트 | https://github.com/hilongjw/vue-datepicker | https://github.com/chmln/flatpickr | https://github.com/vuikit/vuikit |
지원 환경 | IE9+ | IE9+, iOS Safari 6+, MS Edge, Chrome 8+, Firefox 6+ | IE9+ |
최근 업데이트 여부 | 13일 전 | 오늘 | 3일 전 |
용량 | 20.3 KB | 51.7 KB | 80.8 KB |
문서화 | - 옵션과 prop 정도 readme 에 문서화 - 데모 페이지 존재 | - 별도 페이지로 문서화 및 데모 제공 | - 별도 페이지로 문서화 및 데모 제공 |
멀티 선택 여부 | 가능 | 가능 | 가능 |
Vue 지원 여부 | 1 & 2.x 지원 | 지원 안함 | 2.x 지원 |
날짜 관련(moment 여부) | moment ^2.11.1 | 사용안함 | Moment (^2.14.1) |
다국어 지원 여부 | moment를 사용하지만 별도 문서는 없음 | l10n 별도 다국어 처리 지원 | moment 이용해서 가능 ([i18n](http://momentjs.com/docs/#/i18n/)) |
레이어/인라인 모드 지원 여부 | 레이어만 지원 | input 아래에 별도 엘리먼트로 띄움(top/left 알아서 지정) | `vk-datepicker`는 인라인 / `vk-datepicker-drop`은 별도 엘리먼트로 지정됨 |
날짜 disabled 여부 | 요일이나, 가능한 기간을 지정 가능 | 가능한 기간 선택하거나, 원하는 조건을 리턴하도록 함수로도 가능 | 안되는 날짜 지정하거나, min/max를 지정 가능 |
커스터마이징 가능한가 | 별도 커스터마이징을 위한 기능은 없음 | 어느정도 hook을 제공해서 그걸 이용해서 엘리먼트를 추가하는 등의 동작 구현 가능 | 별도 커스터마이징을 위한 기능은 없음 |
단점 / 보완가능 여부 | 개인이 만들어서, 기능 부족 | 돔 엘리먼트를 전달해야 하는 방식, input 아래에 위치가 알아서 맞춰짐 | vuikit 의 묶음에 속함 |
