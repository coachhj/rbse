# 최고의 나 성찰 (RBSE) 웹앱 — 설치와 사용 안내

## 파일
| 파일 | 하는 일 |
|---|---|
| `index.html` | 앱 전체 (코치 대시보드, 응답자 글쓰기, 고객 화면) |
| `config.js` | Firebase **databaseURL만** 넣는 설정 파일. API 키는 넣지 않습니다. |
| `database.rules.json` | Firebase Realtime Database 보안 규칙 |

API 키가 들어가지 않으므로 GitHub에 올려도 '비밀키 노출' 경고 메일이 오지 않습니다.

## 설치 (약 10분)

### 1. Firebase 데이터베이스 만들기
1. https://console.firebase.google.com 에서 새 프로젝트를 만듭니다. (예: `rbse-coaching`)
2. 왼쪽 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**
   - 위치: 싱가포르(asia-southeast1)
   - 보안 규칙: **잠금 모드**로 시작
3. **규칙** 탭을 열고 `database.rules.json` 내용을 전부 붙여 넣은 뒤 **게시**합니다.
4. **데이터** 탭 위쪽의 주소(`https://…firebasedatabase.app`)를 복사합니다.

> 이미 쓰는 Firebase 프로젝트(예: tit-for-tat)에 함께 두려면, 기존 규칙을 지우지 말고 `"rules": { … }` 안에 `"rbse": { … }` 블록만 추가하세요. 새 프로젝트를 따로 만드는 편이 더 안전하고 간단합니다.

### 2. config.js 수정
```js
window.RBSE_CONFIG = {
  databaseURL: "https://rbse-coaching-default-rtdb.asia-southeast1.firebasedatabase.app"
};
```

### 3. GitHub Pages에 올리기
1. GitHub에서 새 저장소를 만듭니다. (예: `coachhj/rbse`)
2. `index.html`, `config.js`를 올립니다. (`database.rules.json`, `README.md`는 함께 올려도 되고 빼도 됩니다.)
3. 저장소 **Settings → Pages → Branch: main / (root) → Save**
4. 1~2분 뒤 `https://coachhj.github.io/rbse/` 에서 열립니다.

## 사용법

### 코치
1. `https://coachhj.github.io/rbse/#/coach` 로 들어갑니다. (즐겨찾기 해 두세요)
2. 처음에는 코치 암호를 정합니다. 6자 이상, 한 번 더 입력해 확인합니다. **암호는 어디에도 저장되지 않아 잊으면 되찾을 수 없습니다.**
3. **새 고객 만들기**: 이름, 목표 응답 수(기본 10), 마감일(기본 1주 뒤)
4. 고객 카드의 **[고객 링크 복사]** → 고객에게 보냅니다.
5. 대시보드에서 고객별 응답 수와 마감일을 봅니다. [고객 화면 열기]로 고객과 같은 화면을 볼 수 있습니다.

### 고객
1. 받은 고객 링크를 엽니다. (이 링크는 고객 본인만 가지고 있어야 합니다)
2. **받은 이야기** 탭의 초대 문구를 복사해 카카오톡 등으로 주변 10~20명에게 보냅니다.
3. 이야기가 도착하면 바로 읽을 수 있고, 마음에 남는 장면은 **[테마에 담기]** 합니다.
4. **테마 찾기** 탭에서 테마 이름과 '내게 주는 의미'를 정리합니다.
   - 선택: **[AI 분석용 글 복사]** → Claude 같은 AI에 붙여 넣으면 놓친 테마를 확인할 수 있습니다. 응답자 이름은 빠지고 번호로만 복사됩니다.
5. **베스트 셀프** 탭에서 초상을 씁니다. (입력하면 자동 저장)
6. **인쇄** 탭 → [인쇄 / PDF로 저장]

### 응답자
글쓰기 링크로 들어와 실명이나 익명을 고르고, 관계를 선택한 뒤 이야기를 1~3개 씁니다. 작성 중인 글은 그 기기에 임시 저장됩니다.

## 보안 수준 (알아 두실 점)
- **응답 내용은 암호화**되어 저장됩니다. 고객 링크(와 그 링크를 아는 코치)로만 풀 수 있습니다. 글쓰기 링크를 가진 응답자끼리는 서로의 글을 읽을 수 없습니다.
- 고객 목록은 코치 암호로만 열립니다. 데이터베이스 주소를 알아도 전체 목록을 볼 수 없도록 규칙을 짰습니다.
- 다만 로그인 방식이 아니라 **"추측할 수 없는 링크 + 코치 암호"** 방식입니다. 고객 링크가 다른 사람에게 넘어가면 그 사람도 열어 볼 수 있으니, 고객에게 링크를 다른 사람과 나누지 말라고 안내해 주세요.
- 고객을 삭제하면 받은 이야기, 테마, 초상이 모두 지워집니다.

## 참고
- 원 활동: Roberts, Dutton, Spreitzer, Heaphy, Quinn, "Composing the Reflected Best-Self Portrait" (Academy of Management Review, 2005), "How to Play to Your Strengths" (Harvard Business Review, 2005)
- 글꼴은 Pretendard(jsDelivr CDN)를 씁니다. 불러오지 못하면 기기 기본 글꼴로 보입니다.
