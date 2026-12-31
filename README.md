# seokpan-hybrid-gitops

**「石나가는 판단(SeokPan)」 2차 프로젝트에서 실시간 투표형 오목 서비스의 배포 설정과 Argo CD 동기화 대상을 관리한 저장소입니다.**

[1차 프로젝트](https://github.com/seokpan/seokpan-gitops)에서는 온프레미스 Kubernetes에 서비스를 배포했습니다. 2차에서는 Kustomize로 공통 설정을 공유하면서 **OpenShift Container Platform 사전 검증 환경(OCP Lab), AWS의 관리형 OpenShift 환경(ROSA Cloud), 온프레미스 복구 환경(Recovery)**에 맞춰 이미지 저장소와 접속 경로를 나눴습니다.

[전체 아키텍처](https://github.com/seokpan/seokpan-hybrid-docs#architecture) · [ROSA 배포와 게임 시험](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md) · [복구 환경의 Valkey 시험](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/evidence/B06-VALKEY-01/b06-valkey-20261016-01/summary.md)

## 배포 흐름

![Jenkins 이미지 검증과 환경별 GitOps PR, Kustomize 공통 설정과 세 환경의 차이, ROSA 배포 및 복구 시험 범위](seokpan-hybrid-gitops.svg)

[구성도 확대](seokpan-hybrid-gitops.svg) · [이미지 빌드와 검사](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/evidence/T21/jenkins-build-scan-smoke-20261014-01/summary.md) · [환경별 PR 생성 기록](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/evidence/T21/jenkins-promotion-write-20261014-01/summary.md)

1. **이미지 검증** — Jenkins 빌드 #11에서 프론트엔드와 백엔드 이미지를 빌드하고 스캔했습니다. 두 컨테이너에서 `/health/live`가 HTTP 200을 반환하는지 확인하고 Harbor와 Amazon ECR에 저장한 최종 이미지의 다이제스트가 서로 일치하는지 확인했습니다.
2. **배포 버전 확정** — 빌드 #13에서는 앞서 검증한 이미지를 재사용해 [Recovery PR #48](https://github.com/seokpan/seokpan-hybrid-gitops/pull/48)과 [Cloud PR #49](https://github.com/seokpan/seokpan-hybrid-gitops/pull/49)를 생성했습니다. 두 PR은 정태훈의 검토와 승인을 거쳐 병합됐습니다.
3. **환경별 기동** — ROSA에서는 지정한 Git 커밋에 실제 실행 설정을 더한 뒤 Argo CD에서 동기화했습니다. 온프레미스에서는 장애에 대비해 배포 파일을 미리 생성하고 보관하도록 설계했으며, 복구 환경에서 Valkey를 단독 기동했습니다.

> **[Cloud](apps/overlays/cloud/README.md)와 [Recovery](apps/README.md)의 기본 앱 복제본 수는 0입니다.** 이미지 버전이 정해져도 DB 연결 정보, 인증서, 배포 대상이 준비되기 전에는 앱이 실행되지 않도록 했습니다. ROSA 시험에서는 [별도 기동 절차](https://github.com/seokpan/seokpan-hybrid-infra/blob/main/tools/cloud-launch/README.md)를 거쳐 프론트엔드와 백엔드를 각각 3개씩 실행했습니다. 시험 종료 후 [ROSA 클러스터와 모니터링 스냅샷 4개를 삭제했습니다.](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_ROSA_FINAL_CLOSEOUT_20261021.md)

## 저장소 구조

| 경로 | 관리하는 내용 |
| --- | --- |
| [apps/base](apps/base/) | 공통 Deployment와 Service, 백엔드 ConfigMap |
| [apps/overlays](apps/overlays/) | 환경별 이미지, 복제본 수, 접속 경로와 실행 설정 |
| [clusters](clusters/) | Argo CD의 배포 대상과 허용 범위를 정하는 Application, AppProject 및 초기 등록 도구 |
| [platform](platform/) | ROSA 배포 권한, 모니터링, Lab 네임스페이스 설정 |
| [releases](releases/) | 환경별 앱 커밋과 프론트엔드 및 백엔드 이미지 다이제스트 |
| [operations](operations/) | 데이터베이스 마이그레이션 Job과 복구용 배포 파일 생성 설정 |
| [handoff](handoff/) | Lab 최초 배포 절차와 복구에 필요한 인증 정보 인계 기준 |
| [tools](tools/) | 배포 파일 생성, 릴리스 일치 여부와 환경별 설정 검사 |

## 핵심 기술과 관리 영역

### 환경별 배포 설정과 시험 결과

| 환경 | 설정 | 실제 확인한 범위 |
| --- | --- | --- |
| [OCP Lab](apps/overlays/lab/) | 내부 이미지 레지스트리와 OpenShift Route를 사용합니다. | 프론트엔드와 백엔드를 순서대로 수동 동기화했습니다. 각각 새 Pod 1개가 준비되고 이전 Pod가 종료된 뒤 브라우저 클라이언트 3개로 게임 기능을 확인했습니다. [교체 및 기능 시험](https://github.com/seokpan/seokpan-hybrid-app/issues/4#issuecomment-6145407122) |
| [ROSA Cloud](apps/overlays/cloud/) | ECR 이미지를 사용합니다. 같은 호스트에서 화면 요청은 프론트엔드로, `/api/v1`과 `/ws/v1`은 백엔드로 전달합니다. | Argo CD에서 `Synced`와 `Healthy`를 확인했습니다. 새 테스트 DB에서 클라이언트 6개를 방 2개에 나눠 180초간 시험했습니다. 상태 조회 169건과 투표 24건이 모두 성공했습니다. [Route](apps/overlays/cloud/runtime/routes.yaml) · [실행 기록](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md) |
| [Recovery](apps/overlays/recovery/) | Harbor 이미지를 지정하고 [Gateway API 진입 경로](apps/overlays/recovery/entry.yaml)를 설계했습니다. DB 마이그레이션은 앱 기동과 분리했습니다. | Valkey 1개를 기동한 뒤 포트 포워딩으로 TLS 연결과 인증을 확인했습니다. 별도 진단 Pod에서 TCP 6379로 접속했을 때 허용 대상 6건은 모두 연결됐고 차단 대상 6건은 모두 차단됐습니다. [접근 정책](apps/overlays/recovery/networkpolicy.yaml) · [통신 시험](https://github.com/seokpan/seokpan-hybrid-gitops/issues/10#issuecomment-6213554272) |

1차 서비스의 데이터 이관과 운영 전환은 시험 범위에서 제외했습니다. 복구 환경에서는 앱 전체를 기동하는 오프라인 복구 절차와 복구 시간 및 데이터 손실 목표(RTO·RPO) 달성 여부를 검증하지 못했습니다. [최종 시험 범위](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_FINAL_SCOPE_DISPOSITION_20261021.md)

### 모니터링

[ServiceMonitor](platform/rosa-monitoring/app/servicemonitor-backend.yaml)로 백엔드의 `/metrics`를 30초마다 수집하도록 설정했습니다. [NetworkPolicy](platform/rosa-monitoring/app/networkpolicy-uwm-to-backend.yaml)에는 OpenShift 사용자 워크로드 모니터링의 Prometheus가 백엔드 TCP 8000 포트에 접근할 수 있도록 허용 규칙을 추가했습니다.

가용성, 컨테이너 재시작, HTTP 5xx 비율에 대한 [알림 규칙 3개](platform/rosa-monitoring/app/prometheusrule-availability.yaml)를 로드했습니다. 이후 앱을 기동하고 백엔드 대상 3개에서 모두 `up=1`을 확인했습니다. 실제 장애 발생 시 알림 전달 여부는 검증하지 못했습니다. [규칙 적용](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/evidence/T15/monitoring-gitops-sync-20261016-01/summary.md) · [앱 기동 후 확인](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md)

## 배포 문제 해결과 예방

### 지정한 호스트로 Route를 생성할 수 없었던 문제

Argo CD에 배포 대상을 등록했지만 호스트 이름을 직접 지정한 Route를 생성하는 과정에서 요청이 거부됐습니다. AppProject의 허용 범위와 클러스터에서 컨트롤러가 실제로 가진 권한을 대조해 `routes/custom-host`의 `create` 권한이 빠진 것을 확인했습니다.

기존 ClusterRole을 유지하면서 대상 네임스페이스의 Role에 규칙 한 개만 추가했습니다. 변경 후 해당 컨트롤러에 지정 호스트 생성 권한이 부여된 것을 확인했습니다.

[프로젝트와 권한 설정](clusters/cloud/bootstrap/README.md) · [보완 코드](clusters/cloud/bootstrap/route-custom-host.py) · [수정 및 실행 결과](https://github.com/seokpan/seokpan-hybrid-gitops/pull/53)

### 프론트엔드와 백엔드의 릴리스가 섞이는 문제 예방

각 환경에서 프론트엔드와 백엔드 Deployment에 같은 앱 커밋과 릴리스 ID를 기록했습니다. Cloud와 Recovery는 각각 별도의 릴리스 ID를 사용합니다. 검사 코드에서는 이 값과 두 이미지의 다이제스트를 해당 환경의 릴리스 기록과 대조합니다. 서로 다른 릴리스의 이미지를 조합하거나 Cloud에 Harbor용 이미지 주소를 넣으면 검사가 실패합니다.

2026년 10월 14일의 [Cloud 기록](releases/rel-cloud-20261014T034654Z-c2dad254cc40-55ad5f3b.json)과 [Recovery 기록](releases/rel-recovery-20261014T034648Z-c2dad254cc40-4809c8fc.json)은 이미지 버전을 추적하는 데 사용합니다. 두 파일 모두 `INCOMPLETE` 상태여서 실제 배포 결과는 별도의 실행 기록으로 확인합니다.

[Cloud 배포 정보](apps/overlays/cloud/runtime/release-source.yaml) · [릴리스 대조 테스트](tools/test_release_source_manifests.py) · [이미지 혼용 방지 테스트](tools/test_cloud_manifests.py)

### HPA와 Argo CD의 복제본 수 충돌 예방

수평 자동 확장(HPA)이 복제본 수를 변경할 때 GitOps가 고정값을 다시 적용하면 두 설정이 충돌할 수 있습니다. 현재 [자동 확장 검토용 설정](apps/overlays/cloud/activation-target/kustomization.yaml)에서는 백엔드 Deployment의 `spec.replicas`를 제거했습니다. [HPA 후보](apps/overlays/cloud/activation-target/hpa.yaml)는 3~6개, CPU 사용률 목표 60%입니다.

HPA 후보를 [검사 함수](tools/render_release.py)에 넣으면 CPU 요청량이나 DB 연결 풀 설정이 빠진 경우를 찾아냅니다. HPA의 최소 복제본 수가 [PodDisruptionBudget](apps/overlays/cloud/activation-target/pdb.yaml)의 최소 가용 수인 2개 이하일 때도 검사를 통과할 수 없습니다.

기본 Cloud 설정에는 이 HPA를 포함하지 않았습니다. 실제 부하 시험에서는 임시 HPA를 사용했습니다. [시험 도구](https://github.com/seokpan/seokpan-hybrid-infra/blob/main/tools/hpa-load/common.py)는 Argo CD가 백엔드의 `/spec/replicas` 변경을 되돌리지 않도록 이 필드만 동기화 예외로 설정합니다.

부하 구간의 관측 표본 70개에서 백엔드 복제본은 최대 6개였습니다. 가상 사용자 200명 구간은 로비 조회 200건 중 16건의 응답을 확인하지 못해 약 2.2초 만에 중단했습니다. 이 구간에는 복제본 수 표본이 없으며 전체 확장과 축소 과정도 확인하지 못했습니다.

[설정 변경 PR](https://github.com/seokpan/seokpan-hybrid-gitops/pull/67) · [실제 시험 절차](https://github.com/seokpan/seokpan-hybrid-infra/blob/main/docs/HPA_AND_CUTOVER_RUN.md) · [측정 결과와 한계](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/HPA_ATTEMPT04_VERIFIED_RESULTS_20261021.md)

## 작업 방법

설정 변경은 브랜치에서 검증한 뒤 PR로 검토하고 병합합니다. 실제 비밀번호, 토큰과 인증서 개인 키는 Git 외부에서 관리합니다. 초기 설계 문서에 남은 입력 대기 표시는 작성 당시의 상태입니다. 최종 수행 범위는 [종료 기록](https://github.com/seokpan/seokpan-hybrid-docs/pull/140)을 참고하세요.

[GitHub Actions](.github/workflows/gitops-static-validation.yml)에서 사용한 버전은 Kustomize v5.7.1, Python 3.12, PyYAML 6.0.2입니다. 도구를 준비한 뒤 저장소 최상위에서 환경별 배포 설정을 미리 보고 테스트할 수 있습니다.

```bash
make preview ENVIRONMENT=lab
make preview ENVIRONMENT=cloud
make preview ENVIRONMENT=recovery
make test
```

`make preview`는 Kustomize로 생성한 YAML을 출력합니다. 미확정 입력값이 남아 있을 수 있으므로 출력물을 그대로 클러스터에 적용하지 않습니다. [Makefile](Makefile) · [배포 전 검사 코드](tools/render_release.py)

<details>
<summary>Lab 최초 배포와 ROSA 시험에 사용한 설정</summary>

- **Lab** — 기존 OpenShift GitOps 컨트롤러에 배포 범위를 제한한 AppProject와 Application을 등록하는 경로를 선택했습니다. 기존 프로젝트를 재사용하거나 네임스페이스를 새로 만드는 절차는 별도로 구분했습니다. [최초 등록 절차](handoff/OCP_PATH_A_REGISTRATION.md)에서는 앱 복제본을 0으로 두고 입력값을 확인한 뒤 수동으로 동기화합니다. 자동 삭제(Prune)는 보류하고 DB 마이그레이션 Job은 별도로 관리합니다. [등록 경로 비교](clusters/ocp-lab/README.md) · [최초 배포와 인계](handoff/OCP_FIRST_DEPLOYMENT.md) · [중지 상태의 Job](operations/ocp-lab/migration/job.yaml)
- **Cloud** — Infra의 [기동 도구](https://github.com/seokpan/seokpan-hybrid-infra/blob/main/tools/cloud-launch/cloud_launch.py)는 GitOps 커밋 [c75a4b5](https://github.com/seokpan/seokpan-hybrid-gitops/blob/c75a4b5e3b3b9bae4ea7d8a431962cb9ca7308d7/apps/overlays/cloud/activation-target/kustomization.yaml)를 고정하고 Argo CD Application에 환경별 설정을 추가합니다. 이 커밋의 최종 단계는 프론트엔드와 백엔드 각 3개로 고정돼 있습니다. 이후 추가한 HPA 검토용 설정과 구분해 확인할 수 있습니다.
- **모니터링** — [별도 Application](platform/rosa-monitoring/project/application.yaml)으로 [모니터링 설정](platform/rosa-monitoring/app/)을 동기화했습니다. 모니터링은 앱과 별도로 [커밋 16fd14c](https://github.com/seokpan/seokpan-hybrid-gitops/blob/16fd14cd1c085a8314a5e2e18b89e2cd3b051626/platform/rosa-monitoring/app/kustomization.yaml)에 고정했습니다.

</details>

<details>
<summary>온프레미스 복구를 위해 준비한 배포 파일과 실행 조건</summary>

- 오프라인 복구를 위해 미리 생성한 매니페스트를 보관하고 Infra의 Ansible로 적용하도록 설계했습니다. [복구 자료 목록](handoff/recovery/README.md) · [검사 도구](tools/check_recovery_bundle.py)
- [복구 파일 분리 도구](tools/split_recovery_render.py)는 앱, DB 마이그레이션 Job, Job 전용 NetworkPolicy를 분리합니다. [마이그레이션 Job](operations/recovery/migration/job.yaml)은 `suspend: true`로 실행을 보류합니다.
- [recovery-run](apps/overlays/recovery-run/)은 기존 Valkey 1개를 유지하기 위한 설정입니다. [recovery-full-run](apps/overlays/recovery-full-run/)도 프론트엔드와 백엔드의 복제본 수는 0으로 유지합니다. [전체 적용 전 확인 사항](operations/recovery/README.md)

</details>

## 저장소 간 관계

Terraform은 AWS 자원과 ROSA 클러스터를 관리합니다. Infra에서 OpenShift GitOps Operator를 설치하고, 이 저장소에서는 클러스터 안에 배포할 리소스를 정의합니다. Lab 최초 등록 설정에는 Operator 설치 파일과 실제 Secret 값을 포함하지 않습니다.

정태훈은 [공통 앱 설정과 Lab 배포 준비](https://github.com/seokpan/seokpan-hybrid-gitops/pull/9), [ROSA 배포 권한 구성](https://github.com/seokpan/seokpan-hybrid-gitops/pull/52)과 앱 동기화를 담당했습니다. 최유준은 [모니터링 설정](https://github.com/seokpan/seokpan-hybrid-gitops/pull/55)과 [복구 환경의 Valkey 실행 권한 및 접근 정책](https://github.com/seokpan/seokpan-hybrid-gitops/pull/57)을 구현했습니다. [팀 전체 역할과 인계 기준](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/TEAM_WORK_AND_HANDOFF_GUIDE.md#role-navigation)

| 저장소 | 역할 |
| --- | --- |
| [seokpan-hybrid-app](https://github.com/seokpan/seokpan-hybrid-app) | 오목 서비스 소스, 이미지 빌드와 환경별 GitOps PR 생성 |
| [seokpan-hybrid-infra](https://github.com/seokpan/seokpan-hybrid-infra) | AWS와 ROSA 구축, GitOps Operator 설치, 앱 기동과 부하 시험 도구 |
| [seokpan-hybrid-gitops](https://github.com/seokpan/seokpan-hybrid-gitops) | 환경별 배포 설정, 이미지 버전, 접근 권한과 모니터링 설정 |
| [seokpan-hybrid-docs](https://github.com/seokpan/seokpan-hybrid-docs) | 아키텍처, 설계 결정, 시험 결과와 종료 기록 |

[1차 GitOps](https://github.com/seokpan/seokpan-gitops) · [2차 상세 설계](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/design/03_DETAILED_DESIGN.md) · [ROSA 종료 기록](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_ROSA_FINAL_CLOSEOUT_20261021.md)
