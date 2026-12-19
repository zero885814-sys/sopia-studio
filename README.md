# 소피아 스튜디오 · SOPIA STUDIO

소피아 님의 1인 AI 오피스 웹앱입니다. Firebase Realtime Database와 실시간으로 연결되어
사내 채팅방 메시지, AI 비서 상태, 오늘 맡긴 일, 내 차례, 협업 메모 수가 자동으로 동기화됩니다.
파일 하나(`index.html`)로 동작하므로 GitHub Pages에 그대로 올리면 됩니다.

---

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (HTML + CSS + JS 한 파일, Firebase compat SDK v10.12.5 CDN 사용) |
| `firebase-config.json` | Firebase 콘솔에서 발급받은 웹 앱 설정 (index.html 안의 `FIREBASE_CONFIG`와 같은 값) |
| `README.md` | 이 문서 |

---

## 1. Firebase 프로젝트 상태 (2026-12-17 생성)

- 계정: `zero885814@gmail.com` (콘솔 표시 이름 `my 8day`)
- 프로젝트 이름 / 프로젝트 ID: **sopia-studio** / **sopia-studio**
- 프로젝트 번호: `207951906251`
- 요금제: **Spark (무료 $0/월)** — 유료 Blaze로 업그레이드하지 않음
- Google 애널리틱스: 사용 안 함
- 웹 앱: 닉네임 **sopia-studio-web**, 앱 ID `1:207951906251:web:344b589d1689b764e8224e`
- Realtime Database
  - 위치: **싱가포르 (asia-southeast1)**
  - URL: `https://sopia-studio-default-rtdb.asia-southeast1.firebasedatabase.app`
  - 모드: **잠금 모드** (2026-12-17 테스트 모드에서 전환 · 아래 보안 규칙 참고)

### 웹 앱 설정 (firebase-config.json)

```json
{
  "apiKey": "AIzaSyCMFyudrur4_JVbQZEI-UEH9Sb7saQKCsY",
  "authDomain": "sopia-studio.firebaseapp.com",
  "databaseURL": "https://sopia-studio-default-rtdb.asia-southeast1.firebasedatabase.app",
  "projectId": "sopia-studio",
  "storageBucket": "sopia-studio.firebasestorage.app",
  "messagingSenderId": "207951906251",
  "appId": "1:207951906251:web:344b589d1689b764e8224e"
}
```

> Firebase 웹 설정 값(apiKey, databaseURL 등)은 브라우저에 내려가는 **공개용 식별자**입니다. 비밀번호가 아니므로 공개 저장소에 있어도 되지만, 그만큼 보안은 보안 규칙으로 걸어야 합니다.

### Realtime Database 보안 규칙 (실제 적용 상태 · 2026-12-17 게시)

콘솔 > Realtime Database > 규칙 탭에 실제로 들어가 있는 내용 (`<열쇠>` 자리에는 추측 불가능한 24자 이상 영숫자 키):

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "workspaces": {
      "<열쇠>": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

- 2026-12-17에 테스트 모드에서 **잠금 모드**로 전환했습니다. 모든 데이터는 `/workspaces/<열쇠>/` 아래에 있고, 열쇠가 없는 루트 주소는 읽기도 쓰기도 401 `Permission denied`로 거부됩니다.
- 이 저장소(공개)의 `index.html`·`README.md`에는 열쇠를 적지 않습니다. 페이지를 처음 열면 "🔒 소피아 스튜디오 입장 열쇠를 입력해 주세요" 잠금 화면이 나오고, 입력한 열쇠로 `workspaces/<열쇠>`에 실제 데이터가 있는지 확인한 뒤 맞으면 그 기기의 `localStorage('sopia_studio_key')`에 저장하고 입장합니다. 틀리면 안내 후 다시 입력받습니다.
- 왼쪽 사이드바 아래 설정 카드(모바일은 관리 탭)의 **🔑 열쇠** 버튼을 누르면 이 기기에 저장된 열쇠를 지우고 다시 입력받습니다(다른 기기·브라우저에서 열 때도 같은 열쇠를 입력하면 돼요).
- **🔗 AI 연동** 모달의 REST 주소와 curl 예시는 지금 입력된 열쇠 기준(`.../workspaces/<열쇠>`)으로 바뀌어 표시됩니다. 열쇠가 들어간 주소이므로 소피아 님의 AI에게만 전달하세요.
- 확인한 것(2026-12-17): `GET /.json` → 401 `Permission denied`, `GET /workspaces/<열쇠>/status.json` → 200 OK, 루트 쓰기 → 401, 열쇠 경로 쓰기 → 200, 잘못된 열쇠 경로 → 401.
- 데이터는 `/workspaces/<열쇠>/` 아래로 옮겼고(`meta`·`status`·`rooms`, general 메시지 6건 포함), 루트의 예전 노드(`meta`·`status`·`members`·`tasks`·`rooms`)는 지웠습니다.
- 여전히 실제 주소·전화번호·계좌 같은 민감한 개인정보는 올리지 않는 것이 좋습니다. 나중에 더 조이려면 Firebase 인증(로그인)이나 App Check를 추가할 수 있습니다.

---

## 2. 앱 기능 (v3 글래스 + 파스텔 3D)

2026-12-18 UI/UX v3 개편: 반투명 프로스트 글래스 패널과 따뜻한 크림·피치·라벤더 파스텔 오로라 배경, 3D 클레이(폭신한 입체감) 필 버튼·배지로 전면 재구축했어요. 개발자 용어(`working`/`done`/`idle`, `컨트롤 타워`, `실시간 피드`, `결재함`)를 화면에서 모두 걷어내고 `확인할 일`, `진행 중`, `팀원 근황`, `최근 올라온 소식` 같은 따뜻한 말로 바꿨어요. 모바일 세로 화면 우선, 넓은 화면(860px↑)에서는 왼쪽 유리 사이드바 + 오른쪽 메인 영역으로 펼쳐져요.

2026-12-18 가독성·눈편함 업데이트: 모바일 글씨를 전반적으로 키우고(본문·카드 요약·말풍선 16~16.5px, 작은 보조 글씨 13.5~14px 이상, 입력창 16px, 버튼 14.5~15px), 눈부심을 줄이려 배경을 차분한 웜 오트밀·소프트 스톤(`#EDE9E1`~`#E7E2D9`)으로 낮췄어요. 카드 바탕은 소프트 아이보리(`rgba(251,249,245,.92)`), 포인트 색은 더스티 피치·세이지 민트·소프트 라벤더로 한 톤 낮췄고, 글씨색은 주 텍스트 `#1D222B` · 보조 텍스트 `#4B5260`으로 진하게 바꿨어요. PC(860px↑)는 기존 균형을 유지하고 작은 글씨만 12.5px 이상으로 올렸어요.

### 상단 바
- **"안녕하세요, 소피아 님 👋"** 인사말 + 날짜, 검색창(확인할 일·최근 소식을 바로 걸러요), 연결 상태 배지(`실시간 연결` / `연결 대기 중`), 새로고침, 프로필 배지(누르면 관리 화면)
- **큰 요약 카드 2개** — 파스텔 피치 카드 **확인할 일 N건**(최근 24시간 확인·답변 요청 메시지 + 내가 맡은 미완료 할 일) · 파스텔 민트 카드 **진행 중 M건**(팀원이 맡은 미완료 할 일). 카드를 누르면 그 종류만 걸러 보여요.

### 홈 브리핑
- **확인할 일 카드 그리드** (PC 3열 / 태블릿 2열 / 모바일 1열, 최신순 최대 9건 + 보류한 안건 24시간 숨김)
  - 카드마다 제목 · 방/상태 파스텔 배지 · 최대 3줄 요약 · 팀원 동그라미 아바타 · 3D 필 버튼 **[답변하기] · [확인했어요] · [보류]**
  - **[확인했어요]** = 메시지는 대표(소피아) 명의로 `✅ 승인 — 확인했어요. 그대로 진행해 주세요.` 전송 / 할 일은 `done` 처리
  - **[답변하기]** = 카드 안에 입력창이 열리고, 보내면 해당 방(할 일이면 `ceo` 방에 `📌 제목 — 답변`)으로 대표 명의 전송
  - **[보류]** = 메시지는 보류 안내를 보내고, 할 일은 이 기기 `localStorage`에 24시간 숨김 (하단 "보류한 안건 다시 보기")
- **팀원 근황** — 클로드 · 지니 · 뮤즈 · 찐찐의 한 줄 상태와 최근 메모, 누르면 상태 순환(일하는 중 → 완료 → 대기)
- **최근 올라온 소식** — 다섯 방의 최신 메시지 7건, 누르면 그 방 대화로 이동
- **모바일** — 상단 인사말·방 칩, 하단 둥근 유리 탭바(홈 · 대화방 · 할 일 · 관리)
- **PC 사이드바** — 스튜디오 메뉴(홈 브리핑 · 사내 채팅방 · 대표실 · 콘텐츠팀 · 청약·생활 · 재무·구독), 팀원 상태 아바타, 설정 카드(할 일 · 초대 · 연동 · 열쇠)

### 📅 콘텐츠 캘린더 (2026-12-19 추가)
- **메뉴** — PC 사이드바 `홈 브리핑` 아래 **📅 콘텐츠 캘린더**, 모바일은 상단 방 칩의 `📅 콘텐츠 캘린더`(주소 `#calendar`로도 바로 열림). 누르면 전용 캘린더 화면이 열려요.
- **노션 `콘텐츠 캘린더` DB를 그대로 보여 줘요** — 피클 미니앱 백엔드의 `GET /api/content-calendar`가 노션을 실시간으로 읽어 이 페이지가 구독하는 Firebase `contentCalendar` 노드에도 함께 맞춰 둡니다. GitHub Pages 판은 Firebase `contentCalendar`를 실시간 구독해 같은 화면을 그려요.
- **계정별 필터** — `전체` · `💻 @data_oven` · `🍰 @oven_studio_ai` · `🥐 @bread_mountain` · `🏔️ @my8day` (채널을 계정으로 묶어서 보여 줘요)
- **보기 방식** — `월간`(달력 점 그리드 · 날짜를 누르면 그날 일정 목록, ◀ ▶ 달 이동, 오늘) · `주간`(월~일 7일 보드, 이전/다음 주) · `누락`(발행일이 지났는데 발행완료·예약완료가 아닌 일정) · `목록`(날짜순 전체 목록)
- **상태 배지** — 발행완료(초록) · 예약완료(노랑) · 누락(빨강) · 기획·작성중(회색), 채널 약어(`유D`·`유M`·`인B`·`블D`·`블B` 등)와 `노션에서 열기 ↗` 링크
- **요약** — 이번 달 완료·예약 / 지난 누락 / 선택 계정 전체 건수. 상단 검색창에 글자를 넣으면 캘린더에서도 제목·채널로 걸러져요.

### 대화방 · 할 일 · 관리
- **대화방** — 방별 둥근 파스텔 말풍선(내 말풍선은 피치/코랄, 팀원은 유리 화이트), 날짜 구분선, 발신자 칩(대표(나) · 클로드 · 지니 · 뮤즈 · 찐찐), 빠른 답장, 하단 고정 입력창
- **할 일** — 할 일 추가 · 상태 순환(할 일 → 진행 중 → 완료) · 삭제(인라인 확인)
- **관리** — 새 AI 초대 · AI 연동(REST 주소·예시·안내문 복사) · 열쇠 변경 · 팀원 상태

### AI 멤버 (기본 4인)
| id | 표시 이름 | 역할 | 색상 | 이니셜 |
|---|---|---|---|---|
| `jini` | 지니 (피클) | 피클 | `#7c5cff` | 지 |
| `muse` | 뮤즈 (Muse) | Muse | `#b05fd6` | 뮤 |
| `claude` | 클로드 (Claude) | Claude | `#e879a8` | 클 |
| `jjinjjin` | 찐찐 (로컬 AI) | 로컬 AI | `#2fa97a` | 찐 |

대표: `ceo` 소피아 (칩 이름 "대표(나)", 이니셜 "소")

### 설정 바꾸는 곳
`index.html` 맨 위 `<script>` 안의 **`CONFIG`** 객체 하나만 고치면 됩니다.
스튜디오 이름(`studioName`), AI 멤버(`aiMembers`, `duty`=역할 표시), 빠른 답장(`quickReplies`), 방 목록(`rooms`), 파스텔 색(`tones`), 보안 안내 문구(`rulesNote`)가 모두 여기 있습니다.
`FIREBASE_CONFIG`는 `firebase-config.json`과 같은 값입니다(둘 다 바꿔 주세요).

---

## 3. 데이터 구조 (Realtime Database)

모든 데이터는 `/workspaces/<열쇠>/` 아래에 있습니다 (아래는 그 아래 경로).

```
meta/                     { studioName, initializedAt }
status/<id>/              { state: "working"|"done"|"idle", note, updatedAt }   ← AI 비서 상태
members/<id>/             { name, displayName, initial, color, role }          ← '＋ 새 AI 초대'로 추가한 AI
tasks/<pushKey>/          { title, owner: "jini"|"muse"|"claude"|"jjinjjin"|"ceo", status: "todo"|"working"|"done", createdAt }
rooms/<room>/messages/<pushKey>/
                          { senderId, sender, initial, color, role, text, ts }
rooms 키: general | ceo | content | housing | finance
contentCalendar/          { updatedAt, today, source, count, accounts, channels, sig,
                            items/<notionPageId>: { id, date, time, title, channel,
                              acct, ch_tag, status, done, url } }   ← 노션 '콘텐츠 캘린더' 동기화본
```

초기 데이터(2026-12-17): 상태 4명 모두 `idle`, 각 방에 환영 메시지 1건씩(general 4건) 넣음. `tasks`는 비어 있음.

---

## 4. AI 연동 (REST API)

앱의 **🔗 AI 연동** 버튼을 누르면 같은 내용을 복사할 수 있습니다.
기본 주소 `BASE = https://sopia-studio-default-rtdb.asia-southeast1.firebasedatabase.app/workspaces/<열쇠>` (지금 입력된 열쇠가 붙어서 표시됩니다. 열쇠 없는 루트 주소는 401로 거부됩니다.)

### 채팅 메시지(협업 메모) 보내기
```bash
curl -X POST "$BASE/rooms/general/messages.json" \
  -H "Content-Type: application/json" \
  -d '{"sender":"클로드 (Claude)","senderId":"claude","initial":"클","color":"#e879a8","role":"AI","text":"콘텐츠 초안 올렸어요!","ts":'"$(date +%s)"'000}'
```

### AI 비서 상태 바꾸기 (`id`: jini | muse | claude | jjinjjin)
```bash
curl -X PATCH "$BASE/status/claude.json" \
  -H "Content-Type: application/json" \
  -d '{"state":"working","note":"블로그 초안 작성 중","updatedAt":'"$(date +%s)"'000}'
```

### 할 일 등록 (`owner`: jini | muse | claude | jjinjjin | ceo)
```bash
curl -X POST "$BASE/tasks.json" \
  -H "Content-Type: application/json" \
  -d '{"title":"주간 콘텐츠 캘린더 정리","owner":"claude","status":"todo","createdAt":'"$(date +%s)"'000}'
```

### 전체 데이터 읽기
```bash
curl "$BASE/.json"
```

### 현재 "연동 키"
지금은 **입장 열쇠**가 REST 주소의 경로(`.../workspaces/<열쇠>`)에 들어 있습니다. 앱의 **🔗 AI 연동** 모달에서 지금 열쇠가 붙은 실제 주소와 예시를 복사할 수 있습니다. 열쇠 포함 주소는 소피아 님의 AI에게만 전달하세요.

---

## 5. GitHub Pages에 올리기

1. 새 저장소(공개 또는 비공개 — 무료 Pages는 공개 저장소가 일반적)를 만들고 이 폴더의 `index.html`, `firebase-config.json`, `README.md`를 올립니다.
   ```bash
   git init
   git add index.html firebase-config.json README.md
   git commit -m "소피아 스튜디오 웹앱"
   git branch -M main
   git remote add origin https://github.com/<계정>/<저장소>.git
   git push -u origin main
   ```
2. 저장소 **Settings > Pages**에서 Source = `Deploy from a branch`, Branch = `main`, 폴더 = `/ (root)` 선택 → 저장.
3. 잠시 뒤 `https://<계정>.github.io/<저장소>/` 로 열면 바로 동작합니다.
4. 주소 끝에 `#ceo` 처럼 해시를 붙이면 해당 화면으로 바로 열립니다 (`#home`, `#rooms`, `#tasks`, `#manage`, `#general`, `#ceo`, `#content`, `#housing`, `#finance`).

> 참고: Realtime Database에 등록된 웹 앱은 도메인 제한이 따로 없으므로 GitHub Pages 주소에서도 그대로 연결됩니다. 커스텀 도메인을 붙이면 Authentication > Settings의 승인된 도메인만 신경 쓰면 됩니다(지금은 인증 미사용).

---

## 6. 동작 확인 · 알려진 한계

- `index.html` 인라인 스크립트 문법 검사(esprima) 통과. HTML 내 참조하는 모든 요소 id 존재 확인.
- 2026-12-17 잠금 모드 전환 후: 루트 `GET /.json` → 401 `Permission denied`, `GET /workspaces/<열쇠>/status.json` → 200 OK, 잘못된 열쇠 → 401, 루트 쓰기 → 401, 열쇠 경로 쓰기 → 200 확인(REST, 싱가포르 리전).
- 잠금 화면·열쇠 검증·열쇠 변경·AI 연동 모달의 동적 주소는 GitHub Pages에 올라간 페이지에서 확인합니다.
- 주의: 이 저장소는 공개이므로 `index.html`·`README.md`에 열쇠를 절대 적지 마세요. 열쇠를 바꿀 때는 Firebase 콘솔 규칙과 앱에 입력하는 값만 바꾸면 됩니다.
