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
  - 생성 모드: **테스트 모드** (아래 보안 규칙 참고)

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

### Realtime Database 보안 규칙 (실제 적용 상태)

콘솔 > Realtime Database > 규칙 탭에 실제로 들어가 있는 내용:

```json
{
  "rules": {
    ".read": "now < 1800025200000",
    ".write": "now < 1800025200000"
  }
}
```

- **테스트 모드**: 2027-01-16 00:00 (한국시간)까지 **누구나 읽기/쓰기 가능**
- `1800025200000` = 2027-01-16 00:00:00 KST. 이 시각이 지나면 모든 읽기/쓰기가 거부되어 앱이 동기화되지 않습니다. 그 전에 아래 보안 권장사항 중 하나를 적용해야 합니다.
- 확인한 것: REST `PUT`/`GET`으로 쓰기·읽기 모두 정상 동작(생성 직후 테스트 후 테스트 노드 삭제).

### 보안 권장사항 (아직 적용 안 함)

현재는 Database URL만 알면 누구나 읽고 쓸 수 있어 **민감한 개인정보(실제 주소·전화번호·계좌 등)를 올리면 안 됩니다.** 지금 앱은 그런 정보를 HTML에 하드코딩하지 않았고, 초기 데이터에도 넣지 않았습니다.

나중에 잠그는 방법(택 1):

1. **Firebase 인증(로그인) + 규칙 제한** — Authentication에서 Google 로그인 등 활성화 후
   `".read": "auth != null"`, `".write": "auth != null"` 로 변경. 가장 표준적.
2. **App Check** — 웹 앱에 reCAPTCHA v3 등으로 App Check를 붙여 앱 밖의 요청 차단.
3. **패스코드/규칙 제한** — 인증 없이 가려면 규칙으로 쓰기 경로·형태를 최소한 제한하고(예: `chat` 아래만 쓰기 허용, 필드 검증), 정적 호스팅에 패스코드 게이트를 두는 방식. 완전한 보안은 아니므로 참고용.
4. 테스트 모드 만료(2027-01-16) 전에는 규칙을 반드시 손봐야 접속이 유지됩니다.

---

## 2. 앱 기능

### 상단 요약 카드
- **일하는 중 X/4** — 상태가 `working`인 AI 수 / 전체 AI 수
- **오늘 맡긴 일** — 오늘(KST) 등록된 `tasks` 수
- **내 차례** — 담당이 `ceo`(대표=소피아 님)이고 아직 완료되지 않은 `tasks` 수
- **협업 메모** — 오늘(KST) 모든 방에 올라온 메시지 수
- 상태 칩: `지니 (피클) · 대기`, `뮤즈 (Muse) · 대기`, `클로드 (Claude) · 대기`, `찐찐 (로컬 AI) · 대기` (상태에 따라 일하는 중/완료/대기)
- 버튼: **🔗 AI 연동** (REST 주소·예시·안내문 확인/복사), **＋ 새 AI 초대** (새 AI 멤버 추가)

### 탭 구성
1. **전체 평면도** — 방 5개 카드(최근 메시지 미리보기·오늘 메모 수), AI 비서 현황(상태 버튼으로 working→done→idle 순환), 오늘 맡긴 일(추가·상태 순환·삭제)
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
스튜디오 이름(`studioName`, `studioNameEn`), 태그라인, AI 멤버(`aiMembers`), 빠른 답장(`quickReplies`), 방 목록(`rooms`), 보안 안내 문구(`rulesNote`)가 모두 여기 있습니다.
`FIREBASE_CONFIG`는 `firebase-config.json`과 같은 값입니다(둘 다 바꿔 주세요).

---

## 3. 데이터 구조 (Realtime Database)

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
기본 주소 `BASE = https://sopia-studio-default-rtdb.asia-southeast1.firebasedatabase.app`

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
지금은 **없습니다.** 테스트 모드 규칙이라 Database URL만 있으면 누구나 읽고 쓸 수 있습니다.
(보안 규칙을 잠그면 인증 토큰이나 App Check 토큰을 함께 보내도록 예시를 바꿔야 합니다.)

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
4. 주소 끝에 `#general` 처럼 해시를 붙이면 해당 탭으로 바로 열립니다 (`#floor`, `#ceo`, `#content`, `#housing`, `#finance`).

> 참고: Realtime Database에 등록된 웹 앱은 도메인 제한이 따로 없으므로 GitHub Pages 주소에서도 그대로 연결됩니다. 커스텀 도메인을 붙이면 Authentication > Settings의 승인된 도메인만 신경 쓰면 됩니다(지금은 인증 미사용).

---

## 6. 동작 확인 · 알려진 한계

- `index.html` 인라인 스크립트 문법 검사(esprima) 통과. HTML 내 참조하는 모든 요소 id 존재 확인.
- Realtime Database REST 읽기/쓰기 정상 확인(싱가포르 리전), 초기 데이터 4명 상태 + 환영 메시지 입력 완료.
- 실제 브라우저에서의 렌더링/실시간 구독은 이 작업 환경에 정적 호스팅이 없어 실행해 보지 못했습니다. GitHub Pages에 올린 뒤 `실시간 연결됨` 배지와 메시지 등록을 한 번 확인해 주세요.
- 테스트 모드 규칙은 2027-01-16 00:00 KST에 만료됩니다. 그 전에 규칙을 잠그거나 갱신하세요.
