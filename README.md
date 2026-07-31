# Civics

2025 미국 시민권 시험 128문항과 인터뷰 준비 내용을 한국어 설명과 함께 학습하는 오프라인 PWA입니다.

## 중요한 시험 버전 안내

이 자료는 **N-400을 2025년 10월 20일 또는 그 이후에 접수한 신청자용 2025 시험**을 기준으로 합니다. 그보다 먼저 접수했다면 USCIS의 2008 시험 자료를 확인하세요. 선거·임명으로 바뀌는 현재 관리의 이름은 인터뷰 직전에 [USCIS Civics Test Updates](https://www.uscis.gov/citizenship/testupdates)에서 다시 확인해야 합니다.

이 앱은 개인 학습 보조 자료이며 법률 자문이나 USCIS 공식 자료를 대신하지 않습니다.

## 특징

- 128개 문항, 65/20 특별 고려 대상 핵심 문항 표시
- N-400·읽기·쓰기·인터뷰·충성 서약·학습 계획 섹션
- 마지막으로 본 학습 섹션을 기기에 저장
- 자체 포함 Lexend 글꼴, PWA manifest, 서비스 워커와 오프라인 캐시
- 저장소 이름과 관계없이 동작하는 상대 경로 Vite 빌드
- 베이비핑크 중심의 단일 라이트 테마와 공통 버튼·입력·포커스·스크롤 디자인, iPhone Safe Area 대응

## 배포

이 저장소에는 GitHub Pages 자동 배포 설정이 포함되어 있습니다.

1. GitHub 저장소의 **Settings → Pages → Source**를 **GitHub Actions**로 선택합니다.
2. `main` 브랜치에 파일을 올리면 GitHub가 `npm ci`와 `npm run build`를 실행합니다.
3. **Actions** 탭의 `Deploy to GitHub Pages`가 초록색으로 완료되면 Pages 주소를 엽니다.

로컬 확인 명령은 `npm ci`, `npm run lint`, `npm run build`입니다.
