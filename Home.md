# Home
스포츠 서비스 백엔드 Wiki에 오신 것을 환영합니다.

## 📌 주요 문서
- [개발 가이드](Development-Guide)
- [API 문서](API-Documentation)
- [데이터베이스 설계](Database-Design)
- [배포 가이드](Deployment-Guide)

# 개발 가이드 (Development-Guide)

## 개발 환경 설정
### 필수 설치 항목
- JDK 17
- MySQL 8.0
- IDE (IntelliJ IDEA 권장)

### 코딩 컨벤션
- 클래스명: PascalCase
- 메서드명: camelCase
- 변수명: camelCase
- 상수: UPPER_SNAKE_CASE

### Git 브랜치 전략
- main: 제품 출시 브랜치
- develop: 개발 브랜치
- feature/*: 기능 개발 브랜치
- hotfix/*: 긴급 수정 브랜치

# API 문서 (API-Documentation)


[다른 API 엔드포인트들...]

# 데이터베이스 설계 (Database-Design)

## ERD
[ERD 이미지]

## 테이블 명세
### User 테이블
| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| user_key | INT | 사용자 식별자 |
| nick_name | VARCHAR(150) | 닉네임 |
| email | VARCHAR(150) | 이메일 |
...

# 배포 가이드 (Deployment-Guide)

## 개발 환경 배포
1. 데이터베이스 설정
2. 환경 변수 설정
3. 빌드 및 실행

## 운영 환경 배포
1. AWS EC2 설정
2. Docker 컨테이너 설정
3. CI/CD 파이프라인 구성

# 외부 서비스 연동 (External-Services)

## 카카오 로그인
1. 카카오 개발자 센터 설정
2. OAuth 설정
3. 콜백 URL 설정

# 트러블슈팅 (Troubleshooting)

## 자주 발생하는 문제
### 1. 데이터베이스 연결 오류
- 증상: ...
- 원인: ...
- 해결방법: ...