# 《하류인생》 — AI로 하루 1스텝 게임 만들기

> 계속 앞으로 전진하는 1인칭 시점에서, 랜덤으로 다가오는 B급 캐릭터가 던지는 물체를 맨손 손바닥으로 쳐내는 패링 액션 게임입니다. HTML5 Canvas(1080×1920, 9:16 세로형)로 하루에 한 스텝씩 완성해 갑니다.

## ▶ 바로 플레이

- **Day 1 (최신)**: <https://thejmh.github.io/haryu-life/day1.html>
- **랜딩 페이지**: <https://thejmh.github.io/haryu-life/>
- **HTML 파일 다운로드** (Day 1): <https://raw.githubusercontent.com/thejmh/haryu-life/main/day1.html>
  (받은 `day1.html` 파일을 PC·모바일 브라우저로 열면 바로 실행됩니다.)

### 조작법 (Day 1)
- **PC**: `Space` 또는 방향키(`← ↑ ↓ →`) · **모바일**: 화면 터치·클릭
- 술 취한 아저씨가 술병을 던지면, 타이밍에 맞춰 맨손 손바닥으로 **패링**!
  - 너무 빠르면 헛손질(0.16초 쿨다운), 남은 시간 0.26초 이하일 때 치면 찰진 "짝!"(히트스톱·화면 흔들림·스파크·아저씨 말풍선).
  - 놓치면 "빡!" — 빨간 플래시·유리 파편과 함께 하트 1 감소(하트 3개).
- 가만히 두면 `READY`(포스터 타이틀 0.8초) → **AUTO DEMO** 자동 시연. 키·터치 입력 시 `MANUAL MODE`, 5초 무입력 시 데모 복귀. `day1.html?demo=1` 로 열면 처음부터 자동 데모.
- Web Audio 효과음 내장(짝!·병 깨짐·휙·퍽·팝·콤보 핑·게임오버), `M` 키 또는 스피커 버튼으로 음소거.

## 🎬 유튜브 쇼츠 시리즈

| 회차 | 내용 | 영상 |
| --- | --- | --- |
| Day 1 | 1인칭 골목 + 손바닥 2장 + 술 취한 아저씨(술병) 단타 패링 | <https://youtube.com/shorts/-heUAJTcvxk> |

## 📅 진행 현황

| Day | 내용 | 파일 |
| --- | --- | --- |
| Day 1 | 1인칭 전진 골목, 손바닥 2장, 술 취한 아저씨(술병) 단타 패링, 히트스톱·말풍선·실패 리액션, AUTO DEMO | [`day1.html`](day1.html) |

## 📁 구성

```
index.html      # day1.html로 리다이렉트
day1.html       # Day 1 게임 (단일 HTML, 포스터 이미지 base64 내장 — 외부 의존성 없음)
assets/cover.jpg # 세로형 커버 (OG 이미지용)
assets/poster.jpg # 포스터 이미지 (원본)
README.md
```

## 🛠️ 기술 메모

- 외부 라이브러리 없이 순수 HTML5 Canvas + JavaScript로 동작하는 **단일 HTML 파일**입니다.
- 1080×1920(9:16) 캔버스, 모바일·PC 브라우저 모두 지원.
