# Page Transition

**▶ Live:** https://lab-page-transition.creative-moon.com
**Write-up:** https://www.creative-moon.com/stories/page-transition

들어오는 페이지가 이전 페이지 위로 **슬라이드되며 작게 → 크게 스케일**되는 페이지
트랜지션. 페이지 첫 로딩(로더)과 페이지 이동에 같은 모션 하나를 재사용한다.

의존성 없음 — 순수 HTML/CSS + Web Animations API. `index.html` 하나로 끝.

> **데모 바로 보기:** `index.html`을 브라우저로 열기만 하면 된다.
> 우측 패널에서 duration·easing·scale·방향을 바꾸고 **Preview**로 미리 볼 수 있다.

---

## 빠른 사용 — 내 프로젝트에 붙이기 (3단계)

### 1. HTML — 페이지를 겹쳐 쌓는다

각 화면을 `.page`로 만들고, 전부 화면 전체에 겹쳐 둔다. 처음엔 다 숨긴 상태.

```html
<section class="page">Home</section>
<section class="page">About</section>
<section class="page">Work</section>
<section class="page">Contact</section>
```

### 2. CSS — 레이어 한 줄

```css
.page {
  position: fixed;
  inset: 0;
  display: none;            /* JS가 켜고 끈다 */
  transform-origin: 50% 50%;
  will-change: transform;
}
```

### 3. JS — 이 함수만 복사하면 끝

```js
const pages = [...document.querySelectorAll('.page')];
let current = 0, animating = false;

// ↓ 트랜지션 옵션 (= 우측 컨트롤 패널과 동일)
const opt = {
  duration: 700,                                // ms
  easing:   'cubic-bezier(.25,.1,.25,1)',       // 가속 곡선
  scale:    0.7,                                 // 시작 크기 (0.4 ~ 1)
  direction:'up',                                // up | down | left | right
};

// 들어오는 페이지의 "시작 위치" 계산
const from = () => {
  const s = opt.scale;
  return {
    up:    `translateY(100%) scale(${s})`,   // 아래에서 올라옴
    down:  `translateY(-100%) scale(${s})`,  // 위에서 내려옴
    left:  `translateX(100%) scale(${s})`,   // 오른쪽에서 들어옴
    right: `translateX(-100%) scale(${s})`,  // 왼쪽에서 들어옴
  }[opt.direction];
};

function goTo(i) {
  if (animating || i === current) return;
  animating = true;

  const incoming = pages[i];
  const outgoing = pages[current];

  incoming.style.display = 'flex';
  incoming.style.zIndex  = '30';          // 나가는 페이지 위로
  incoming.style.transform = from();
  incoming.getBoundingClientRect();       // ★ 첫 프레임을 화면 밖에 고정 (아래 설명)

  incoming.animate(
    [{ transform: from() }, { transform: 'translate(0,0) scale(1)' }],
    { duration: opt.duration, easing: opt.easing, fill: 'forwards' }
  );

  setTimeout(() => {                       // 끝나면 정리
    incoming.style.transform = '';
    incoming.style.zIndex = '';
    outgoing.style.display = 'none';
    current = i;
    animating = false;
  }, opt.duration);
}

pages[0].style.display = 'flex';          // 첫 페이지 보여주기
```

### 4. 버튼에 연결

```js
document.querySelectorAll('[data-goto]')
  .forEach(b => b.onclick = () => goTo(Number(b.dataset.goto)));
```

```html
<button data-goto="0">Home</button>
<button data-goto="1">About</button>
<button data-goto="2">Work</button>
<button data-goto="3">Contact</button>
```

끝. `goTo(2)`처럼 호출하면 그 페이지가 슬라이드되며 들어온다.

---

## 옵션 (값만 바꾸면 된다)

`opt` 객체의 값을 바꾸면 즉시 반영된다. 데모의 우측 패널이 하는 일이 바로 이것.

| 옵션 | 의미 | 추천 값 |
|---|---|---|
| `duration` | 길이(ms). 짧을수록 빠릿, 길수록 무게감 | `400`~`900` |
| `easing` | 가속 곡선 | 아래 프리셋 참고 |
| `scale` | 시작 크기. 작을수록 "멀리서 다가오는" 느낌 | `0.7` (없애려면 `1`) |
| `direction` | 들어오는 방향 | `up` / `down` / `left` / `right` |

**easing 프리셋** (그대로 복사해서 `opt.easing`에 넣기)

| 이름 | 값 | 느낌 |
|---|---|---|
| Smooth (기본) | `cubic-bezier(.25,.1,.25,1)` | 부드럽고 무난 |
| Ease out | `cubic-bezier(.22,.61,.36,1)` | 끝에서 차분히 |
| Expo out | `cubic-bezier(.16,1,.3,1)` | 빠르게 튀어나와 천천히 안착 |
| Back out | `cubic-bezier(.34,1.56,.64,1)` | 끝에서 살짝 튕김 |
| Linear | `linear` | 기계적, 일정 속도 |

---

## 동작 원리 (왜 이렇게 짰나)

- **겹쳐 쌓기** — 모든 페이지가 `position:fixed; inset:0`로 같은 자리에 겹친다.
  보일 페이지만 `display:flex`, 나머지는 `display:none`.
- **z-index** — 들어오는 페이지를 `z-index:30`으로 띄워 나가는 페이지 *위에서* 덮는다.
- **`getBoundingClientRect()` 한 줄이 핵심** — transform을 시작 위치로 세팅한 직후
  강제로 레이아웃을 한 번 계산시켜, 애니메이션 첫 프레임이 확실히 화면 밖에서
  시작하도록 보장한다. (이게 없으면 빠른 환경에서 첫 프레임이 깜빡일 수 있다.)
- **정리** — 애니메이션이 끝나면 inline 스타일을 비우고 이전 페이지를 `display:none`.
- **로더도 같은 모션** — 첫 로딩 시 로고가 그려진 뒤, 첫 페이지가 똑같은 `goTo`
  방식으로 슬라이드되며 로더를 덮는다.

---

## 접근성

`prefers-reduced-motion`을 켠 사용자는 애니메이션을 건너뛰고 즉시 전환된다.
복붙 버전에 넣으려면 `goTo` 맨 위에 한 줄:

```js
const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches;
// goTo 안에서 animate 대신:
if (reduced) { incoming.style.transform=''; incoming.style.zIndex='';
               outgoing.style.display='none'; current=i; animating=false; return; }
```

---

## 응용 아이디어

- 페이지마다 다른 옵션 — `pages[i]`에 옵션을 매핑해 화면별로 다른 모션
- 방향 자동 — 다음 페이지면 `up`, 이전 페이지면 `down`으로 토글
- 스크롤/스와이프로 `goTo(current±1)` 트리거
- 이 데모처럼 배경을 그레이스케일로 단계 변화 + UI 색 자동 반전
