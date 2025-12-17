## 개요

Deepple 프로젝트의 AWS 인프라 구성입니다.  
서울 리전(`ap-northeast-2`)에서 운영되며, 개발 환경과 운영 환경을 분리하여 안정적인 서비스 운영과 효율적인 개발 프로세스를 구축했습니다.

| 환경 | VPC | 컴퓨팅 | 배포 방식 |
| --- | --- | --- | --- |
| Development | deepple-dev-vpc | EC2 + Nginx | Blue-Green |
| Production | deepple-prod-vpc | ECS Fargate | Rolling Update |

<img alt="AWS" src="https://github.com/user-attachments/assets/b1ec9e07-a162-4a63-9d69-2a102c789843" />

&nbsp;

## 설계 원칙

1. 환경 분리: 개발과 운영 환경을 별도의 VPC로 분리했습니다. 각 VPC는 독립적인 네트워크 대역을 사용합니다.
2. 개발-운영 환경 일관성: 개발 환경을 운영 환경과 최대한 동일하게 구성하려 했습니다.
3. 비용 최적화
    - **개발 환경**: EC2 T2 인스턴스로 비용 절감 (Lambda 기반 자동화로 개발 서버 새벽 시간 자동 중지)
    - **운영 환경**: ECS Fargate로 트래픽에 따른 유연한 스케일링
4. 보안 계층화: 네트워크를 Public/Private 서브넷으로 분리하여 계층화된 보안을 적용했습니다.
    - 외부 트래픽은 ALB를 통해서만 유입
    - 애플리케이션과 데이터베이스는 Private 서브넷에 배치
    - 관리 목적의 접근은 Bastion Host를 통해서만 가능

&nbsp;

## Production 환경

### 네트워크 구성

| 구분 | 리소스 | 설명 |
| --- | --- | --- |
| VPC | deepple-prod-vpc | Production 전용 네트워크 |
| Public Subnet | 2개 (2a, 2b) | ALB, NAT Gateway, Bastion Host |
| Private Subnet | 2개 (2a, 2b) | ECS, RDS, ElastiCache |
| NAT Gateway | deepple-prod-nat | Private → 외부 아웃바운드 트래픽 |
| VPC Endpoint | deepple-prod-vpce-s3 | S3 직접 연결 (비용 절감) |

#### 왜 Multi-AZ인가?

2개의 가용영역(ap-northeast-2a, 2b)에 서브넷을 분산 배치했습니다.

- 단일 AZ 장애 시에도 서비스 연속성 보장
- ALB가 두 AZ에 걸쳐 트래픽을 분산
- 장애 발생 시 자동으로 정상 AZ로 라우팅

#### 왜 VPC Endpoint인가?

애플리케이션에서 S3 접근이 빈번하게 발생합니다.

- AWS 내부 네트워크를 통해 트래픽 전달
- NAT Gateway 데이터 처리 비용 절감
- 더 낮은 지연시간 확보

&nbsp;

### 컴퓨팅

| 구분 | 리소스 | 설명 |
| --- | --- | --- |
| ECS Cluster | deepple-prod | 컨테이너 오케스트레이션 |
| ECS Service | deepple-prod-service | Fargate 기반 서비스 |
| Bastion Host | deepple-prod-bastion (T3) | 관리용 점프 서버 |

#### 왜 ECS Fargate인가?

서버리스 컨테이너 서비스인 Fargate를 선택한 이유:

- **인프라 관리 부담 감소**: 호스트 인스턴스의 패치, 스케일링, 모니터링 불필요
- **정밀한 리소스 할당**: 태스크 단위로 CPU/메모리 지정, 실제 사용량만 과금
- **빠른 스케일링**: 새 태스크가 수십 초 내 시작, 트래픽 급증에 신속 대응

#### 왜 Bastion Host인가?

Private 서브넷 리소스에 직접 SSH 접근이 불가능합니다.

- Public 서브넷에 Bastion Host 배치
- 허용된 IP에서만 SSH 접근 가능하도록 보안 그룹 구성
- 필요시 RDS, ElastiCache 접근하여 디버깅 가능

&nbsp;

### 데이터베이스

| 구분 | 리소스 | 설명 |
| --- | --- | --- |
| RDS | deepple-prod-db | MySQL 데이터베이스 |
| ElastiCache | deepple-prod-cache | Valkey 캐시 클러스터 |

#### 왜 RDS Managed Service인가?

EC2에 직접 MySQL을 설치하는 대신 RDS를 선택했습니다.

- 자동 백업, 패치 관리, Multi-AZ 복제 지원
- 일일 자동 스냅샷으로 데이터 손실 대비
- 운영 부담을 AWS에 위임하여 개발에 집중

#### 왜 ElastiCache Valkey인가?

세션 관리와 자주 조회되는 데이터의 캐싱을 위해 Valkey를 도입했습니다.

- **Redis 완벽 호환**: 기존 Redis 클라이언트, 명령어 그대로 사용
- **비용**: Valkey는 Redis의 오픈소스 포크로, Redis와 완벽하게 호환되며 더 저렴한 비용으로 사용할 수 있습니다.
- **관리형 서비스**: 장애 감지, 자동 복구, 백업을 ElastiCache가 처리
- **성능 개선**: 데이터베이스 부하 감소, 응답 속도 향상

&nbsp;

### 로드밸런싱 및 보안

| 구분 | 리소스 | 설명 |
| --- | --- | --- |
| ALB | deepple-prod-alb | Application Load Balancer |
| Target Group | deepple-prod-tg-ip | IP 타입 (Fargate용) |
| ACM | deepple-ssl | SSL/TLS 인증서 |
| WAF | CreatedByALB-api-atwoz-kr | 웹 애플리케이션 방화벽 |

#### 왜 ALB인가?

Layer 7 로드밸런서인 ALB를 선택한 이유:

- HTTP/HTTPS 기반의 유연한 라우팅 (경로, 호스트, 헤더 기반)
- ECS Fargate와 자연스러운 통합
- 동적으로 변경되는 태스크 IP를 자동으로 타겟 그룹에 등록/해제

#### 왜 WAF인가?

일반적인 웹 공격으로부터 애플리케이션을 보호합니다.

- SQL Injection, XSS 등 공격 방어
- AWS Managed Rules로 별도 규칙 관리 없이 기본 보안 확보

&nbsp;

### 스토리지

| S3 Bucket | 용도 |
| --- | --- |
| deepple-prod-storage | 사용자 프로필 이미지, 정적 리소스 |

&nbsp;

## Development 환경

### 구성

| 구분 | 리소스 | 설명 |
| --- | --- | --- |
| VPC | deepple-dev-vpc | Development 전용 네트워크 |
| EC2 | deepple-dev-app (T2) | 개발 서버 (Nginx + Docker) |
| RDS | atwoz-development-db | 개발용 데이터베이스 |

&nbsp;

### 아키텍처 상세

```
                    ┌─────────────────────────────────────┐
                    │         deepple-dev-app (EC2)       │
                    │                                     │
   HTTPS (443) ────▶│  ┌─────────┐      ┌─────────────┐  │
                    │   │  Nginx  │─────▶│   Docker   │  │
   HTTP (80) ──────▶│  │         │      │  Container  │  │
                    │   └─────────┘      └─────────────┘  │
                    │                                     │
                    └─────────────────────────────────────┘
```

#### 왜 EC2 + Nginx 구성인가?

개발 환경에서는 ECS 대신 EC2를 선택하되, **운영 환경과 최대한 유사한 구성**을 유지하고자 했습니다.

**EC2 선택 이유:**
- 빈번한 디버깅, 로그 확인, 설정 변경에 SSH 직접 접근이 유리
- 단일 인스턴스로 운영하여 비용 최소화
- 빠른 문제 해결과 실험 가능

**Nginx 도입 이유:**
- 운영 환경 ALB의 리버스 프록시 동작을 모방

&nbsp;

### 스토리지

| S3 Bucket | 용도 |
| --- | --- |
| api-atwoz-development | 개발 환경 이미지 저장소 |

&nbsp;

## 공통 리소스

### 컨테이너 레지스트리

| 리소스 | 설명 |
| --- | --- |
| ECR (deepple) | Docker 이미지 저장소 |

- 이미지 태그 규칙으로 환경과 버전 구분 (예: `dev-abc1234`, `prod-abc1234`)
- 같은 리전의 ECS에서 빠른 이미지 풀링
- IAM 기반 접근 제어

&nbsp;

### 시크릿 관리

| 리소스 | 설명 |
| --- | --- |
| Secrets Manager (deepple/prod) | 환경 변수, 인증 정보 관리 |

- 데이터베이스 비밀번호, API 키 등 민감 정보 저장
- ECS 태스크 정의에서 직접 시크릿 참조
- 코드에 민감 정보 하드코딩 방지

&nbsp;

### 모니터링

| 구분 | 리소스 |
| --- | --- |
| CloudWatch Logs | ECS, RDS, ElastiCache, Lambda 로그 수집 |
| CloudWatch Alarms | ECS 서비스 Auto Scaling 트리거 |

**로그 그룹:**
- `/ecs/deepple-prod` - ECS 태스크 애플리케이션 로그
- `/aws/rds/instance/deepple-prod-db/error` - RDS 에러 로그
- `/aws/elasticache/instance/deepple-prod-cache/error` - ElastiCache 에러 로그

**Auto Scaling:**
- Target Tracking Scaling 적용
- CPU 사용률 기준 `AlarmHigh` / `AlarmLow` 알람
- 부하에 따라 태스크 수 자동 조절

&nbsp;

### 자동화

| 리소스 | 설명 |
| --- | --- |
| Lambda (atwoz-resource-scheduler) | 리소스 스케줄링 자동화 |

- EventBridge 스케줄러와 연동
- 업무 시간에만 개발 서버 운영
- 불필요한 비용 발생 방지

&nbsp;

## 환경별 비교

| 항목 | Development | Production |
| --- | --- | --- |
| **목적** | 개발 및 테스트 | 실제 서비스 운영 |
| **컴퓨팅** | EC2 (T2) + Nginx | ECS Fargate |
| **리버스 프록시** | Nginx | ALB |
| **스케일링** | 수동 | Auto Scaling |
| **가용성** | Single AZ | Multi-AZ |
| **데이터베이스** | atwoz-development-db | deepple-prod-db |
| **캐시** | ElastiCache Valkey | ElastiCache Valkey |
| **WAF** | 없음 | AWS WAF |
| **배포 방식** | Blue-Green | Rolling Update |