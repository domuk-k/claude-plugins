---
description: Create a new note
argument-hint: <title>
---

Create a new note with title: $ARGUMENTS

1. Convert title to kebab-case for filename

2. **AskUserQuestion으로 태그 확인** (CRITICAL):
   ```
   question: "이 노트에 추가할 태그가 있나요?"
   header: "Tags"
   options:
     - label: "persona"
       description: "Persona API에 공개 (RAG 챗봇에서 검색됨)"
     - label: "blog"
       description: "블로그에 배포"
     - label: "없음"
       description: "태그 없이 저장"
   multiSelect: true
   ```

3. Generate frontmatter with selected tags:
   ```yaml
   ---
   title: "$ARGUMENTS"
   created: {today's date}
   updated: {today's date}
   tags: [{선택된 태그들}]
   type: fleeting
   ---
   ```

4. Save to `~/.cogni/notes/fleeting/{filename}.md`

5. **태그에 따른 후속 작업**:
   - `persona` 태그 → Persona API 동기화 실행
   - `blog` 태그 → 블로그 배포 트리거

6. Confirm creation
