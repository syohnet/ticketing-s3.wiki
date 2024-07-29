## v.240813
### 비기능 요구사항 - MVP 설계
#### 1. 성능(Performance)
- 시스템은 초당 1000건의 API 요청을 처리할 수 있어야 함.
#### 2. 확장성(Scalability)
- (Auto Scaling)트래픽 증가 시 서버 인스턴스를 자동으로 확장할 수 있도록 설정. 스케일링 조건은 CPU 사용량, 메모리 사용량, 요청 수
#### 3. 가용성(Availability)
- **고가용성 설정**: 
  - **멀티플 서버 구조**: Single Point of Failure(SPOF)를 방지하기 위해 여러 서버 인스턴스를 사용하여 애플리케이션을 배포.
  - **멀티플 DB 구조**: 데이터베이스는 Master와 여러 Read Replica로 구성하여 데이터 읽기 작업을 분산시키고, 데이터베이스 장애 시 빠르게 복구할 수 있도록 함.
  - **로드 밸런싱**: 트래픽을 균등하게 분산하고, 서버 장애 시 다른 서버로 요청을 재배치하여 시스템의 가용성을 유지.
#### 4. 보안(Security)
- **OAuth 2.0**: 인증 및 권한 부여를 위해 OAuth 2.0 표준을 구현하여 액세스 토큰을 기반으로 사용자 인증을 수행.
- **HTTPS**: 모든 API 통신은 HTTPS를 통해 암호화하여 보안을 강화.
#### 5. 인증 및 권한 관리(Authentication and Authorization)
- **인증된 사용자만 API 접근**: RBAC, 인증 IP만 접근, JWT(JSON Web Token)를 사용하여 인증된 사용자만 API에 접근할 수 있도록 함.
#### 6. 유지보수성(Maintainability)
- **문서화**: Spring REST Docs or Swagger/OpenAPI를 사용하여 API 문서를 자동으로 생성하고 유지보수
#### 7. 신뢰성(Reliability)
- **데이터베이스 구조**: AWS RDS에서 Master-Read Replica 구조를 사용하여, 읽기/쓰기 작업을 분리하여 데이터베이스 성능을 최적화하고, 데이터 손실 위험을 줄이기