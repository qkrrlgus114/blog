# Session-to-Blog Handoff

## 현재 상태

- 이 저장소에는 프로젝트 로컬 스킬 `.codex/skills/session-to-blog` 가 들어 있다.
- 스킬 추가 작업은 커밋 `43ebdce` (`Make the session-to-blog workflow available from this repository`) 로 `main` 및 `origin/main`에 반영되어 있다.
- 다음 세션에서 이 레포를 열면, 전역 `~/.codex/skills`가 아니라 이 레포 안의 `session-to-blog`를 기준으로 이어서 수정하면 된다.

## 포함된 파일

- `.codex/skills/session-to-blog/SKILL.md`
- `.codex/skills/session-to-blog/agents/openai.yaml`
- `.codex/skills/session-to-blog/references/blog-writing-guide.md`
- `.codex/skills/session-to-blog/references/park-gihyeon-style-profile.md`

## 지금 스킬이 아는 것

- 세션 로그, 작업 기록, 디버깅 메모, 커밋/PR 설명, 회고 같은 입력을 받아 블로그 주제와 초안으로 바꾸는 워크플로우
- 한국어 초안 작성 규칙
- HTML 기본 출력 규칙
- 박기현 블로그의 공개 글을 바탕으로 만든 스타일 프로필

## 아직 안 들어간 것

- 비공개 학습 노트
- 개인 회고 원문
- 별도 폴더에 쌓아둔 공부 기록
- 실제 개인 데이터셋을 자동으로 읽는 규칙

즉, 지금 스킬에는 "글쓰기 기준"과 "스타일 가이드"는 있지만, "개인 학습 내용 저장소" 자체는 아직 없다.

## 다음에 이어서 할 일

개인화 강도를 높이려면 아래 순서로 진행하면 된다.

1. 개인 학습 기록, 회고, 기존 블로그 초안, 메모를 레포 안 특정 경로에 모은다.
2. 그 경로를 `references/` 또는 별도 `corpus/` 디렉터리로 버전관리한다.
3. `.codex/skills/session-to-blog/SKILL.md` 에 "이 폴더를 먼저 읽어라" 규칙을 추가한다.
4. 필요하면 글 카테고리 규칙, 금지 표현, 자주 쓰는 문장 습관도 별도 레퍼런스로 분리한다.

## 주의사항

- 사용자 고유 학습내용이 레포에 실제로 추가되지 않았다면, 스킬이 그것을 이미 학습했다고 말하면 안 된다.
- 앞으로 `session-to-blog`를 확장할 때의 소스 오브 트루스는 전역 스킬 디렉터리가 아니라 이 레포의 `.codex/skills/session-to-blog` 다.
- `.omx/` 아래 메모는 로컬 세션 메모라서 Git 기준 인수인계 문서로 보지 않는다.

## 검증 메모

- 스킬 추가 당시 확인한 항목: `git diff --cached --check`, `git diff --cached --stat`, `git push origin main`
- 상호작용 방식으로 실제 스킬 호출까지는 아직 검증하지 않았다.
