# [번역] animation-range
원문: https://developer.mozilla.org/en-US/docs/Web/CSS/animation-range

CSS 축약 속성 `animation-range`는 타임라인을 따라 애니메이션 연결 범위의 시작과 끝을 설정하는 데 사용됩니다. 즉, 타임라인을 따라 애니메이션이 시작되고 종료되는 위치입니다.

## 구성 속성
이 속성은 다음 CSS 속성의 줄임말 입니다:
- [`animation-range-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-range-start)
- [`animation-range-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-range-end)

## 문법
```css
/* 단일 키워드 또는 길이 퍼센트 값 */
animation-range: normal; /* normal normal */
animation-range: 20%; /* 20% normal */
animation-range: 100px; /* 100px normal */

/* 이름이 지정된 단일 타임라인 범위 값 */
animation-range: cover; /* cover 0% cover 100% */
animation-range: contain; /* contain 0% contain 100% */
animation-range: cover 20%; /* cover 20% cover 100% */
animation-range: contain 100px; /* contain 100px cover 100% */

/* 범위 시작과 끝 두 값 */
animation-range: normal 25%;
animation-range: 25% normal;
animation-range: 25% 50%;
animation-range: entry exit; /* entry 0% exit 100% */
animation-range: cover cover 200px; /* cover 0% cover 200px */
animation-range: entry 10% exit; /* entry 10% exit 100% */
animation-range: 10% exit 90%;
animation-range: entry 10% 90%;

```

`animation-range` 축약 속성은 컨테이너 요소에 `<animation-range-start>`및`<animation-range-end>` 값들의 조합으로 적용될 수 있습니다. 두 값이 지정된 경우, `<animation-range-start>` 다음 `<animation-range-end>` 순서로 해석됩니다.

위 문법 구문 주석에서 볼 수 있듯이, 단일 값만 제공될 경우 몇가지 해석이 가능합니다:

- 값이 `<길이 백분율>` 또는 `normal`일 경우, `<animation-range-start>`은 그 값을 가지고 `<animation-range-end>`는 `normal`값을 가집니다.
- 값이 뒤에 `<길이 백분율>`이 없는 명명된 타임라인 범위일 경우, 범위는 명명된 타임라인 범위의 0%와 100% 사이가 됩니다.
- 값이 뒤에 `<길이 백분율>`을 가진 명명된 타임라인 범위일 경우, 범위는 명명된 타임라인 범위와 백뷴율에서 시작하고, 명명된 타임라인 범위 및 100%에서 종료합니다.

### 속성 값
`animation-range-start` 및/또는 `animation-range-end`를 나타내는 하나 또는 두 개의 값. 이 값은 다음 중 하나일 수 있습니다:

`normal`

`animation-range-start`의 경우 타임라인의 시작과 `animation-range-end`의 경우 타임라인의 끝을 나타냅니다. 이것은 기본 값입니다.

`<length-percentage>`

타임라인의 시작 부분에서 측정된 길이 또는 백분율 값입니다.

`<timeline-range-name>`

전체 타임라인 내 특정 명명된 타임라인 범위. 가능한 값은 다음과 같습니다:

- `cover`

   피사체 요소가 스크롤 포트의 뷰 진행 가시성 범위에 처음 들어가는 시작 지점(0% 진행률) 부터 완전히 벗어나는 지점(100% 진행률)까지, 명명된 뷰 진행 타임라인(자세한 내용은 [CSS scroll-driven animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations) 참조)의 전체 범위를 나타냅니다.

- `cover`