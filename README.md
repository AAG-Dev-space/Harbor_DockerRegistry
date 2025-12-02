# Harbor Registry

프로덕션 환경용 엔터프라이즈 Docker Registry (Harbor v2.11.0)

## Harbor vs test_registry

| 기능 | test_registry | Harbor |
|------|---------------|--------|
| 용도 | 로컬 개발/테스트 | 프로덕션, 팀 협업 |
| 인증 | Basic Auth | LDAP, OIDC, OAuth2 |
| 권한 관리 | 없음 | 프로젝트별 RBAC |
| 자동 이미지 정리 | 수동 | Tag Retention Policy |
| 이미지 스캔 | 없음 | Trivy (취약점 스캔) |
| SSO 연동 | 없음 | 가능 |

---

## 설치

```bash
cd harbor_registry

# 1. Harbor installer 다운로드
# GitHub의 파일 크기 제한(100MB)으로 인해 별도 다운로드 필요
curl -L "https://github.com/goharbor/harbor/releases/download/v2.11.0/harbor-offline-installer-v2.11.0.tgz" -o harbor-installer.tgz
tar xzvf harbor-installer.tgz
cd harbor

# 2. 설정 파일 수정
cp harbor.yml.tmpl harbor.yml
vi harbor.yml

# 주요 설정:
# - hostname: localhost
# - http.port: 5100
# - harbor_admin_password: Harbor12345
# - https 섹션 주석 처리 (개발 환경)

# 3. 설치 실행
sudo ./install.sh

# 또는 취약점 스캔 포함
sudo ./install.sh --with-trivy
```

**설치 완료 후:**
- Web UI: http://localhost:5100
- 기본 계정: admin / Harbor12345

---

## 주요 기능

### 1. 프로젝트 생성
```bash
# Web UI: Projects → NEW PROJECT
# 프로젝트 이름: my-agents
# Access Level: Private (권장)
```

### 2. 이미지 Push/Pull
```bash
# 로그인
docker login localhost:5100

# Push
docker tag myimage:latest localhost:5100/my-agents/myimage:v1.0.0
docker push localhost:5100/my-agents/myimage:v1.0.0

# Pull
docker pull localhost:5100/my-agents/myimage:v1.0.0
```

### 3. Robot Account (자동화용)
Web UI에서 생성:
1. Projects → 프로젝트 선택
2. Robot Accounts → NEW ROBOT ACCOUNT
3. Permissions: Pull/Push artifact 선택

생성된 credentials를 Agent Registry `.env`에 설정:
```bash
DOCKER_REGISTRY_URL=http://host.docker.internal:5100
DOCKER_REGISTRY_USERNAME=robot$my-agents+bot-name
DOCKER_REGISTRY_PASSWORD=generated-secret
```

### 4. Tag Retention Policy (자동 이미지 정리)
Web UI에서 설정:
1. Projects → 프로젝트 선택
2. Policy → Tag Retention → ADD RULE
3. 예시: "Keep the most recently pushed 5 artifacts"
4. Schedule: Cron 설정 (예: `0 2 * * *` - 매일 새벽 2시)

### 5. Garbage Collection (디스크 공간 회수)
1. Administration → Garbage Collection
2. Schedule: 설정 (예: `0 4 * * *` - 매일 새벽 4시)

---

## 서비스 관리

```bash
cd harbor

# 시작
docker compose up -d

# 중지
docker compose down

# 로그 확인
docker compose logs -f harbor-core

# 상태 확인
docker compose ps
```

---

## Agent Registry 연동

1. Harbor에서 프로젝트 및 Robot Account 생성
2. `ssai_agent_registry/deploy/.env` 수정:
   ```bash
   DOCKER_REGISTRY_URL=http://host.docker.internal:5100
   DOCKER_REGISTRY_USERNAME=robot$project+account
   DOCKER_REGISTRY_PASSWORD=secret
   ```
3. Agent Registry 재시작:
   ```bash
   cd ssai_agent_registry/deploy
   docker compose restart backend
   ```

---

## 트러블슈팅

### 권한 문제
```bash
# Harbor 설치는 root 권한 필요
sudo ./install.sh
```

### 포트 충돌
```bash
# harbor.yml에서 포트 변경
http:
  port: 5101
```

### 디스크 공간 부족
```bash
# Web UI: Administration → Garbage Collection → RUN NOW
```

---

## 참고

- [Harbor 공식 문서](https://goharbor.io/docs/2.11.0/)
- [Harbor GitHub](https://github.com/goharbor/harbor)

**인증 정보:**
- Web UI: http://localhost:5100
- 계정: admin / Harbor12345
- DB: postgres / root123

> ⚠️ 프로덕션에서는 비밀번호 변경 필수!
