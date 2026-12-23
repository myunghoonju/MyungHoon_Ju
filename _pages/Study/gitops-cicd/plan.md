---
title: "Jenkins와 ArgoCD로 배우는 실전 GitOps CI/CD 학습 계획 및 섹션별 체크리스트"
date: "2026-12-13"
---

## 현재 상태 / 다음 할 일

> 이어서 진행하는 사람이나 에이전트는 이 섹션부터 읽는다. 실습할 때마다 갱신한다.

- 마지막 갱신: 2026-12-23
- 완료
  - OrbStack Kubernetes 활성화 (context `orbstack`, 노드 v1.36.5+orb1 Ready)
  - Jenkins 컨테이너에서 `https://k8s.orb.local:26443` 접속 확인 (API 서버 인증서 SAN에 `k8s.orb.local` 포함)
  - 학습 계획(이 문서) 작성
  - OrbStack "Use domain in kubeconfig" 켬. server 주소 `https://k8s.orb.local:26443`, Mac과 컨테이너 양쪽에서 `kubectl get nodes` 확인
  - `cicd-practice-lab`의 Mac용 스크립트와 Jenkinsfile을 `--context orbstack`으로 변경, `docker-compose.yml`의 `extra_hosts` 제거 (Windows용 `*.ps1`, README, TROUBLESHOOTING은 강의 원문 비교용으로 유지. Jenkins credential ID는 OrbStack에 맞춰 12-23에 `kubeconfig-docker-desktop`에서 `kubeconfig-orbstack`으로 변경)
  - 섹션 2 완료: Jenkins 기동, `verify.sh` 통과, ArgoCD 설치(Pod 7개 Running), ArgoCD admin 비밀번호를 admin123!로 변경, ArgoCD UI는 https://argocd-server.argocd.svc.cluster.local 로 접속, GitHub private 저장소 `product-service`, `product-service-manifests` 생성
  - 섹션 3 실습 완료: `product-service:local` 이미지 빌드, `<내계정>` 치환, 두 저장소에 초기 push
  - 실습 머신 변경: 저장소는 `~/Projects` 아래에 clone. 이 Mac에 Jenkins를 새로 설치함 (ArgoCD는 아직 없음)
  - 섹션 4 일부 완료: Credentials 등록, Job `product-service-pipeline` 생성, dev Push 배포 성공 (빌드 #3, #4)
  - staging 승인 배포 성공 (빌드 #10, `release-mgr` 승인). Jenkinsfile의 `submitter`를 역할 이름 `release-managers`에서 사용자 ID `release-mgr`로 변경, Deploy 단계에 `rollout status` 추가
  - Slack `#deploy` 채널로 빌드 결과 알림 연결
  - 처음부터 staging 승인 배포까지의 방법과 겪은 오류를 [SETUP-GUIDE.md](https://github.com/myunghoonju/cicd-practice-lab/blob/main/SETUP-GUIDE.md)에 정리
- 다음 할 일
  1. 섹션 4: Jenkinsfile의 `Test` 단계 주석 해제
  2. 섹션 5 시작 전: 이 Mac에 `infra/argocd/install-argocd.sh`로 ArgoCD 설치
- 막힌 부분: 없음

## 개요

- 강의: [Jenkins와 ArgoCD로 배우는 실전 GitOps CI/CD](https://www.inflearn.com/course/practical-gitops-cic) (인프런, 섹션 10개, 94강, 10시간 40분)
- 실습 저장소: [myunghoonju/cicd-practice-lab](https://github.com/myunghoonju/cicd-practice-lab) (로컬 `/Users/ju/apps/cicd-practice-lab`)
- 실습 환경: macOS + **OrbStack** (강의는 Docker Desktop 기준). Kubernetes는 OrbStack 내장 클러스터, Jenkins는 Docker Compose 컨테이너
- 편집기: IntelliJ

### 저장소 구성

강의는 저장소를 3개로 나눠 쓴다.

| 폴더 | 역할 | 별도 GitHub 저장소 |
| --- | --- | --- |
| `infra/` | Jenkins(Docker Compose), ArgoCD, Argo Rollouts 설치 스크립트 | 아니요 |
| `product-service/` | 상품 목록 API (Spring Boot) + Jenkinsfile | 예 (`product-service`) |
| `product-service-manifests/` | Kustomize 매니페스트 + ArgoCD 리소스 (GitOps 저장소) | 예 (`product-service-manifests`) |

섹션 3에서 `product-service`, `product-service-manifests`를 본인 GitHub 저장소로 따로 push하고, 파일 안의 `<내계정>`을 `myunghoonju`로 바꾼다.

### 실습 계정 (연습용 기본값)

| 대상 | 계정 | 비밀번호 | 용도 |
| --- | --- | --- | --- |
| Jenkins | admin | admin123! | 관리자 |
| Jenkins | dev1 | dev12345! | 개발자 (승인 권한 없음) |
| Jenkins | release-mgr | release12345! | staging/production 배포 승인 |
| ArgoCD | admin | admin123! | 설치 직후 초기 비밀번호(`argocd-initial-admin-secret`)에서 UI로 변경 |

GitHub PAT, kubeconfig 같은 실제 비밀 정보는 이 문서에 적지 않는다.

## OrbStack 적용 사항

강의 자료와 저장소 스크립트는 Docker Desktop을 전제로 한다. OrbStack에서는 아래처럼 바꾼다.

| 항목 | 저장소 기준 (Docker Desktop) | OrbStack |
| --- | --- | --- |
| kubectl 컨텍스트 | `--context docker-desktop` | `--context orbstack` |
| 컨텍스트가 들어간 파일 | `infra/setup-mac.sh`, `infra/verify.sh`, `infra/argocd/install-argocd.sh`, `infra/argocd/install-argo-rollouts.sh`, `product-service/Jenkinsfile` | 같은 파일 수정 |
| Jenkins 컨테이너 → K8s API | `kubernetes.docker.internal` + `extra_hosts` | `k8s.orb.local` (OrbStack "Use domain in kubeconfig" 켜기) |
| 클러스터 활성화 | Docker Desktop > Settings > Kubernetes | OrbStack > Settings > Kubernetes > Enable, 또는 `orb start k8s` |
| 정리 명령 | `kubectl --context docker-desktop delete ns ...` | `kubectl --context orbstack delete ns ...` |
| 클러스터 서비스 접속 (ArgoCD UI 등) | `kubectl port-forward svc/argocd-server -n argocd 8443:443` 후 https://localhost:8443 | port-forward 없이 https://argocd-server.argocd.svc.cluster.local (`<서비스>.<네임스페이스>.svc.cluster.local`). 해석이 안 되면 ClusterIP로 직접 접속 |

결정 이유:

- 컨테이너 안에서 `127.0.0.1`은 컨테이너 자신이라, 기본 kubeconfig(`https://127.0.0.1:26443`)로는 Jenkins가 클러스터에 접속할 수 없다.
- `k8s.orb.local`은 컨테이너에서 접속되고 API 서버 인증서 SAN에 들어 있어 TLS 검증을 그대로 통과한다. `insecure-skip-tls-verify`가 필요 없다.
- "Use domain in kubeconfig"를 켜면 Mac과 Jenkins 컨테이너가 같은 `~/.kube/config`를 쓸 수 있다.

확인할 것:

- [x] 도메인 옵션을 켠 뒤 kubeconfig의 server 주소와 포트: `https://k8s.orb.local:26443`
- [x] OrbStack Kubernetes가 `docker build`로 만든 로컬 이미지를 registry 없이 바로 쓰는지: 사용함. `imagePullPolicy`는 `IfNotPresent`, Pod 이벤트에 `already present on machine`

## 새 머신에서 환경 재현

단계별 입력값과 명령, 겪은 오류는 [SETUP-GUIDE.md](https://github.com/myunghoonju/cicd-practice-lab/blob/main/SETUP-GUIDE.md)에 있다 (섹션 2~4, staging 승인 배포까지).

1. OrbStack 설치 → Settings > Kubernetes > Enable Kubernetes cluster, Use domain in kubeconfig 켜기
2. `kubectl config use-context orbstack`, `kubectl get nodes`로 Ready 확인
3. `git clone https://github.com/myunghoonju/cicd-practice-lab.git`
4. `cd infra && bash setup-mac.sh` (`.env`의 `KUBE_CONFIG_PATH`는 스크립트가 다시 만든다)
5. `bash argocd/install-argocd.sh`, 섹션 7 이후면 `bash argocd/install-argo-rollouts.sh`
6. 직접 다시 만들어야 하는 것 (값은 기록하지 않음)
   - GitHub PAT: Fine-grained면 두 저장소 선택 + Contents Read and write, Classic이면 `repo` 스코프. 토큰 하나로 Jenkins와 ArgoCD 모두 사용
   - Jenkins Credentials: `gitops-repo-cred` (GitHub 사용자명 + PAT), `kubeconfig-orbstack` (kubeconfig 파일). Pipeline SCM(`product-service`)에도 같은 사용자명 + PAT 필요
   - 저장소가 private이므로 ArgoCD Settings > Repositories에 `product-service-manifests` 등록 필수
   - ArgoCD admin 비밀번호를 UI에서 admin123!로 변경
7. 이 문서의 "현재 상태 / 다음 할 일"에서 이어서 진행

## 이어서 진행하는 방법 (다른 머신, 다른 에이전트)

기준은 Git에 push된 Markdown 두 개다. 이 문서(진행 상태와 계획)와 `cicd-practice-lab/AGENTS.md`(에이전트 규칙). Claude 메모리 같은 로컬 기록은 다른 머신에서 보이지 않는다.

1. 두 저장소를 같은 상위 폴더(예: `~/apps/`)에 clone하거나, 이미 있으면 `git pull`
   - `https://github.com/myunghoonju/MyungHoon_Ju.git`
   - `https://github.com/myunghoonju/cicd-practice-lab.git`
2. 새 머신이면 위 "새 머신에서 환경 재현"을 먼저 진행
   - 같은 머신에서 다시 시작할 때는 OrbStack만 켜면 된다. Jenkins 컨테이너(`jenkins-k8s-lab`)는 `restart: unless-stopped`라 자동으로 시작되고, 직접 멈췄다면 OrbStack 앱에서 시작하거나 `docker start jenkins-k8s-lab`. 이미지에서 새로 실행하면 포트, 볼륨, 마운트가 빠지므로 안 된다. `docker compose up -d`는 compose 설정을 바꿨거나 컨테이너를 지웠을 때만, `--build`는 Dockerfile이나 plugins.txt를 바꿨을 때만 쓴다. `setup-mac.sh`는 `down -v`로 Jenkins 데이터를 지우므로 다시 실행하지 않는다
3. `cicd-practice-lab` 폴더에서 에이전트를 열고 첫 메시지로 요청한다 (Claude Code는 `CLAUDE.md`를 통해 `AGENTS.md`를 읽는다. 웹 기반 에이전트는 GitHub URL로 읽게 한다)

   ```
   AGENTS.md를 읽고, 거기 적힌 plan.md의 "현재 상태 / 다음 할 일"을 확인해서
   다음 실습 가이드를 정리해줘. 실습 명령은 내가 직접 실행한다.
   ```

4. 실습이 끝나면 에이전트가 이 문서의 반영안(현재 상태, 체크리스트)을 보여 주고, 승인받은 뒤 수정한다
5. 커밋과 push는 사용자가 직접 한다. 다음 머신에서는 시작 전에 `git pull`

## 섹션 1: CI/CD와 GitOps (7강, 53분)

목표는 Push 배포와 Pull 배포의 차이, GitOps 원칙을 설명할 수 있게 되는 것이다.

- [ ] 강의 1~7 수강 (로드맵, CI/CD 유스케이스, Kubernetes 도입 전후, Push vs Pull, CI/CD와 GitOps, 성숙도 자가진단)
- [ ] GitOps 성숙도 자가진단을 현재 회사/프로젝트 기준으로 해보고 결과 메모

**완료 기준**

- [ ] Push 배포와 Pull 배포의 차이를 장단점과 함께 1분 안에 설명할 수 있다

## 섹션 2: 실습 환경 구축 (10강, 45분)

목표는 Jenkins와 ArgoCD가 같은 OrbStack 클러스터를 바라보게 만드는 것이다. Windows 실습(2-4, 2-5)은 건너뛴다.

- [ ] [실습 2-1] 사전 SW 점검 (OrbStack, kubectl, git, JDK)
- [x] OrbStack "Use domain in kubeconfig" 켜기
- [x] 저장소의 `docker-desktop` 컨텍스트를 `orbstack`으로 변경, `docker-compose.yml`의 `extra_hosts` 정리
- [x] [실습 2-2] `infra/setup-mac.sh`로 Jenkins 기동, http://localhost:8080 접속
- [x] `bash infra/verify.sh`로 Jenkins 컨테이너 안에서 `kubectl cluster-info` 성공 확인
- [x] [실습 2-3] `infra/argocd/install-argocd.sh`로 ArgoCD 설치, https://argocd-server.argocd.svc.cluster.local 접속 (port-forward 불필요)
- [x] ArgoCD admin 비밀번호를 admin123!로 변경
- [x] [실습 2-6] GitHub에 `product-service`, `product-service-manifests` 저장소 생성 (private)

**완료 기준**

- [x] Jenkins UI, ArgoCD UI 모두 로그인 가능
- [x] Jenkins 컨테이너와 Mac 양쪽에서 같은 클러스터의 노드가 보인다

## 섹션 3: 실습 예제 서비스 준비 (9강, 55분)

- [ ] 예제 서비스(상품 목록 API) 구조 파악
- [x] [실습 3-1] `product-service` Docker 이미지 빌드
- [ ] Deployment/Service 매니페스트와 Kustomize base/overlays(dev, staging, production) 구조 이해
- [ ] `kustomize build overlays/dev` 결과 확인
- [x] `<내계정>` 치환 (README의 sed 명령)
- [x] [실습 3-2] 두 저장소에 초기 커밋, push

**완료 기준**

- [ ] 앱 저장소와 매니페스트 저장소를 왜 나누는지 설명할 수 있다

## 섹션 4: Jenkins로 Push 기반 CI/CD (16강, 1시간 45분)

- [x] Pipeline Job 생성, `product-service`를 SCM으로 연결
- [x] Jenkins Credentials 등록 (`gitops-repo-cred`, kubeconfig)
- [ ] Build → Test → Docker Build → Approval → Deploy 단계 이해
- [x] `TARGET_ENV=dev` 배포 후 `product-service-dev` 네임스페이스에서 Pod 확인
- [x] RBAC: `dev1`은 승인 불가, `release-mgr`로 staging 승인
- [x] (선택) Slack 알림

**완료 기준**

- [x] dev, staging에 Jenkins Push 배포 성공
- [ ] Push 방식의 한계(클러스터 자격증명이 CI에 있음, drift 감지 불가)를 설명할 수 있다

## 섹션 5: ArgoCD로 Pull 기반 CD (17강, 2시간 3분)

- [ ] `argocd/projects/product-service-project.yaml` 적용 (AppProject)
- [ ] `section5-exploratory/product-service-dev-app.yaml`로 Application 생성, Sync/Health 상태 확인
- [ ] 클러스터에서 직접 수정해 drift 만들고 self-heal 확인
- [ ] App of Apps: `section5-exploratory/apps/root-app.yaml`
- [ ] ApplicationSet: `section5-exploratory/appset-product-service.yaml` (dev, staging만 대상)
- [ ] 실습 후 이전 Application 정리 (ApplicationSet 이름 충돌 방지)

**완료 기준**

- [ ] Application, App of Apps, ApplicationSet의 차이와 쓰임새를 설명할 수 있다

## 섹션 6: 하이브리드 파이프라인 (8강, 1시간 18분)

- [ ] `overlays/prod` 내용 작성 (폴더와 Jenkinsfile의 환경 이름은 강의의 `production` 대신 `prod`를 쓴다)
- [ ] Jenkinsfile의 `Update GitOps Repo (production - Pull)` 스테이지 주석 해제
- [ ] `argocd/product-service-prod-app.yaml` 적용 (production은 수동 Sync)
- [ ] `TARGET_ENV=production` 실행 → 매니페스트 저장소에 이미지 태그 커밋 → ArgoCD에서 수동 Sync

**완료 기준**

- [ ] "dev/staging은 Push, production은 Pull + 수동 승인" 구조를 그림으로 설명할 수 있다

## 섹션 7: Progressive Delivery (11강, 1시간 17분)

- [ ] `infra/argocd/install-argo-rollouts.sh`로 Argo Rollouts 설치, kubectl 플러그인 설치
- [ ] `overlays/production/rollout.yaml`의 Canary 단계 이해
- [ ] `kustomizeconfig.yaml`이 없으면 Rollout 이미지 태그가 안 바뀌는 함정 확인 (TROUBLESHOOTING 3번)
- [ ] `kubectl argo rollouts get rollout ... --watch`로 단계 진행 관찰, `promote`, `abort` 실습

**완료 기준**

- [ ] Canary와 Blue/Green의 차이, Rollout이 Paused 상태가 되는 이유를 설명할 수 있다

## 섹션 8: 운영 고려사항과 트러블슈팅 (7강, 55분)

- [ ] 저장소 `TROUBLESHOOTING.md` 1~9번 읽기
- [ ] OrbStack 환경에서 새로 만난 문제를 날짜별 기록에 정리

## 섹션 9: 종합 실습 (7강, 42분)

- [ ] 캡스톤 시나리오: 코드 변경 → Jenkins CI → dev/staging Push → production GitOps 커밋 → ArgoCD Sync → Canary

**완료 기준**

- [ ] 처음부터 끝까지 막힘 없이 한 번에 재현

## 섹션 10: 마무리 (2강, 3분)

- [ ] 전체 내용을 면접용으로 정리: GitOps 도입 이유, Push/Pull 하이브리드 구조, Canary 배포를 각각 1분 분량으로 말해보기

## 확장: ECR push + ArgoCD 배포 (섹션 1~10 모두 완료 후)

- [ ] AWS: ECR private 리포지토리 `product-service`, push 권한만 가진 IAM 사용자 액세스 키
- [ ] Jenkins 이미지(`infra/Dockerfile`)에 AWS CLI v2(aarch64) 추가, 액세스 키를 Jenkins Credential로 등록
- [ ] Jenkinsfile: ECR 로그인·tag·push, `kustomize edit set image product-service=<ECR 주소>/product-service:<빌드번호>`
- [ ] 클러스터 pull 인증: 네임스페이스마다 `ecr-pull` Secret, Deployment에 `imagePullSecrets`. 토큰이 12시간 뒤 만료되므로 갱신 방법(실습 전 수동 / CronJob / ECR Public) 정하기
- [ ] 확인: 새 빌드 배포 후 Pod 이벤트에서 ECR 주소로 pull한 기록 보기

## 개념 정리

- **kubectl**: Kubernetes API Server에 REST 요청을 보내는 CLI. `~/.kube/config`의 current-context가 가리키는 클러스터로 요청한다. Mac의 아무 터미널(IntelliJ 터미널 포함)에서 실행한다.
- **kubelet**: 각 노드에서 도는 에이전트. API Server가 할당한 Pod를 컨테이너 런타임으로 실행하고 상태를 보고한다.
- **Push 배포**: CI(Jenkins)가 클러스터 자격증명을 들고 직접 `kubectl apply`.
- **Pull 배포 (GitOps)**: 클러스터 안의 컨트롤러(ArgoCD)가 Git을 감시하고 클러스터 상태를 Git에 맞춘다. CI는 Git에 커밋만 한다.
- **OrbStack Kubernetes 설정**
  - Expose services to LAN: 끄면 NodePort, LoadBalancer, API가 이 Mac에서만 접속됨
  - Use domain in kubeconfig: kubeconfig 주소를 `k8s.orb.local`로 바꿔 컨테이너 안에서도 같은 kubeconfig를 쓰게 함
  - Additional certificate names: API 서버 인증서에 추가할 SAN (원격 IP나 도메인으로 접속할 때)
  - Kubelet Configuration: `KubeletConfiguration` YAML (maxPods, eviction 등). 보통 비워 둠

## 참고 자료

- [강의 페이지](https://www.inflearn.com/course/practical-gitops-cic)
- [cicd-practice-lab 저장소](https://github.com/myunghoonju/cicd-practice-lab) (`README.md`, `TROUBLESHOOTING.md`)
- [Argo CD Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [Argo Rollouts](https://argo-rollouts.readthedocs.io/en/stable/)
- [OrbStack Kubernetes](https://docs.orbstack.dev/kubernetes/)
