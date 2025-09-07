# 📌 Git Branch Strategy

안드로이드 앱 프로젝트에서 **CI/CD 자동화**를 고려한 브랜치 전략입니다.  
Firebase App Distribution을 통한 QA 배포와 Google Play 프로덕션 배포를 지원합니다.  

---

## 1. 브랜치 구조

- **`main`**
  - 실제 배포(프로덕션) 버전만 유지
  - 태그(`v1.0.0`) 생성 시 → Play Store 자동 배포
  - 항상 안정적이고 배포 가능한 상태 보장

- **`develop`**
  - 기능 개발이 통합되는 브랜치
  - QA 테스트를 위해 `release/*` 브랜치로 파생

- **`feature/*`**
  - 기능/이슈 단위 작업 브랜치
  - 예: `feature/login-ui`, `feature/logger`
  - CI에서 **빌드 + 유닛 테스트**만 실행

- **`release/*`**
  - 배포 직전 QA 테스트용 브랜치
  - CI에서 **빌드 + UI 테스트 + Firebase App Distribution 자동 배포**
  - 버전 코드/네임 업데이트
  - 안정화 후 `main`에 병합

- **`hotfix/*`**
  - 운영 중 긴급 버그 수정 브랜치
  - `main`에서 분기 후 → 수정 → `main` & `develop`에 병합
  - CI에서 **핫픽스 빌드 → Play Store 자동 배포**

---

## 2. 브랜치 흐름

<img width="1024" height="636" alt="image" src="https://github.com/user-attachments/assets/fb0d46d2-f30a-4163-87f0-cdc1f68fd310" />

