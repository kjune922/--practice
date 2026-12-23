# Cloud-oLlama-Infra

Terraform으로 ALB, Auto Scaling EC2, RDS를 Public과 Private 서브넷에 나눠 구성하고, 그 위에 Ollama 기반 AI 챗봇(FastAPI)을 올린 개인 프로젝트입니다.

- 기간: 2026.02 ~ 2026.03
- 역할: 설계, Terraform 작성, 배포, 부하 테스트, 모니터링 (1인)
- 기술: Terraform, AWS(VPC, ALB, Auto Scaling, RDS PostgreSQL, ECR, CloudWatch, SNS, Systems Manager), Docker, Nginx, Python FastAPI, Ollama, Locust, GitHub Actions

## 만든 이유

AWS 실습 중 서버를 콘솔에서 손으로 만들고 지우다가, 정리하지 못한 자원 때문에 큰 비용이 청구된 적이 있습니다. 그래서 인프라를 코드로 만들고 `terraform destroy` 한 번으로 정리할 수 있게 하는 것부터 시작했고, 그 위에 실제로 돌아가는 서비스(AI 챗봇)를 올려 부하 테스트와 모니터링까지 해 봤습니다.

## 아키텍처

![아키텍처](./images/architecture.png)

원본 다이어그램: [`docs/architecture.drawio`](./docs/architecture.drawio) (draw.io에서 열어 수정할 수 있습니다)

### 요청 흐름

1. 사용자가 ALB 주소로 접속하면, ALB가 Private 서브넷의 EC2로 요청을 보냅니다.
2. EC2 안에서는 Nginx(80)가 받아 FastAPI(8000)로 넘기고, FastAPI가 Ollama 모델에 질문합니다.
3. 질문과 답변은 RDS PostgreSQL의 `ai_history` 테이블에 저장합니다.

### 네트워크와 보안

| 구분 | 구성 |
| --- | --- |
| VPC | 10.0.0.0/16, 가용 영역 2개(2a, 2b) |
| Public 서브넷 | 10.0.0.0/24, 10.0.1.0/24. ALB와 NAT Gateway만 둠 |
| Private 서브넷 | 10.0.2.0/24, 10.0.3.0/24. EC2(Auto Scaling)와 RDS |
| EC2 보안 그룹 | 80 포트는 ALB 보안 그룹에서 오는 요청만 허용. SSH(22)는 열지 않음 |
| RDS 보안 그룹 | 5432 포트는 EC2 보안 그룹에서 오는 요청만 허용 |
| 서버 접속 | SSH 키 없이 Session Manager로 접속. 이를 위해 ssm, ssmmessages, ec2messages, sts VPC 엔드포인트를 둠 |
| 밖으로 나가는 요청 | 패키지 설치와 모델 다운로드는 NAT Gateway를 거침 |

### Terraform 구성

```
.
├── main.tf            # provider, S3 백엔드, ECR, VPC 엔드포인트, 모듈 연결
├── oidc.tf            # GitHub Actions가 쓰는 OIDC 공급자와 IAM 역할
├── monitoring.tf      # CloudWatch 대시보드, CPU 알람, SNS 이메일
├── outputs.tf         # ALB 주소, ECR 주소, 역할 ARN
├── modules/
│   ├── vpc/           # VPC, 서브넷 4개, IGW, NAT Gateway, 라우팅
│   ├── alb/           # ALB, 대상 그룹, 리스너, ALB 보안 그룹
│   ├── ec2/           # 시작 템플릿, Auto Scaling Group, 보안 그룹, SSM용 IAM 역할
│   │   └── userdata_ollama.sh   # Nginx, Ollama, FastAPI 설치와 실행
│   └── rds/           # PostgreSQL 16.8, DB 서브넷 그룹, RDS 보안 그룹
├── app/               # ECR에 올리는 FastAPI 이미지 (Dockerfile)
├── locustfile.py      # 부하 테스트
└── .github/workflows/terraform-ci.yml
```

- 상태 파일은 S3에 두고, DynamoDB로 잠가서 동시에 `apply`하는 것을 막았습니다.
- 워크스페이스로 환경을 나눴습니다. dev는 t3.large 1대(최대 2대), prod는 2대(최대 4대)로 시작합니다.
- RDS 엔드포인트는 `templatefile`로 시작 스크립트에 넣어, 주소를 코드에 적지 않았습니다.

### 배포 (GitHub Actions)

main 브랜치에 푸시하면 GitHub Actions가 OIDC로 IAM 역할을 받아 다음을 실행합니다. AWS 액세스 키는 저장소에 두지 않습니다.

1. `terraform init`, dev 워크스페이스 선택, `plan`, `apply`
2. `app/`의 Docker 이미지를 빌드해 ECR에 커밋 해시 태그와 `latest`로 푸시 (푸시할 때 취약점 스캔)

### 모니터링

- CloudWatch 대시보드에서 Auto Scaling Group의 CPU 사용률을 봅니다.
- CPU 평균이 1분 단위로 두 번 연속 80% 이상이면 알람이 울리고, SNS가 이메일을 보냅니다.
- Session Manager로 서버에 들어가 `stress-ng --cpu 2 --timeout 600s`로 부하를 줘서, 알람 메일이 오고 부하를 멈추면 CPU가 내려가는 것까지 확인했습니다.

## 트러블슈팅

### 1. Private 서브넷의 EC2에 Session Manager로 접속이 안 됨

- **원인:** Private 서브넷에는 인터넷 경로가 없어서, EC2가 Systems Manager와 통신할 길이 없었습니다.
- **해결:** ssm, ssmmessages, ec2messages 엔드포인트를 만들었고, EC2가 자기 IAM 역할을 확인받는 데 필요한 sts 엔드포인트도 추가했습니다. 엔드포인트는 HTTPS(443)로 통신하므로 보안 그룹에서 같은 보안 그룹끼리 443을 허용했습니다.

### 2. 접속은 되는데 패키지 설치가 안 됨

- **원인:** 엔드포인트는 AWS 서비스와만 통신하게 해 줄 뿐, 일반 인터넷으로 나가는 길은 아닙니다.
- **해결:** Public 서브넷에 NAT Gateway를 두고 Private 라우팅 테이블에 `0.0.0.0/0 → NAT Gateway`를 추가했습니다. Amazon Linux 2023은 `yum` 대신 `dnf`를 쓴다는 것도 이때 확인했습니다.

### 3. ALB 주소로 접속하면 502 Bad Gateway

- **원인 찾기:** 보안 그룹과 라우팅부터 의심하지 않고, Session Manager로 EC2에 들어가 `/var/log/user-data-ollama.log`와 `app.log`를 확인했습니다. 네트워크가 아니라 Python 코드의 DB 연결 부분 오류였습니다.
- **해결:** 서버 안에서 먼저 고쳐 동작을 확인한 뒤, 같은 수정을 Terraform의 시작 스크립트에 반영했습니다. 손으로 고친 서버가 코드와 달라지지 않도록 `terraform apply -replace`로 인스턴스를 새로 만들었습니다.

### 4. 모든 요청이 정확히 60초에 끊김 (504)

- **원인:** CPU로 Llama 3를 돌리니 한 번 답하는 데 약 47초가 걸렸고, 부하가 걸리면 60초를 넘었습니다. Nginx와 ALB의 기본 타임아웃이 둘 다 60초였습니다.
- **해결:** ALB `idle_timeout`과 Nginx `proxy_read_timeout`을 300초로 늘렸습니다.

### 5. 타임아웃을 늘려도 부하 테스트 실패율 100%

- **상황:** t3.large에서 Locust로 10명이 동시에 질문하자 추론이 300초도 넘겨 전부 실패했습니다.
- **판단:** 서버 사양을 올리면 비용이 크게 늘어납니다. 지금 사양에 맞는 모델을 고르는 쪽을 택했습니다.
- **결과:** 같은 t3.large에서 TinyLlama로 바꾸자, 10명 동시 접속 시뮬레이션에서 실패율 0%, 초당 약 4.9건을 처리했습니다.

### 그 밖에

- **PostgreSQL 버전 오류:** 지정한 엔진 버전이 리전에 없어서, `aws rds describe-db-engine-versions --engine postgres`로 사용 가능한 16.x 버전을 확인해 16.8로 맞췄습니다.
- **destroy 중 오류:** 로컬 터미널(WSL) 시간이 실제 시간과 어긋나 AWS 요청 서명이 실패했습니다. 시스템 시간을 맞춘 뒤 다시 실행했습니다.

## 비용 관리

- 테스트가 끝나면 매번 `terraform destroy`로 NAT Gateway, ALB, RDS까지 모두 지웠습니다.
- RDS는 Multi-AZ를 끄고 db.t3.micro를 썼고, NAT Gateway는 한 개만 뒀습니다.
- 모델은 사양을 올리는 대신 가벼운 모델로 바꿨습니다.

## 알고 있는 한계와 다음 단계

- **배포 방식:** CI는 `app/` 이미지를 ECR까지 올리지만, EC2는 아직 시작 스크립트로 앱을 직접 설치해 실행합니다. EC2가 ECR 이미지를 받아 실행하도록 바꾸는 것이 다음 단계입니다.
- **권한:** GitHub Actions 역할에 AdministratorAccess를 붙였습니다. Terraform이 쓰는 서비스만 허용하도록 줄여야 합니다.
- **로그:** CloudWatch 로그 그룹은 만들었지만, 서버에서 로그를 보내는 에이전트는 아직 설치하지 않았습니다.
- **계층 분리:** Nginx, FastAPI, Ollama가 같은 EC2에 있고, EC2와 RDS가 같은 Private 서브넷과 라우팅 테이블을 씁니다. DB 전용 서브넷을 따로 두어 NAT 경로를 없애고, 웹 서버와 앱 서버를 나누는 것이 다음 단계입니다.
- **가용성:** NAT Gateway가 2a에만 있어서, 2a에 장애가 나면 2b의 서버도 밖으로 나가지 못합니다. 비용 때문에 하나만 뒀습니다.

## 실행 방법

사전 준비: AWS CLI 인증, Terraform, 상태 파일용 S3 버킷과 DynamoDB 테이블

```bash
terraform init
terraform workspace select dev || terraform workspace new dev
terraform plan
terraform apply

# 출력된 ALB 주소로 접속
terraform output alb-arn

# 부하 테스트
locust -f locustfile.py --host http://<ALB 주소>

# 정리
terraform destroy
```

서버 로그 확인 (Session Manager로 접속한 뒤)

```bash
cat /var/log/user-data-ollama.log      # 시작 스크립트, 모델 다운로드
cat /home/ec2-user/app/app.log         # FastAPI 로그
```
