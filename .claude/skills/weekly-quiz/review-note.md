# 복습 노트 쓰기 (work/<id>/note.json)

9단계 블라인드 확인 뒤, 그 주 10문제의 개념을 한 번에 훑는 짧은 노트를 써요. 10단계에서 `review/<id>.json`으로 복사하고 `npm run note -- <id>`가 .docx·.pdf를 만들어요. 검사기는 `js/note-format.js`의 `checkNote`예요.

## 1. 형식

```
{ id, title, lead: [text], sections: [ { level: 1|2, heading, ref?, blocks: [block] } ] }
block: { type: 'p', text } | { type: 'list', items: [text] } | { type: 'table', head: [text], rows: [[text]], widths?: [n] }
     | { type: 'code', text } | { type: 'tip', items: [text] } | { type: 'key', items: [text] }
Texts may use **bold** and `code`; nothing else is markup.
```

- id는 세트와 같은 주차 id(YYYY-Www)예요.
- table의 각 행은 head와 칸 수가 같아야 하고, 칸은 모두 글이에요 (빈 칸은 `""`).
- 다른 키나 다른 block type은 쓰지 않아요.

## 2. 짜임

1. **title**: "<과목> <N>일차 빠른 복습 노트" 꼴 (예: "데이터 전처리 3일차 빠른 복습 노트"). 여러 과목이면 주된 과목이나 "이번 주"로 써요.
2. **lead**: 두 문장. 이 노트가 다루는 범위와 쓰는 법(문제 풀고 틀린 문항부터 보기)을 적어요.
3. **level 1 "0. 한눈에 보기"**: table 하나. head는 `["개념 묶음", "관련 문항"]`, 행은 묶음마다 (예: `["결측치 처리", "Q1, Q4"]`).
4. **문항마다 level 2 섹션 하나** (Q1~Q10 순서):
   - heading: "N. <개념>" (N은 문항 번호), ref: "관련 문항: QN"
   - blocks 순서:
     - `list`: 핵심 설명 2~4줄
     - (선택) `table` 비교표 또는 `code` 짧은 새 예시
     - `tip`: 헷갈리기 쉬운 점 1~2줄. 그 문항의 오답 보기가 왜 틀렸는지에서 가져와요.
     - `key`: 이것만 기억, 한 줄
5. **level 1 "한 장 요약"**: table, head `["문항", "개념", "한 줄"]`, 10행.
6. **level 1 "부록. 정답표"**: table, head `["문항", "정답"]`, 10행. 객관식은 보기 글을, 단답형은 대표 답을 적어요.

## 3. 쓰기 규칙

- 내용은 이번 세트의 문제·정답·해설·오답 보기와 그 근거 기록에서만 가져와요. 기록에 없는 내용은 넣지 않아요.
- 공개 저장소예요. KT 에이블스쿨 기준(rubric.md 2번)에 따라 강의 교안·실습 자료·과제 정답의 원본 문장이나 코드는 옮기지 않고, 개념을 내 말로 다시 써요. code 블록은 새로 쓴 3~8줄 예시만 써요.
- 짧게 써요. 문항 섹션 하나가 화면 반 쪽을 넘지 않게, 한 줄은 한 문장으로요.
- 강조는 `**굵게**`와 `` `코드` ``만 써요.
- 다 쓰면 아래로 검사해요. `통과`가 나오면 되고, 문제 줄이 나오면 note.json만 고쳐 다시 해요.

```
node -e "import('./js/note-format.js').then(m=>{const n=JSON.parse(require('fs').readFileSync('work/<id>/note.json','utf8'));const e=m.checkNote(n,'<id>');console.log(e.join('\n')||'통과');process.exit(e.length?1:0)})"
```
