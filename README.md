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
- 헤더의 **🔑 열쇠 변경** 버튼을 누르면 이 기기에 저장된 열쇠를 지우고 다시 입력받습니다(다른 기기·브라우저에서 열 때도 같은 열쇠를 입력하면 돼요).
- **🔗 AI 연동** 모달의 REST 주소와 curl 예시는 지금 입력된 열쇠 기준(`.../workspaces/<열쇠>`)으로 바뀌어 표시됩니다. 열쇠가 들어간 주소이므로 소피아 님의 AI에게만 전달하세요.
- 확인한 것(2026-12-17): `GET /.json` → 401 `Permission denied`, `GET /workspaces/<열쇠>/status.json` → 200 OK, 루트 쓰기 → 401, 열쇠 경로 쓰기 → 200, 잘못된 열쇠 경로 → 401.
- 데이터는 `/workspaces/<열쇠>/` 아래로 옮겼고(`meta`·`status`·`rooms`, general 메시지 6건 포함), 루트의 예전 노드(`meta`·`status`·`members`·`tasks`·`rooms`)는 지웠습니다.
- 여전히 실제 주소·전화번호·계좌 같은 민감한 개인정보는 올리지 않는 것이 좋습니다. 나중에 더 조이려면 Firebase 인증(로그인)이나 App Check를 추가할 수 있습니다.

---

## 2. 앱 기능 (v2 실무 관제 대시보드)

2026-12-18 UI/UX v2 개편: 캐릭터·픽셀 평면도를 없애고 깔끔한 카드·모노그램 기반 라이트 톤(`#F8FAFC` 배경 · `#FFFFFF` 카드 · `#E2E8F0` 테두리 · 인디고 `#4F46E5`·에메랄드 `#10B981`·코랄 `#EF4444` 포인트, 다크 모드 대응)으로 바꿨어요. 모바일 세로 화면 우선, 넓은 화면에서는 2~3단 그리드로 펼쳐져요.

### 상단 요약
- **일하는 중 X/4** — 상태가 `working`인 AI 수 / 전체 AI 수
- **오늘 맡긴 일** — 오늘(KST) 등록된 `tasks` 수
- **내 차례** — 담당이 `ceo`(대표=소피아 님)이고 아직 완료되지 않은 `tasks` 수
- **협업 메모** — 오늘(KST) 모든 방에 올라온 메시지 수
- 연결 상태 배지: `실시간 연결됨` / `연결 대기 중` · 근무 중 요약
- 버튼: **🔗 AI 연동** (REST 주소·예시·안내문 확인/복사), **＋ 새 AI 초대** (새 AI 멤버 추가), **🔑 열쇠 변경**

### 탭 구성
1. **관제 홈** — 대표의 병목을 맨 위에서 푸는 3개 영역 + 방 바로가기 + 할 일
   - **🚨 대표님 결재함 (맨 위 1번 영역)** — 완료되지 않은 할 일(`todo`/`working`)과, 다섯 방의 최근 24시간 메시지 중 대표의 확인·승인·답변이 필요한 안건(`여쭐것`, `승인`, `확인`, `선택`, `결정`, `?`, `요청`, `검토` 등이 들어 있고 그 뒤에 `ceo` 답글이 없는 최신 메시지)을 최신순으로 최대 5건 표시. 다른 창으로 이동하지 않고 카드 안에서 바로 **[✅ 승인]** (`ceo` 명의로 답글 전송 / 할 일은 `done` 처리) · **[✏️ 답변]** (카드 안 답장 입력 후 `ceo` 명의로 전송) · **[⏸ 보류]** (메시지는 보류 안내를 보내고, 할 일은 이 기기에서 24시간 숨김) 버튼을 누를 수 있어요.
   - **🗼 컨트롤 타워 & 팀원 역할** — 맨 위에 **클로드 (컨트롤 타워 · PC)**, 그 아래 **지니 (외부 · 일정)**, **뮤즈 (콘텐츠 기획)**, **찐찐 (로컬 보조 · 대기)** 카드. 각 카드에 실시간 상태 배지(`working`/`done`/`idle` — 누르면 순환), 최근 작업 메모, 마지막 갱신 시각.
   - **📡 전체 실시간 피드** — 다섯 방의 최신 활동 30건을 시간순(최신 위)으로 방 배지와 함께 1줄씩 표시. 항목을 누르면 그 방 채팅으로 이동.
   - **💬 방별 대화** — 다섯 방 카드(최근 메시지 미리보기·오늘 메모 수), 누르면 채팅으로 이동.
   - **📋 오늘 맡긴 일** — 할 일 추가·상태 순환(할 일 → 진행 중 → 완료)·삭제(인라인 확인).
2. **사내 채팅방** (`general`)
3. **대표실** (`ceo`)
4. **콘텐츠팀** (`content`)
5. **청약·생활** (`housing`)
6. **재무·구독** (`finance`)

### 채팅방 공통
- 날짜 구분선(`오늘 · 12월 17일`), 발신자 아바타·이름·시간, 말풍선(대표 메시지는 오른쪽 보라 그라데이션)
- **발신자 칩**: 대표(나) · 지니 · 뮤즈 · 클로드 · 찐찐 — 고른 이름으로 메시지가 등록됩니다
- **빠른 답장**: `오늘 할 일 완료!`, `인수인계 확인`, `수고했어요 🌸` — 누르면 바로 전송
- **협업 메모 입력창**: 선택한 발신자로 `rooms/<방>/messages`에 push → 실시간 반영

### AI 멤버 (기본 4인)
| id | 표시 이름 | 역할 | 색상 | 이니셜 |
|---|---|---|---|---|
| `jini` | 지니 (피클) | 피클 | `#7c5cff` | 지 |
| `muse` | 뮤즈 (Muse) | Muse | `#b05fd6` | 뮤 |
| `claude` | 클로드 (Claude) | Claude | `#e879a8` | 클 |
| `jjinjjin` | 찐찐 (로컬 AI) | 로컬 AI | `#2fa97a` | 찐 |

대표: `ceo` 소피아 (칩 이름 "대표(나)", 이니셜 "소")

### 설정 바꾸는 곳
`index.html` 맨 위 `<script>` 안의 **`STUDIO_CONFIG`** 객체 하나만 고치면 됩니다.
스튜디오 이름(`studioName`, `studioNameEn`), 태그라인, AI 멤버(`aiMembers`, `duty`=역할 표시), 빠른 답장(`quickReplies`), 방 목록(`rooms`), 보안 안내 문구(`rulesNote`)가 모두 여기 있습니다.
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
4. 주소 끝에 `#general` 처럼 해시를 붙이면 해당 탭으로 바로 열립니다 (`#home`, `#ceo`, `#content`, `#housing`, `#finance`).

> 참고: Realtime Database에 등록된 웹 앱은 도메인 제한이 따로 없으므로 GitHub Pages 주소에서도 그대로 연결됩니다. 커스텀 도메인을 붙이면 Authentication > Settings의 승인된 도메인만 신경 쓰면 됩니다(지금은 인증 미사용).

---

## 6. 동작 확인 · 알려진 한계

- `index.html` 인라인 스크립트 문법 검사(esprima) 통과. HTML 내 참조하는 모든 요소 id 존재 확인.
- 2026-12-17 잠금 모드 전환 후: 루트 `GET /.json` → 401 `Permission denied`, `GET /workspaces/<열쇠>/status.json` → 200 OK, 잘못된 열쇠 → 401, 루트 쓰기 → 401, 열쇠 경로 쓰기 → 200 확인(REST, 싱가포르 리전).
- 잠금 화면·열쇠 검증·열쇠 변경·AI 연동 모달의 동적 주소는 GitHub Pages에 올라간 페이지에서 확인합니다.
- 주의: 이 저장소는 공개이므로 `index.html`·`README.md`에 열쇠를 절대 적지 마세요. 열쇠를 바꿀 때는 Firebase 콘솔 규칙과 앱에 입력하는 값만 바꾸면 됩니다.
