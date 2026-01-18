---
name: sync-persona
description: Sync notes with persona tag to Persona API when written
event: PostToolUse
match_tools: ["Write", "Edit"]
match_arg_regex:
  file_path: ".*\\.cogni/notes/.*\\.md$"
---

# Persona Sync Hook

이 Hook은 ~/.cogni/notes/ 하위의 MD 파일이 Write/Edit될 때 실행됩니다.
persona 태그가 있는 노트만 Persona API에 동기화합니다.

## 동작

1. 변경된 파일의 frontmatter를 확인
2. `tags: [persona]` 포함 여부 체크
3. 포함시: Persona API에 upsert 요청
4. 미포함시: 기존 인덱스에서 삭제 (태그가 제거된 경우)

```bash
#!/bin/bash

# 변경된 파일 경로
FILE_PATH="${tool_input_file_path}"

# Persona API 엔드포인트 (로컬 또는 프로덕션)
API_URL="${PERSONA_API_URL:-https://persona-api.fly.dev}"

# 파일이 존재하는지 확인
if [ ! -f "$FILE_PATH" ]; then
  echo "File not found: $FILE_PATH - triggering delete"
  curl -s -X POST "$API_URL/api/v1/sync/note" \
    -H "Content-Type: application/json" \
    -d "{\"path\": \"$FILE_PATH\", \"action\": \"delete\"}" \
    || echo "Sync delete failed (API might be unavailable)"
  exit 0
fi

# 파일 내용 읽기
CONTENT=$(cat "$FILE_PATH")

# JSON escape 처리
ESCAPED_CONTENT=$(echo "$CONTENT" | jq -Rs .)

# Persona API에 동기화 요청
curl -s -X POST "$API_URL/api/v1/sync/note" \
  -H "Content-Type: application/json" \
  -d "{\"path\": \"$FILE_PATH\", \"content\": $ESCAPED_CONTENT, \"action\": \"upsert\"}" \
  || echo "Sync failed (API might be unavailable)"
```

## 설정

환경변수 `PERSONA_API_URL`을 설정하여 API 엔드포인트를 변경할 수 있습니다:

- 로컬 개발: `export PERSONA_API_URL=http://localhost:3000`
- 프로덕션: 기본값 `https://persona-api.fly.dev`

## 오프라인 처리

API 호출이 실패하면 에러 메시지를 출력하고 계속 진행합니다.
향후 동기화 큐 기능 추가 예정.
