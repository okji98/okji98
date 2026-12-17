# 옥현우 · Java Backend Developer

실제 결제가 돌아가는 산업안전보건 SaaS **SAFETY112**를 혼자서 처음부터 운영까지 개발했습니다.
기능을 만드는 것보다 **"정말 맞게 동작하는가"를 증명하는 일**에서 가장 많이 배웠습니다.

📫 dnflsmstltk10@gmail.com · 🔗 https://portfolio-site-okji98.vercel.app/

<br>

## 💼 Experience

**BlueSystem** · 풀스택 개발자 · 2025.07 – 현재
- 산업안전보건 통합 관리 SaaS **SAFETY112** 1인 개발 · 운영 (백엔드, 프론트엔드, AWS 인프라)
- 공공기관 연구실 안전 관리 시스템의 **보호구 선정 기능** 개발 (2인 협업)

**(주)이타래** · 웹퍼블리셔 · 2024.02 – 2024.12

<br>

## 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| Backend | Java 17, Spring Boot 3, Spring Security (JWT, OAuth2), JPA/Hibernate, JUnit5, Mockito |
| Database | PostgreSQL |
| Infra | AWS (ECS Fargate, RDS, S3, ALB, Route 53, CloudWatch), Docker, Docker Compose |
| Frontend | Next.js 15, React 19, TypeScript, Zustand |

<br>

## 🔍 SAFETY112에서 해결한 문제

> 회사 서비스라 소스 코드는 공개하지 않습니다. 자세한 내용은 포트폴리오에 정리했습니다.

- **정기결제 장애를 첫 청구일 16일 전에 통합 테스트로 발견**
  트랜잭션 없는 스케줄러가 넘긴 프록시에서 `LazyInitializationException` → 청구 실패 후 구독은 활성인 채 매출만 사라질 경로였음. 조회 쿼리에 `JOIN FETCH`만 더하는 최소 수정, 첫 정기 청구 정상 처리
- **카드는 승인됐는데 결제 기록이 롤백되는 경로 제거**
  결제 기록을 별도 빈의 `REQUIRES_NEW`로 분리(self-invocation 회피), 타임아웃은 실패가 아닌 "결과 불명"으로 기록, 멱등키로 재청구 차단, 웹훅은 PG 재조회로 검증
- **청구도 만료도 안 되는 "좀비 구독" 정리**
  조기 `return`으로 재시도·만료 양쪽에서 빠지던 구독을 찾아 정리하는 배치와 관리자 진단 API
- **멀티테넌트 권한 누락 6곳 → 0건**
  `@WorkplaceAccess`(Spring AOP) 권한 검사 726곳 전수 점검으로 IDOR 차단. 조회 API는 `readOnly`로 열어 보안 수정이 회귀가 되지 않게 함
- **법령 마스터 데이터 정확도 23% → 100%**
  국가법령정보센터 원문 PDF와 CAS 번호로 대조, 매 부팅 멱등 실행되는 정정 SQL로 운영 DB 반영

<br>

## 🦺 보호구 선정 기능 (공공기관 프로젝트)

> 고객사 프로젝트라 소스 코드는 공개하지 않습니다.

FastAPI · SQLAlchemy · Alembic · PostgreSQL · Next.js · TypeScript

- 기존 Python 서비스를 건드리지 않고 별도 흐름으로 **위험성평가 → 보호구 추천** 기능 설계·구현
- 위험 단계와 보호구 등급을 1:1로 대응시켜 과잉·부족 판단 자체를 없앰
- 고객이 쓰던 위험성평가 엑셀을 그대로 올리면 표를 찾아 읽는 업로드 (실제 원본 502줄 검증)
- 작은 PR 단위로 나눠 동료와 매일 상호 리뷰

<br>

## 🎓 Education

한국방송통신대학교 컴퓨터과학과 재학 중
