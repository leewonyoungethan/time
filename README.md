# 10초 전의 나

혼자 하지만 팀플레이. 10초마다 시간이 되감기고, 방금 움직인 내가 분신으로 남아 똑같이 다시 움직입니다.
발판을 지켜 문을 열고, 경비의 시선을 끌고, 몸으로 레이저를 막으며 보석을 들고 출구로 가는 타임루프 퍼즐입니다.

- 30단계 · 발판, 열쇠, 레이저, 경비, 순찰
- 조작: 방향키 / WASD 이동 · Enter 되감기 · Z 분신 지우기 · R 루프 다시 · X 처음부터 (휴대폰은 조이스틱과 버튼)
- 광고 없음, 오프라인 플레이, 진행 기록은 기기 안에만 저장

## 폴더

| 폴더 | 내용 |
|---|---|
| `loop/` | 게임 본체. `index.html` 하나로 브라우저에서 바로 실행됩니다. 아이콘, PWA 파일, 개인정보처리방침(`privacy.html`) 포함 |
| `app/` | 안드로이드 앱 프로젝트 (Capacitor). `loop/`의 게임을 앱으로 감쌉니다 |
| `app/store/` | Play 스토어용 스크린샷, 그래픽 이미지, 등록 문구(`LISTING.md`) |

## 실행

브라우저에서 `loop/index.html`을 열면 됩니다. 저장·오프라인 기능까지 확인하려면 간단한 웹 서버로 여세요.

```bash
npx serve loop
```

## 안드로이드 앱 만들기

Node.js 24 이상, JDK 21, Android SDK가 필요합니다. 자세한 출시 절차는 [`app/RELEASE.md`](app/RELEASE.md)를 보세요.

```bash
cd app && npm install
```

```bash
npm run apk
```

게임(`loop/index.html`)을 고친 뒤에는 `npm run apk`(테스트용) 또는 `npm run bundle`(스토어용)을 다시 실행하면 앱에 반영됩니다.
