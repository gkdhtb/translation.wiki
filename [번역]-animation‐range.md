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
animation-range: 10% exit 90%; /* <length-percentage> 10% exit 90% */
animation-range: entry 10% 90%; /* entry 10% <length-percentage> 90% */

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

- `cover`

   피사체 요소가 스크롤 포트의 뷰 진행 가시성 범위에 처음 들어가는 시작 지점(0% 진행률) 부터 완전히 벗어나는 지점(100% 진행률)까지, 명명된 뷰 진행 타임라인(자세한 내용은 [CSS scroll-driven animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations) 참조)의 전체 범위를 나타냅니다.

- `contain`

   피사체 요소가 스크롤 포트의 뷰 진행 가시성 범위에 의해 완전히 포함되거나, 완전히 포함하는 명명된 뷰 진행 타임라인의 범위를 나타냅니다.

   - 피사체 요소가 스크롤 포트보다 작은 경우, 이 범위는 피사체 요소가 스크롤 포트에 의해 처음 완전히 포함되는 지점(0% 진행률)부터 스크롤 포트에 의해 더이상 완전히 포함하지 않는 지점(100% 진행률)까지 입니다.
   - 피사체 요소가 스크롤 포트보다 큰 경우, 이 범위는 피사체 요소가 스크롤 포트를 처음 완전히 덮는 지점(0% 진행률)부터 스트롤 포트를 더이상 완전히 덮지 않는 지점(100% 진행률)까지 입니다.

- `entry`

   피사체 요소가 스크롤 포트에 처음 들어가는 지점(0% 진행률)부터, 스크롤 포트에 완전히 들어간 지점(100%)까지 명명된 뷰 진행 타임라인의 범위를 나타냅니다.

- `exit`

   피사체 요소가 스크롤 포트에 처음 나가는 지점(0% 진행률)부터, 스크롤 포트에서 완전히 나간 지점(100%)까지 명명된 뷰 진행 타임라인의 범위를 나타냅니다.

- `entry-crossing`

   피사체 요소가 스크롤 포트의 시작 가장자리를 처음 교차하기 시작하는 지점(0% 진행률)부터, 스크롤 포트의 시작 가장자리를 완전히 교차하는 지점(100%)까지 명명된 뷰 진행 타임라인의 범위를 나타냅니다.

- `exit-crossing`

   피사체 요소가 스크롤 포트의 끝 가장자리를 처음 교차하기 시작하는 지점(0% 진행률)부터, 스크롤 포트의 끝 가장자리를 완전히 교차하는 지점(100%)까지 명명된 뷰 진행 타임라인의 범위를 나타냅니다.

`<length-percentage>`를 포함하지 않는 `<timeline-range-name>`값의 경우, 백분율의 기본값은 `animation-range-start`값이면 0%, `animation-range-end`값이면 100% 입니다.

> NOTE: 위 설명에서 이런 값들의 의미를 시각화하는 것은 매우 어렵습니다. 다행히, [View Timeline Ranges Visualizer](https://scroll-driven-animations.style/tools/view-timeline/ranges/)는 쉬운 시각적 형식으로 그 의미를 정확하게 보여줍니다.


`<timeline-range-name><length-percentage>`
지정된 이름을 가진 타임라인 범위를 통해 지정된 백분율 또는 거리와 동일한 조합 값으로, 해당 타임라인 범위의 시작부터 측정됩니다.

> NOTE: 뷰 진행 가시성 범위로 알려진 스크롤 포트(자세한 내용은 [Scroll container](https://developer.mozilla.org/en-US/docs/Glossary/Scroll_container) 참조)는 명명된 뷰 진행 타임라인 애니메이션의 피사체 요소가 보이는 것으로 간주되는 영역입니다. 기본적으로, 이것은 스크롤 포트의 전체 범위지만, 이것은 `[view-timeline-inset](https://developer.mozilla.org/en-US/docs/Web/CSS/view-timeline-inset)`속성을 사용하여 조정될 수 있습니다.

## 공식 정의
<table>
  <tr>
    <td>초기 값</td>
    <td>
축약의 각 속성:
<ul>
<li>animation-range-start: normal</li>
<li>animation-range-end: normal</li>
</ul>
</td>
  </tr>
  <tr>
    <td>적용 대상</td>
    <td>모든 요소</td>
  </tr>
  <tr>
    <td>상속</td>
    <td>X</td>
  </tr>
<tr>
<td>백분율</td>
<td>지정된 경우 지정된 이름을 가진 타임라인 범위, 그렇지 않으면 전체 타임라인</td>
</tr>
  <tr>
    <td>계산 값</td>
<td>축약의 각 속성:
<ul>
<li>animation-range-start: 각 항목이 'normal', 길이 백분율, 또는 타임라인 범위 이름과 길이 백분율일 수 있는 목록</li>
<li>animation-range-end: 각 항목이 'normal', 길이 백분율, 또는 타임라인 범위 이름과 길이 백분율일 수 있는 목록</li>
</ul>
</td>
  </tr>
    <tr>
    <td>애니메이션 유형</td>
<td>축약의 각 속성:
<ul>
<li>animation-range-start: 애니메이션 불가</li>
<li>animation-range-end: 애니메이션 불가</li>
</ul>
</td>
  </tr>
</table>
