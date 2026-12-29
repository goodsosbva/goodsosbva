<div align="center">
  <img src="./assets/hero-banner.svg" width="100%" alt="Kwon Hyeonseong - Kubernetes & DevOps Engineer" />
</div>

<br/>

> ### 🧭 Why Infrastructure & DevOps
> **우연히 맡은 인프라 업무에서, 깊이가 곧 협업의 힘이 되는 재미를 찾았습니다.**
>
> 프론트엔드 개발자로 일하던 중 우연히 인프라 업무를 맡게 되었고, 직접 문제를 파고들어 해결하는 과정이 흥미로워 **리더에게 인프라 업무를 계속 맡고 싶다고 먼저 요청**했습니다.  
> 프론트엔드에서는 기술을 깊게 파고들어도 협업 과정에서는 그 이상을 원하거나 필요로 하지 않는 경우가 많았던 반면, 인프라는 **깊게 팔수록 팀의 배포 안정성과 장애 대응, 협업 효율에 직접적인 도움이 된다**는 점이 가장 큰 매력으로 다가왔습니다.  
> 스스로 역량을 끌어올리는 재미가 팀의 성과로 이어지는 경험을 하며 *"이 영역에서 진짜 제대로 잘해보고 싶다"*는 확신이 생겼고, 현재 Kubernetes·GitOps 중심의 인프라 엔지니어로 전문성을 확장하고 있습니다.

<br/>

<div align="center">
  <img src="./assets/ops-dashboard.svg" width="100%" alt="Operations & Troubleshooting Dashboard" />
</div>

<details>
<summary><strong>🔍 운영·트러블슈팅 사례 상세 보기 (클릭하여 펼치기)</strong></summary>

<br/>

- **Case 01 · 폐쇄망 Kubernetes 이미지 패치 (`SFTP`, `nerdctl`, `Nexus`, `kubectl`)**  
  외부망이 차단된 환경에서 `pipeline-api`, `react-app` 신규 이미지를 반영하기 위해 SFTP로 tar를 반입하고, `nerdctl`로 로드·원본 Harbor 태그를 확인한 뒤 작업 노드 Push 포트(`:50000`)와 Pod Pull 포트(`:55000`)를 분리해 Nexus에 등록했습니다. 변경 전 Deployment YAML을 백업한 뒤 `kubectl set image` 롤링 업데이트를 수행하고, `rollout status`·이미지 태그·Pod 로그까지 검증했습니다.
- **Case 02 · GitOps 배포 복구 (`Argo CD`, `GitLab`, `Harbor`, `containerd`)**  
  GitLab 비밀번호 변경 미반영으로 중단된 Argo CD 저장소 연결을 복구한 뒤, 이어서 발생한 신규 Pod `ImagePullBackOff (401 Unauthorized)`를 `kubectl describe`와 `imagePullSecrets` 점검으로 워커 노드 인증 단계로 좁혔습니다. `/etc/containerd/config.toml`의 Harbor 인증 정보를 갱신하고 `containerd`를 재시작해 `dev`/`stg` 배포를 정상화했습니다.
- **Case 03 · 보안 패치 대응 설계 (`Helm`, `Jenkins`, `SonarQube`, `Jib`, `NGINX`)**  
  Java·NGINX 보안 점검 요청의 변경 대상이 플랫폼 JVM(Jenkins·SonarQube), Java 앱, React 서비스(Node 빌드·NGINX 서빙)로 분산되어 누락 위험이 있었습니다. 실행 단위를 3갈래로 분류하고 Helm JVM 옵션 관리, Jib 기반 이미지 재빌드, Node/NGINX 이미지 분리 및 단계별 롤아웃·옵션 조회 검증 절차를 설계했습니다.

</details>

<br/>

<div align="center">
  <img src="./assets/stack-matrix.svg" width="100%" alt="Core Tech Stack Matrix" />
</div>

<br/>

## 🚀 Active Infrastructure Lab

- **`k8s-ops-automation`** (`goodsosbva/k8s-ops-automation`) — 폐쇄망 Kubernetes 이미지 패치 자동화 CLI (`sha256` 검증 · digest 스냅샷 롤백 · `--dry-run` · JSON 감사 로그) 및 기존 사례의 선언적 운영 개선 포스트모템
