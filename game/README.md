# 두근두근♡ 미·연·시 : 미래 연대 시뮬레이션

환경정책입문 C조 최종발표에서 쓰는 QR 참여 게임입니다.

## 주소

- 발표자 화면 (노트북, → ← 로 넘김): https://sungjaeoh.github.io/envpolicy-presentation/?view=host
- 참가자 화면 (휴대폰, QR로 들어옴): https://sungjaeoh.github.io/envpolicy-presentation/
- 발표 화면 (프로젝터, 따라가기만 함): https://sungjaeoh.github.io/envpolicy-presentation/?view=screen
- 대본 점검 (선택지별 점수·호감도 표): https://sungjaeoh.github.io/envpolicy-presentation/?view=check

이전 형식(1차·2차 투표)은 주소 뒤에 `classic/`을 붙이면 열립니다.

## 발표 당일

1. 발표자 화면에서 **관리 → 새 세션으로 시작**
2. **관리 → 발표 화면 열기 (새 창)** → 프로젝터 쪽으로 옮겨 F11. 두 화면 위쪽의 "세션 …"이 같은지 확인
3. 발표 화면 왼쪽 아래 **🔈 소리 켜기**를 한 번 누름
4. → 키로 진행. 투표 장면에 들어가면 투표가 열리고, 다음으로 넘어가면 닫힘
5. 끝나면 **관리 → 응답 내려받기 (CSV)**, 그다음 **전체 초기화**

발표 전에 `config.js`의 `showDraftMarks`를 `false`로 바꿔 "임시" 표시를 끕니다.

## 고치는 파일

- `content.js` — 화면에 나오는 글 전부(대본). 칸마다 설명이 주석으로 붙어 있음
- `config.js` — 설정(엔딩 경계, 선택지 순서 섞기, 점수 숨기기, 효과음 등)
- `style.css` — 디자인

`index.html`과 `core/` 폴더는 손대지 않아도 됩니다.

깃허브에서 파일을 열고 연필 아이콘 → 고친 뒤 **Commit changes**. 1~2분 뒤 반영되고, 그대로 보이면 강력 새로 고침(Ctrl+Shift+R, 맥은 Cmd+Shift+R)을 합니다. 쉼표나 따옴표가 빠지면 페이지에 "content.js 몇 번째 줄 근처에 오류"라고 뜹니다.

## 대본 고칠 때

- `D('...')` — 팀 문서 문구를 그대로 쓰지 않은 줄(화면에 "임시" 표시). 확정하면 `D( )`를 벗김
- 대사 — `['인물', '대사', '표정']`. 인물은 `haesol`, `yoon`, `kang`, `field`(김바다·린 위안)
- 선택지 — `tag`(이름표), `line`(설명), `score`(점수), `affinity`(고르면 네 사람 호감도가 바뀌는 값, ▲ 2 ~ ▼ -2), `react`(가장 많이 나왔을 때 반응 대사)
- `[[용어]]` — 점선 밑줄. 발표자가 누르면 `glossary`의 풀이가 크게 뜸. `==글==`은 형광펜
- 인물 그림 — `img/` 폴더에 올리고 그 인물 줄에 `image: 'img/haesol.png'`(김바다·린 위안은 사례 줄에 `fieldImage`)

고친 뒤 `?view=check`를 열면 선택지마다 점수와 호감도, 손해 보는 사람이 없는 선택지가 표로 나옵니다.

### 중간 선택지(②)에 표가 몰리는 것을 줄이려면

- ②에도 대가 주기 — 그 선택지의 `affinity`에서 한 사람을 `-1`로, `react`에 불만 한 줄
- 순서 섞기 — `config.js`의 `shuffleChoices: true` (직접 정하려면 그 Stage에 `order: [2, 0, 1]`)
- 점수 숨기기 — `config.js`의 `showChoiceScore: false`
- 이유 칸 안내 바꾸기 — `content.js`의 `reasonPrompt`
- 선택지 수(2~4개)나 점수 바꾸기 — 그대로 적으면 만점과 엔딩 경계가 따라 바뀜. 4개로 늘릴 때만 `core/firebase-rules.json`을 Firebase 규칙 탭에 다시 게시

## 점수와 엔딩

한 사람의 점수는 고른 선택지의 점수(0·1·2)입니다. 사례마다 반 평균 = Stage 1 평균 + Stage 2 평균(만점 4점)이고, 1.5점 이하면 엔딩 A, 2.5점 이상이면 엔딩 C, 그 사이면 엔딩 B입니다. 반응 대사는 가장 많이 고른 선택지의 것을 읽습니다.

## 알아 둘 것

- 저장소와 페이지는 공개입니다. 응답(이름·학과·투표)은 Firebase에만 저장됩니다.
- Firebase 규칙은 2026년 12월 31일까지만 읽기·쓰기를 허용합니다.
- `config.js`의 `databaseURL`을 비우면 데모 모드(같은 브라우저의 탭끼리만 연결)가 됩니다.

## 미연시 테마 (v2 디자인)

- `theme.css`: 미연시 UI 전체 (style.css 뒤에 불러옴). 색은 핑크·화이트·플럼 하나로 통일.
- 글꼴(`fonts/`, 모두 OFL): 제목·이름 Dongle, 본문 고운돋움, 숫자·영문 보조 Pretendard. 인터넷 없이도 동작.
- 인물(`img/char/`): haesol·yoon·kang·kimbada·linyuan.png (배경 투명). content.js의 `image`, `fieldImage`, 로어북 도감 카드 `image`에서 연결.
  대화 장면엔 4명이 서고, 현장지기 자리는 새만금=김바다, 대만=린 위안으로 바뀜. 캐릭터 도감은 5명 따로.
- 배경(`img/bg/`): office.jpg(타이틀·로어북·에필로그), saemangeum.jpg, taiwan.jpg. 바꾸려면 같은 이름으로 덮어쓰기.
- 표지: content.js의 `cover: ''`에 경로(예: 'img/cover.png')를 넣으면 로비 왼쪽 카드에 표시.
- 대사는 모두 최종본(임시 표시 없음). config.js `showDraftMarks: false`.
