# Agent Guide

이 저장소는 GitHub Pages(Jekyll) 블로그다. 공개 저장소이므로 여기에 쓰는 내용은 모두 공개된다.

## 학습 기록 (`_pages/Study/`)

주제별 폴더에 학습 계획과 진행 상태를 Markdown으로 관리한다.

- `_pages/Study/<주제>/plan.md`: 계획서와 체크리스트. 맨 위 "현재 상태 / 다음 할 일" 섹션이 이어서 진행할 지점이다.
- `_pages/Study/<주제>/YYYY-MM-DD.md`: 날짜별 기록 (필요할 때 추가)
- `_pages/Study/<주제>/index.md`: 메뉴용, 빈 front matter

현재 주제와 실습 저장소:

| 주제 | 계획 문서 | 실습 저장소 |
| --- | --- | --- |
| GitOps CI/CD (Jenkins, ArgoCD) | `_pages/Study/gitops-cicd/plan.md` | https://github.com/myunghoonju/cicd-practice-lab |
| Spring Boot 4.2 | `_pages/Study/spring-boot-4.2/plan.md` | https://github.com/myunghoonju/practice |

## 작업 규칙

- 학습 문서를 만들거나 수정하기 전에 변경안을 먼저 보여 주고 사용자 승인을 받는다. 승인은 그 변경 한 건에만 적용된다.
- 실습 명령(설치, 배포, 클러스터 변경)은 사용자가 직접 실행한다. 에이전트는 가이드만 제공하고, 조회 명령도 사용자가 요청할 때만 실행한다.
- commit, push는 사용자가 직접 한다.
- GitHub PAT, kubeconfig, 접속 키 같은 실제 비밀 정보는 적지 않는다. 실습용 기본 계정은 적어도 된다.
- 새 학습 주제를 만들 때는 plan.md에 "현재 상태 / 다음 할 일", "새 머신에서 환경 재현" 섹션을 두고, 실습 저장소의 AGENTS.md나 CLAUDE.md에 plan.md 위치를 적는다.
