● # CI/CD 파이프라인

  ## 개요

  이 프로젝트는 GitHub Actions를 사용하여 CI/CD 파이프라인을 구성합니다.

  | 환경 | 트리거 | 배포 방식 | 인프라 |
  |------|--------|-----------|--------|
  | Development | 자동 (develop push) | Blue-Green | EC2 |
  | Production | 수동 (workflow_dispatch) | Rolling Update | ECS |

  ---

  ## 워크플로우 구조

  ┌─────────────────────────────────────────────────────────────┐
  │                         CI                                   │
  │  PR/Push → 테스트 → 결과 코멘트                              │
  └─────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┴───────────────┐
                ↓                               ↓
  ┌─────────────────────────┐     ┌─────────────────────────────┐
  │      CD-dev (자동)       │     │      CD-prod (수동)          │
  │                         │     │                             │
  │ develop push            │     │ workflow_dispatch           │
  │ → CI 성공 후            │     │ → 원하는 시점에 실행         │
  │ → 이미지 빌드           │     │ → 이미지 빌드               │
  │ → EC2 Blue-Green 배포   │     │ → ECS Rolling 배포          │
  └─────────────────────────┘     └─────────────────────────────┘

  ---

  ## CI (Continuous Integration)

  ### 트리거

  - `pull_request`: develop, main 브랜치 대상 PR
  - `push`: develop, main 브랜치에 직접 push

  ### 실행 내용

  1. **Gradle Wrapper 검증** - 공급망 공격 방지
  2. **테스트 실행** - `./gradlew test`
  3. **테스트 결과 PR 코멘트** - PR인 경우 결과를 코멘트로 표시
  4. **테스트 리포트 업로드** - 실패 시 리포트를 artifact로 저장
  5. **의존성 그래프 제출** - main 브랜치 PR인 경우 (Dependabot 연동)

  ### paths-ignore

  다음 파일 변경 시 CI가 실행되지 않습니다:
  - `**.md`
  - `docs/**`
  - `.gitignore`
  - `LICENSE`
  - `.env.example`

  ---

  ## CD - Development

  ### 트리거

  - `workflow_run`: CI 워크플로우 성공 후 자동 실행
  - 조건: `develop` 브랜치에 `push`된 경우만

  ### 실행 내용

  1. **AWS 인증** - OIDC를 통한 역할 수임
  2. **ECR 로그인**
  3. **시크릿 파일 생성** - Firebase, Apple 인증서
  4. **Docker 이미지 빌드 & 푸시**
     - 태그: `dev-{commit_sha}`, `dev-latest`
  5. **EC2 배포 (SSM)**
     - Blue-Green 배포 스크립트 실행
     - Health Check 후 nginx 전환

  ### 배포 흐름 (Blue-Green)

  1. 새 컨테이너 시작 (비활성 슬롯)
  2. Health Check (최대 100회 × 3초)
  3. nginx proxy_pass 전환
  4. 기존 컨테이너 제거

  ### 롤백

  Health Check 실패 시 자동 롤백:
  - 새 컨테이너 제거
  - 기존 컨테이너 유지 (무중단)

  ---

  ## CD - Production

  ### 트리거

  - `workflow_dispatch`: 수동 실행
  - 입력값:
    - `ref`: 배포할 커밋 SHA 또는 태그 (선택사항)

  ### 실행 방법

  1. GitHub → **Actions** 탭
  2. **CD - Production** 워크플로우 선택
  3. **Run workflow** 버튼 클릭
  4. 브랜치 선택 (기본: main)
  5. ref 입력 (선택사항)
     - 비워두면: 선택한 브랜치의 최신 커밋
     - 커밋 SHA 입력: 특정 커밋 배포
     - 태그 입력: 특정 태그 배포
  6. **Run workflow** 실행

  ### 실행 내용

  1. **AWS 인증** - OIDC를 통한 역할 수임
  2. **ECR 로그인**
  3. **시크릿 파일 생성** - Firebase, Apple 인증서
  4. **Docker 이미지 빌드 & 푸시**
     - 태그: `prod-{commit_sha}`, `prod-latest`
  5. **ECS 배포**
     - 현재 Task Definition 다운로드
     - 이미지 태그 업데이트
     - 새 Task Definition 등록 & 서비스 업데이트
     - `wait-for-service-stability`: 배포 완료까지 대기

  ### 롤백

  ECS에서 자동 롤백:
  - 새 Task가 unhealthy면 이전 Task 유지
  - 수동 롤백: 이전 커밋 SHA로 다시 배포

  ---

  ## 환경 변수 설정

  ### GitHub Environments

  | Environment | 용도 |
  |-------------|------|
  | `development` | 개발 서버 배포 |
  | `production` | 운영 서버 배포 |

  ### Secrets (Environment별)

  | 이름 | 설명 |
  |------|------|
  | `AWS_ROLE_ARN` | AWS OIDC 역할 ARN |
  | `EC2_INSTANCE_ID` | EC2 인스턴스 ID (dev만) |
  | `ENV` | .env 파일 내용 |
  | `FIREBASE_JSON` | Firebase 서비스 계정 (base64) |

  ### Secrets (Repository 공통)

  | 이름 | 설명 |
  |------|------|
  | `APPLE_ROOT_CA_G2` | Apple 인증서 (base64) |
  | `APPLE_ROOT_CA_G3` | Apple 인증서 (base64) |

  ### Variables (Environment별)

  | 이름 | 예시 (dev) | 예시 (prod) |
  |------|------------|-------------|
  | `AWS_REGION` | ap-northeast-2 | ap-northeast-2 |
  | `ECR_REPOSITORY` | deepple | deepple |
  | `CONTAINER_NAME` | deepple-api | deepple-api |
  | `BLUE_PORT` | 8081 | - |
  | `GREEN_PORT` | 8082 | - |
  | `HEALTH_CHECK_MAX_RETRIES` | 100 | - |
  | `HEALTH_CHECK_INTERVAL` | 3 | - |
  | `ECS_CLUSTER` | - | deepple-prod |
  | `ECS_SERVICE` | - | deepple-prod-service-xxx |

  ---

  ## Docker 이미지

  ### 빌드 방식

  Multi-stage 빌드:
  1. **Build Stage**: JDK 21로 Gradle 빌드
  2. **Runtime Stage**: JRE 21로 실행

  ### 이미지 태그 규칙

  | 환경 | 태그 형식 | 예시 |
  |------|-----------|------|
  | Development | `dev-{sha}` | `dev-abc1234` |
  | Development | `dev-latest` | 최신 개발 버전 |
  | Production | `prod-{sha}` | `prod-abc1234` |
  | Production | `prod-latest` | 최신 운영 버전 |

  ---

  ## 트러블슈팅

  ### CI 실패

  1. **테스트 실패**
     - Actions에서 테스트 결과 확인
     - 실패 시 `test-reports` artifact 다운로드

  2. **Gradle Wrapper 검증 실패**
     - `gradle/wrapper/gradle-wrapper.jar` 파일 확인
     - 공식 Gradle에서 다시 다운로드

  ### CD-dev 실패

  1. **이미지 빌드 실패**
     - Dockerfile 문법 확인
     - 시크릿 파일 경로 확인

  2. **Health Check 실패**
     - EC2에서 컨테이너 로그 확인: `docker logs deepple-api-{blue|green}`
     - 애플리케이션 시작 오류 확인

  3. **SSM 명령 실패**
     - EC2 IAM 역할에 SSM 권한 확인
     - SSM Agent 상태 확인

  ### CD-prod 실패

  1. **ECS 배포 실패**
     - ECS 콘솔에서 Task 상태 확인
     - CloudWatch Logs에서 컨테이너 로그 확인

  2. **Service Stability 실패**
     - ALB Target Group Health Check 확인
     - Task Definition의 포트/환경변수 확인
