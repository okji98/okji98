# 옥현우 · Java Backend Developer

실제 결제가 돌아가는 산업안전보건 SaaS **SAFETY112**를 혼자서 처음부터 운영까지 개발했습니다.
기능을 만드는 것보다 **"정말 맞게 동작하는가"를 증명하는 일**에서 가장 많이 배웠습니다.

📫 dnflsmstltk10@gmail.com · 🔗 [포트폴리오]([포트폴리오 공개 링크])

<br>

## 💼 Experience

**BlueSystem** · 풀스택 개발자 (1인 개발) · 2025.07 – 현재
- 산업안전보건 통합 관리 SaaS **SAFETY112** 백엔드·프론트엔드·AWS 인프라·운영 전담
- 토스페이먼츠 정기결제 기반 구독 과금, 사업장 단위 멀티테넌트, 고객사 폐쇄망 설치판 동시 지원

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

> 회사 서비스라 소스 코드는 공개하지 않습니다. 아래 내용은 포트폴리오에 자세히 정리했습니다.

- **정기결제 지연 로딩 버그를 첫 청구일 16일 전에 통합 테스트로 발견**
  트랜잭션 경계 밖으로 넘어간 프록시로 `LazyInitializationException` 발생 → `LEFT JOIN FETCH`로 최소 수정 (개인 사업장 누락 방지)
- **카드는 승인됐는데 결제 기록이 롤백되는 경로 제거**
  결제 기록을 별도 빈의 `REQUIRES_NEW`로 분리, 타임아웃은 "결과 불명"으로 기록, 멱등키 + DB 유니크 제약으로 이중 청구 차단, 웹훅은 PG 재조회로 검증
- **청구도 만료도 안 되는 "좀비 구독" 정리**
  조기 return 경로를 재시도(dunning) 정책에 편입, 정리 배치와 관리자 진단 API 제공
- **멀티테넌트 권한 전수 점검: 누락 6곳 → 0건**
  `@WorkplaceAccess` + Spring AOP 권한 검사 726개 엔드포인트를 스크립트로 스캔해 IDOR 구멍 차단
- **법령 마스터 데이터 정확도 23% → 100%**
  국가법령정보센터 원문 PDF와 CAS 번호로 대조

<br>

## 📚 Now

AI와 빠르게 만들면서 비어 있던 기초를 채우기 위해, SAFETY112의 구독·결제 서버를 **AI 자동완성 없이 처음부터 다시 구현**하고 있습니다.

- [ ] 1–4주 · 계층 구조, JPA 영속성·지연 로딩, Spring Security + JWT
- [ ] 5–8주 · AOP 권한, 트랜잭션 전파, 정기결제·멱등성·동시성 테스트
- [ ] 9–12주 · Testcontainers, GitHub Actions CI/CD, Docker 배포

<br>

## 🎓 Education

한국방송통신대학교 컴퓨터과학과 재학 중
