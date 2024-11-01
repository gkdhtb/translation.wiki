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

