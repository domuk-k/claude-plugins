---
description: Persona API 동기화 상태 확인 및 강제 동기화
argument-hint: "[status|sync|force]"
---

# /cog-sync - Persona API 동기화

## 사용법

```
/cog-sync              # 상태 확인 (기본)
/cog-sync status       # 상태 확인
/cog-sync sync         # persona 태그 노트 동기화
/cog-sync force        # 전체 재동기화
```

## 동작

### status (기본)

Persona API 동기화 상태를 확인합니다.

```bash
# API 상태 확인
curl -s "https://persona-api.fly.dev/api/v1/sync/status?tag=persona" | jq .
```

### sync

`~/.cogni/notes/` 하위의 persona 태그 노트들을 동기화합니다.

1. `tags: [persona]`가 있는 노트 검색
2. 각 노트를 Persona API에 upsert

```bash
# persona 태그 노트 찾기 (정확한 단어 경계 매칭, personal 제외)
grep -rlE 'tags:.*\bpersona\b' ~/.cogni/notes/ --include="*.md"

# 각 파일에 대해 동기화
for file in $(grep -rlE 'tags:.*\bpersona\b' ~/.cogni/notes/ --include="*.md"); do
  echo "Syncing: $file"
  curl -s -X POST "https://persona-api.fly.dev/api/v1/sync/note" \
    -H "Content-Type: application/json" \
    -d "{\"path\": \"$file\", \"content\": $(cat "$file" | jq -Rs .), \"action\": \"upsert\"}"
done
```

### force

모든 persona 관련 노트를 강제로 재동기화합니다.
기존 인덱스를 초기화하고 처음부터 다시 인덱싱합니다.

## 환경변수

- `PERSONA_API_URL`: API 엔드포인트 (기본: https://persona-api.fly.dev)

## 응답 예시

```json
{
  "success": true,
  "tag": "persona",
  "documentCount": 12,
  "paths": [
    "/Users/dwkim/.cogni/notes/persona/resume.md",
    "/Users/dwkim/.cogni/notes/persona/experience.md"
  ]
}
```
