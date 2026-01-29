# Jesko Jets Website Clone

## Project Overview
https://jeskojets.com 사이트를 단일 HTML 파일로 완전히 복제한 프로젝트입니다.

## 핵심 기능

### 1. Immersive Scroll Zoom Effect (몰입형 스크롤 줌 효과)
- 스크롤 시 비행기 창문이 1x에서 20x까지 확대
- "하늘로 빨려 들어가는" 느낌 구현
- `400vh` 높이의 컨테이너와 `sticky` 포지셔닝 활용

```javascript
// 핵심 코드
const scale = 1 + scrollProgress * 19;
airplaneWindow.style.transform = `translate(-50%, -50%) scale(${scale})`;
```

### 2. Text Parallax Effect (텍스트 패럴랙스)
- "We are movement" → 스크롤 시 왼쪽으로 이동
- "We are distinction" → 스크롤 시 오른쪽으로 이동
- 동시에 페이드 아웃

```javascript
const textParallaxDistance = scrollProgress * 300;
heroTextLeft.style.transform = `translateY(-50%) translateX(-${textParallaxDistance}px)`;
heroTextRight.style.transform = `translateY(-50%) translateX(${textParallaxDistance}px)`;
```

### 3. Logo Upward Movement
- 창문 내 "Jesko Jets" 로고가 스크롤 시 위로 상승

```javascript
const logoMoveUp = scrollProgress * 150;
windowLogo.style.transform = `translate(-50%, calc(-50% - ${logoMoveUp}px))`;
```

### 4. Background Transition
- 브라운 배경 → 하늘 배경으로 자연스러운 전환
- opacity 기반 크로스페이드

## 섹션 구성

1. **Hero Section** - 비행기 창문 + 스크롤 줌 효과
2. **Sky Transition** - 하늘/구름 전환 영역
3. **Fly in Luxury** - 제트기 패럴랙스 애니메이션
4. **Fleet Section** - Gulfstream 650ER 스펙
5. **Benefits Section** - 아코디언 UI
6. **Global Section** - 5K+ flights 카드, 도시 목록 스크롤
7. **Footer** - 연락처 정보

## 사용된 기술

### CSS
- CSS Custom Properties (변수)
- Sticky positioning
- CSS Keyframe animations (구름 이동, 도시 스크롤)
- will-change 최적화
- Intersection Observer API

### JavaScript
- Scroll event handling
- DOM manipulation
- requestAnimationFrame 최적화 가능

## 실행 방법

```bash
cd /Users/chulheewon/development/proj/web_page/sky_plane
python3 -m http.server 8081
# 브라우저에서 http://localhost:8081/index.html 접속
```

## 파일 구조

```
sky_plane/
├── index.html      # 단일 HTML 파일 (CSS/JS 포함)
└── CLAUDE.md       # 프로젝트 문서
```

## 이미지 소스
- Unsplash 무료 이미지 사용
- 구름 배경: `https://images.unsplash.com/photo-1534088568595-a066f410bcda`
- 제트기: `https://images.unsplash.com/photo-1540962351504-03099e0a754b`

## 주요 CSS 클래스

| 클래스 | 설명 |
|--------|------|
| `.immersive-container` | 스크롤 줌 효과 컨테이너 (400vh) |
| `.immersive-sticky` | sticky 포지셔닝 래퍼 |
| `.airplane-window` | 비행기 창문 요소 |
| `.hero-text-left/right` | 패럴랙스 텍스트 |
| `.window-logo` | 창문 내 로고 |
| `.fade-up` | 스크롤 시 나타나는 애니메이션 |

## 참고 사항
- 원본 사이트: https://jeskojets.com
- 반응형 디자인 포함 (768px, 1024px 브레이크포인트)
- 프리로더 애니메이션 포함
- 모달 (Book Flight) 기능 포함
