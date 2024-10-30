# 개발 가이드(Development Guide)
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