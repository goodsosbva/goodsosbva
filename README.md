<div align="center">

# 👋 Kwon Hyeonseong (권현성)

### **Kubernetes & DevOps Engineer (CKA)**
*Building reliable infrastructure behind the screen — Beyond Frontend*

`Kubernetes` · `GitOps (Argo CD)` · `Air-gapped Ops` · `containerd / nerdctl` · `Linux` · `Python`

**CKA Certified (2026.01)** &nbsp;|&nbsp; **Email**: goodsosbva@naver.com

</div>

<br/>

> **Frontend에서 Infrastructure로 확장한 이유**  
> 화면과 API를 만들던 실무에서 출발해, 서비스가 실제로 배포되고 장애가 발생하는 컨테이너 런타임·레지스트리·GitOps 파이프라인까지 직접 추적하고 복구하며 인프라 영역으로 확장했습니다.  
> *"당장 동작하게 만드는 선에서 멈추지 않고, 원인을 끝까지 추적해 재현 가능한 문서와 자동화로 남깁니다."*

<br/>

## 🛠️ Operations & Troubleshooting Cases

### 1. 폐쇄망 Kubernetes 이미지 패치
- **상황**: 외부망이 차단된 폐쇄망 클러스터에 `pipeline-api`, `react-app` 신규 이미지 반영 필요
- **조치**: SFTP로 tar 반입 → `nerdctl` 로드 및 원본 Harbor 태그 확인 → Nexus Push(`:50000`)와 Pod Pull(`:55000`) 경로를 분리해 등록 → `kubectl set image` 롤링 업데이트
- **검증 및 개선**: 변경 전 Deployment YAML 백업, `kubectl rollout status`·이미지 태그·Pod 로그 정상 확인 → 수동 패치의 GitOps Drift 리스크 해소를 위해 digest 고정 및 자동화 CLI로 고도화 진행 중

### 2. GitOps 배포 복구 (현장 장애 조치)
- **상황**: Argo CD 동기화 중단 및 신규 Pod `ImagePullBackOff (401 Unauthorized)` 발생
- **조치**: Argo CD–GitLab 저장소 인증 갱신 → `kubectl describe`·`imagePullSecrets` 점검으로 실패 범위를 워커 노드로 특정 → `/etc/containerd/config.toml` Harbor 인증 갱신 및 `containerd` 재시작
- **검증 및 개선**: `dev`/`stg` 환경 신규 Pod 이미지 Pull 및 GitOps 배포 정상화 → 노드 평문 인증·재시작 리스크 해소를 위한 `imagePullSecrets` 기반 구조 개선안 정리 중

### 3. 보안 패치 대응 설계 (변경안 설계)
- **상황**: Java와 NGINX 보안 점검 요청이 함께 들어왔으나 실제 변경 대상이 Jenkins·SonarQube(플랫폼 JVM), Java 애플리케이션(기반 이미지), React 서비스(Node 빌드/NGINX 서비스 단계) 등 여러 실행 위치에 분산되어 있어 한 설정만 수정하면 누락 대상이 발생할 수 있었음
- **조치**: 실행 단위로 변경 위치를 세 갈래로 분류 — Jenkins·SonarQube JVM 옵션은 Helm 값으로 관리하고 에이전트는 JVM 옵션·환경변수 확인 후 재연결 점검 순서를 정리, Java 앱은 Jib 기반 이미지 점검·재빌드, React 서비스는 Node 빌드 이미지와 NGINX 서비스 이미지를 별도 대상으로 변경안 구성
- **검증 및 개선**: 설정 변경과 실제 프로세스 반영을 분리해 Jenkins → SonarQube 순 롤아웃·로그인·빌드 동작 및 Java 프로세스 옵션 조회, 이미지 태그 대조·새 컨테이너 적용 확인 절차 설계 완료 (전체 배포 완료가 아닌 설계 범위이며, Jenkins JVM 옵션 적용 과정은 별도 기록)

<br/>

## 🧩 Core Tech Stack

<table>
  <tr>
    <th align="left" width="220">Category</th>
    <th align="left">Technologies</th>
  </tr>
  <tr>
    <td><strong>☸️ Container & Orchestration</strong></td>
    <td><code>Kubernetes</code> <code>Docker</code> <code>containerd</code> <code>nerdctl</code></td>
  </tr>
  <tr>
    <td><strong>🔁 GitOps & Registry</strong></td>
    <td><code>Argo CD</code> <code>GitLab</code> <code>GitHub Actions</code> <code>Harbor</code> <code>Nexus</code></td>
  </tr>
  <tr>
    <td><strong>🐧 OS & Operations</strong></td>
    <td><code>Linux</code> <code>Shell</code> <code>SFTP</code> <code>Pod & Network Troubleshooting</code></td>
  </tr>
  <tr>
    <td><strong>💻 Scripting & Application</strong></td>
    <td><code>Python</code> <code>FastAPI</code> <code>TypeScript</code> <code>React / Next.js</code> <code>Node.js</code></td>
  </tr>
</table>

<br/>

## 🏆 Certifications

| 자격증 | 취득일 | 발급기관 |
| :--- | :---: | :--- |
| **CKA (Certified Kubernetes Administrator)** | `2026.01` | The Linux Foundation |
| **SQLD** | `2025.04` | 한국데이터산업진흥원 |
| **리눅스마스터 2급** | `2023.06` | 한국정보통신진흥협회 |
| **정보처리기사** | `2021.08` | 한국산업인력공단 |

<br/>

## 🚀 Active Infrastructure Lab

- **`k8s-ops-automation`** — 폐쇄망 이미지 패치 자동화 CLI (`sha256` 검증 · digest 스냅샷 롤백 · `--dry-run`) 및 운영 포스트모템 정리 중
