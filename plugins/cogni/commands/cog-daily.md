---
name: cog-daily
description: Create or open today's daily note in Cogni.
---

# /cog-daily - Daily Note (Upsert)

오늘의 Daily Note를 **upsert** 방식으로 관리합니다.

## 동작 방식

### 1. 날짜 확인
```bash
date +%Y-%m-%d
```

### 2. 파일 존재 여부 확인
- 경로: `~/.cogni/notes/daily/{YYYY-MM-DD}.md`

### 3-A. 파일이 없으면 (INSERT)
1. 템플릿 읽기: `~/.cogni/templates/daily.md`
2. `{{date}}` → 오늘 날짜로 치환
3. 파일 생성
4. 내용 출력

### 3-B. 파일이 있으면 (UPDATE)
1. 기존 파일 읽기
2. frontmatter의 `updated` 필드를 오늘 날짜로 갱신
3. **현재 세션 컨텍스트 기반 업데이트**:
   - 새로운 Task 완료 → `### Tasks` 섹션에 추가
   - 새로운 학습/인사이트 → `### Learnings` 섹션에 추가
   - 새로운 노트 생성 → `### Notes` 섹션에 `[[노트명]]` 링크 추가
4. 중복 방지: 이미 존재하는 항목은 추가하지 않음
5. 업데이트된 내용 출력

## 섹션 구조 (표준)

```markdown
---
title: "Daily Note - YYYY-MM-DD"
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [daily]
type: daily
---

## Today

### Tasks
- [x] 완료된 작업
- [ ] 미완료 작업

### Notes
**주제1** → [[관련-노트]]
- 상세 내용

### Learnings
- 오늘 배운 것

### Tomorrow
- [ ] 내일 할 일
```

## 업데이트 규칙

### Tasks 추가
- 새 작업이 완료되면 `- [x] 작업명` 형식으로 추가
- 기존 `- [ ]` 항목이 완료되면 `- [x]`로 변경

### Notes 추가
- 새 노트 작성 시 `**제목** → [[노트-파일명]]` 형식으로 추가
- 기존 Notes 아래에 bullet point로 요약 추가

### Learnings 추가
- 새 인사이트/학습 내용을 bullet point로 추가
- 중복 방지: 유사한 내용이 있으면 병합

## 예시

**첫 호출 (INSERT):**
```
📅 2026-01-06 Daily Note created
```

**재호출 (UPDATE):**
```
📅 2026-01-06 Daily Note updated
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Changes:
+ Task: archdl 플러그인 테스트
+ Note: [[archdl-플러그인-설계]]
+ Learning: LLM-native 도구의 가치
```
