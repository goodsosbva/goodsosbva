# Kwon Hyeonseong (권현성)

**Kubernetes & DevOps Engineer (CKA)**  
프론트엔드 실무에서 출발해, 애플리케이션이 올라가는 **폐쇄망 Kubernetes·GitOps·컨테이너 운영** 영역으로 확장하고 있습니다.  
화면부터 컨테이너 런타임·배포 파이프라인까지 이어지는 구간에서 **장애 원인을 끝까지 추적하고 재현 가능한 문서와 자동화로 남기는 일**에 집중합니다.

- **Certification**: CKA (Certified Kubernetes Administrator, 2026.01)
- **Contact**: goodsosbva@naver.com

## Operations & Troubleshooting Cases

| 사례 | 문제 상황 | 원인 추적 및 조치 | 검증 및 개선 방향 |
| :--- | :--- | :--- | :--- |
| **폐쇄망 K8s 이미지 패치** | 외부망 차단 환경에서 `pipeline-api`, `react-app` 신규 이미지 반영 필요 | SFTP 반입 → `nerdctl` 로드·원본 태그 확인 → Nexus Push(`:50000`) / Pod Pull(`:55000`) 경로 분리 → `kubectl set image` 롤링 업데이트 | 변경 전 YAML 백업 및 `rollout status`·로그 검증 완료 → GitOps Drift 방지를 위해 digest 고정·선언적 배포로 고도화 중 |
| **GitOps 배포 복구** | Argo CD 동기화 중단 및 신규 Pod `ImagePullBackOff (401)` 발생 | Argo CD–GitLab 저장소 인증 갱신 → `imagePullSecrets` 미사용 확인 후 워커 노드 `/etc/containerd/config.toml` Harbor 인증 갱신·재시작 | `dev`/`stg` 신규 Pod Pull·배포 정상화 → 평문·노드 재시작 리스크 해소를 위한 `imagePullSecrets` 기반 개선안 정리 중 |
| **보안 패치 대응 설계** | 운영 제약 환경 내 보안 패치 반영 필요 | *(실제 3번 사례 핵심 조치 1줄 입력)* | *(영향 범위 점검 및 검증 결과 1줄 입력)* |

## Core Stack

| 영역 | 기술 스택 |
| :--- | :--- |
| **Container & K8s** | `Kubernetes` · `Docker` · `containerd` · `nerdctl` |
| **GitOps & Registry** | `Argo CD` · `GitLab` · `GitHub Actions` · `Harbor` · `Nexus` |
| **OS & Operations** | `Linux` · `Shell` · `SFTP` · `Network & Pod Troubleshooting` |
| **Scripting & App** | `Python` · `FastAPI` · `TypeScript` · `React / Next.js` · `Node.js` |

## Certifications

- **CKA (Certified Kubernetes Administrator)** — The Linux Foundation (2026.01)
- **SQLD** (2025.04) · **리눅스마스터 2급** (2023.06) · **정보처리기사** (2021.08)
