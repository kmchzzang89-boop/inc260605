# 🤖 AI 챗봇 어시스턴트

Microsoft Copilot Studio로 제작된 AI 챗봇을 웹페이지에 임베드한 프로젝트입니다.  
Bot Framework WebChat을 활용해 말풍선, 버튼, 폰트 등 UI를 커스터마이징했습니다.

---

## ✨ 주요 특징

- **파스텔 컬러 테마** — `#6B8E23` (올리브 그린) + `#87CEFA` (하늘색) 기반의 부드러운 색감
- **아웃라인 버튼** — 전송 버튼 및 추천 액션 버튼이 배경 없이 테두리만 표시
- **부드러운 글씨체** — `Noto Sans KR 300` (가는 웨이트) 적용
- **반응형 레이아웃** — 데스크탑 기준 가로 50%, 높이 66% / 모바일 자동 대응
- **Direct Line 연동** — Copilot Studio 토큰 엔드포인트로 실시간 챗봇 연결

---

## 🖼️ 화면 구성

```
┌─────────────────────────────────────┐
│         • AI 어시스턴트              │  ← 헤더 (온라인 상태 표시)
├─────────────────────────────────────┤
│                                     │
│        [ 챗봇 대화 영역 ]            │  ← 가로 50vw / 높이 66.6vh
│     Bot Framework WebChat 렌더링     │
│                                     │
└─────────────────────────────────────┘
       ─── 궁금한 것을 자유롭게 물어보세요 ───
```

---

## 🚀 사용 방법

### 1. 파일 다운로드

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### 2. 토큰 엔드포인트 확인

`chatbot.html` 파일 내 `TOKEN_ENDPOINT` 값이 본인의 Copilot Studio 봇과 연결되어 있는지 확인합니다.

```js
const TOKEN_ENDPOINT =
  'https://<your-environment>.environment.api.powerplatform.com/powervirtualagents/botsbyschema/<bot-schema>/directline/token?api-version=2022-03-01-preview';
```

### 3. 웹 서버에서 열기

> ⚠️ CORS 정책으로 인해 **로컬 파일(file://)로 직접 열면 토큰 요청이 차단**될 수 있습니다.  
> 아래 방법 중 하나로 실행하세요.

**VS Code Live Server 사용 (권장)**
```
VS Code → 확장 프로그램 → Live Server 설치 → chatbot.html 우클릭 → Open with Live Server
```

**Python 간이 서버**
```bash
python -m http.server 8080
# 브라우저에서 http://localhost:8080/chatbot.html 접속
```

**Node.js serve**
```bash
npx serve .
```

---

## ⚙️ 커스터마이징

`chatbot.html` 내 `styleOptions` 객체를 수정하면 디자인을 변경할 수 있습니다.

| 옵션 | 설명 | 기본값 |
|------|------|--------|
| `fontFamily` | 전체 폰트 | `Noto Sans KR` |
| `bubbleBackground` | 봇 말풍선 배경색 | 파스텔 올리브 |
| `bubbleFromUserBackground` | 사용자 말풍선 배경색 | 파스텔 하늘색 |
| `suggestedActionBorderColor` | 추천 액션 버튼 테두리색 | 연두 |
| `backgroundColor` | 채팅창 배경색 | `#fafdf5` |

챗봇 창 크기는 CSS 변수로 조정합니다.

```css
.chat-window {
  width: 50vw;   /* 가로: 화면의 50% */
  height: 66.6vh; /* 높이: 화면의 66% */
}
```

---

## 🛠️ 기술 스택

| 항목 | 내용 |
|------|------|
| 챗봇 플랫폼 | Microsoft Copilot Studio |
| 렌더링 라이브러리 | [Bot Framework WebChat](https://github.com/microsoft/BotFramework-WebChat) |
| 폰트 | Google Fonts — Noto Sans KR, Gaegu |
| 언어 | HTML5 / CSS3 / Vanilla JS |

---

## 🔐 CORS 설정 안내

외부 도메인에서 토큰 엔드포인트를 호출하려면 Copilot Studio에서 허용 출처를 등록해야 합니다.

1. [Copilot Studio](https://copilotstudio.microsoft.com) 접속
2. 해당 봇 선택 → **설정** → **보안**
3. **허용된 출처(Allowed Origins)** 에 배포할 도메인 추가  
   예: `https://your-domain.com`

---

## 📄 라이선스

MIT License
