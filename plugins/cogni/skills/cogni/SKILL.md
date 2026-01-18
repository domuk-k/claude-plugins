---
name: cogni
description: |
  PKM system. 노트, 메모, 기록, 정리 키워드에 반응.
  "기록해줘", "정리해줘" 등에 자동 활성화.
---

# Cogni - PKM Skill

노트 저장소: `~/.cogni/notes/`

## 커맨드

- `/cog-daily` - 오늘 노트 (**upsert**: 없으면 생성, 있으면 업데이트)
- `/cog-note <제목>` - 새 노트
- `/cog-search <키워드>` - 검색
- `/cog-sync` - Persona API 동기화 상태 확인

## /cog-daily Upsert 동작

1. **INSERT** (파일 없음): 템플릿에서 새 daily 노트 생성
2. **UPDATE** (파일 있음):
   - `updated` 날짜 갱신
   - 세션 컨텍스트 기반으로 Tasks/Notes/Learnings 섹션 업데이트
   - 중복 방지: 이미 존재하는 항목은 추가하지 않음

## 암시적 활성화

- "기록해줘" → daily 노트에 추가 (upsert)
- "정리해줘" → 노트 구조화
- "뭐 배웠지?" → 노트 검색

## 노트 포맷

```yaml
---
title: "제목"
created: YYYY-MM-DD
tags: []  # AskUserQuestion으로 확인 후 추가
---
```

## 파일명 규칙

**파일명은 항상 영문 kebab-case로 작성한다.**

| 제목 (한글 OK) | 파일명 (영문만) |
|----------------|-----------------|
| "게임에서 AI 창작으로: 도파민 루프의 진화" | `game-to-ai-creation-dopamine-loop.md` |
| "컨텍스트 스위칭의 뇌과학" | `context-switching-neuroscience.md` |
| "AI Native Mindset" | `ai-native-mindset.md` |

**이유:**
- URL 호환성 (블로그 배포 시)
- 터미널에서 자동완성 용이
- 크로스 플랫폼 호환성

## ⚠️ 태그 확인 원칙

노트 생성 시 **반드시** 태그를 물어볼 것:

| 태그 | 의미 | 공개 범위 |
|------|------|-----------|
| `persona` | Persona API 임베딩 | 공개 (RAG 챗봇) |
| `blog` | 블로그 배포 | 공개 |

민감정보 포함 시 `persona`, `blog` 태그 추가 금지.

## 연결성 원칙 (Zettelkasten/PKM)

> "아이디어 간의 관계는 아이디어 자체만큼 중요하다."

노트는 고립되면 죽는다. 폴더가 아닌 **네트워크**로 사고한다.

### 핵심 원칙

**1. 원자성 (Atomicity)**
- 하나의 노트 = 하나의 아이디어
- 재사용 가능한 작은 단위 → 연결 기회 증가
- 제목만 봐도 내용 파악 가능하게

**2. 양방향 링크 (Bidirectional Linking)**
- A → B 링크 시, B에서도 A 연결 인식
- `## Related` 섹션으로 명시적 역링크 관리
- 그래프 뷰에서 패턴 발견 가능

**3. 평면 구조 (Flat Structure)**
- 폴더 계층 최소화, 링크로 구조화
- 태그 + 링크 조합으로 유연한 탐색

### 링크 규칙
- Obsidian 스타일: `[[파일명]]` (확장자 없이)
- 설명 추가 권장: `[[노트명]] - 연결 이유`
- 새 노트 작성 시 **최소 1개** 연결 필수

### 연결 시점
- 노트 생성 시: 관련 노트 탐색 후 링크
- 주기적 정리: 고아 노트(orphan) 연결 보완
- `@cogni` 호출 시: 상호 링크 제안

### 연결 유형
| 유형 | 설명 | 예시 |
|------|------|------|
| **개념적** | 같은 주제/개념 | agent 개념 → agent 사용법 |
| **시간적** | 진행 순서 | 스터디1 → 스터디2 |
| **발전적** | A가 B를 확장 | 메모 → 에세이 |
| **대조적** | 다른 관점 | 찬성론 ↔ 반대론 |

### MOC (Map of Content)
주제별 허브 노트로 진입점 제공:
```markdown
# AI Agent MOC
- [[ai-agent-tool-skill-개념정리]]
- [[deepagents-스터디]]
- [[ai-sdk-v5-crash-course-정리]]
```

복잡한 작업은 `@cogni` 에이전트 사용.
