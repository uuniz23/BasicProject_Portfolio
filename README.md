# 초급프로젝트 포트폴리오 · 김진우

2026학년도 2학기 **초급프로젝트(PBL 분반) Term Project**로 만든 교육용 웹 PACS 프로토타입과, 그 안에서 제가 맡은 역할·기여를 정리한 포트폴리오입니다.

| 항목 | 링크 |
|---|---|
| 코드 저장소 | [uuniz23/PACS-Prototype](https://github.com/uuniz23/PACS-Prototype) |
| 배포 주소 (JCloud) | http://s.jedutools.io:53128 (로그인 필요) |
| 설계 문서 | [design.md](https://github.com/uuniz23/PACS-Prototype/blob/main/design.md) |
| 본인 커밋 기록 | [PACS-Prototype 커밋 목록](https://github.com/uuniz23/PACS-Prototype/commits/main) · [Pull Request 목록](https://github.com/uuniz23/PACS-Prototype/pulls?q=is%3Apr) |

---

## 1. 프로젝트 소개

**PACS(Picture Archiving and Communication System)** 는 병원에서 X-ray·CT 같은 의료 영상을 저장하고, 판독자가 영상을 보며 기록을 남기는 시스템입니다. 이 프로젝트는 실제 PACS의 핵심 흐름을 수업에서 비슷하게 구현해 보는 **학습용 프로토타입**입니다.

- **주제:** 흉부 X-ray 병변 주석 뷰어 (폐렴 의심 음영)
- **데이터:** Kaggle RSNA Pneumonia Detection Challenge (DICOM 영상 + 정답 박스 CSV). 이용 규칙상 저장소에는 올리지 않습니다.
- **흐름:** 케이스 등록·영상 업로드 → 뷰어에서 영상 확인·박스 표시·측정 → AI 참고 의견 → 검토자 메모·리포트 → 검토 완료
- **팀:** 3명 (본인 팀장)
- **기간:** 2026-11-20 ~ 2026-12-14 (마감 12-18)

> 분석 수치와 AI 결과는 학습용 모의 결과이며 실제 진단에 쓰지 않습니다.

## 2. 주요 기능

| 구분 | 기능 |
|---|---|
| 로그인·권한 | Firebase 이메일 로그인, 역할 3종(관리자·검토자·등록자)에 따른 기능 제한, 관리자의 역할 지정과 변경 기록 |
| 케이스·영상 | 케이스 등록, DICOM 업로드(서버 디스크 저장, sha256 기록), 검색·필터, 관리자 전용 케이스 삭제(삭제 기록) |
| 뷰어 | 밝기·대비(windowing), 확대·이동, 정답 박스 그리기·수정·삭제 |
| 영상 처리 | Median(잡음 줄이기)·CLAHE(선명하게)·Otsu(윤곽 나누기) 보기 필터, 처리 이력 기록, 원본 비교 |
| ROI·측정 | 영상 클릭으로 거리·넓이를 mm로 측정(DICOM PixelSpacing), 영역 픽셀 통계(평균·표준편차 등) |
| AI | 사전학습 모델(TorchXRayVision DenseNet121)로 폐렴 의심 분류, "AI 참고 의견"으로 표시·기록 |
| 검토 | 배정 → 검토 시작 → 완료·보완 요청 → 재제출, 상태 이력, 메모·요약 리포트(새 판으로만 수정) |
| 특화 기능 | ① 측정 도구 ② 원클릭 보기 필터 ③ 등록 영상 자동 점검(촬영 방향 불일치, PixelSpacing 없음, 중복 등록 등) |

## 3. 사용 기술

| 분야 | 기술 |
|---|---|
| 언어·화면 | Python 3.14, Streamlit |
| 로그인·DB | Firebase Authentication, Cloud Firestore (firebase-admin) |
| 영상 | pydicom, NumPy, OpenCV, streamlit-image-coordinates |
| AI | PyTorch(CPU), TorchXRayVision |
| 테스트·CI | pytest, Streamlit AppTest, GitHub Actions (PR마다 pytest 자동 실행) |
| 배포 | JCloud (Ubuntu, vCPU 2 / RAM 2 GiB), tmux |
| 협업 | GitHub Issue → 브랜치 → Pull Request → 리뷰·CI 확인 → 병합 |

## 4. 팀 구성과 역할 분담

| 팀원 | 역할 | 주요 담당 |
|---|---|---|
| **김진우 (uuniz23, 본인)** | **팀장** | 설계·작업 분배, 데이터 접근 계층, 권한, AI 분류, 화면 개편·특화 기능 ②③, JCloud 배포, PR 리뷰·병합 |
| H4nyuu | 팀원 | 로그인 화면, DICOM 읽기·windowing, 케이스 등록·영상 업로드·파일 저장, 검토 상태 전이·이력 |
| gunhee175 | 팀원 | 앱 기본 화면, 이미지 뷰어·박스 편집·ROI·영상 처리, 메모·리포트, 측정 도구(특화 기능 ①) |

## 5. 본인 기여

PACS-Prototype 저장소에서 본인 계정으로 작성한 커밋은 **81개**(병합 커밋 제외)이고, 팀원 PR을 포함해 **28건의 Pull Request 병합**을 맡았습니다. 아래는 제가 직접 맡은 작업입니다.

### 5-1. 팀장: 설계와 협업 운영
- 저장소 생성, 폴더 구조, 설계 문서(`design.md`: Firestore 컬렉션, 상태 전이표, 권한표, 화면 흐름) 작성·관리
- 작업 목록을 Issue로 나눠 팀원에게 배정하고, PR 양식·리뷰·병합 규칙 운영
- GitHub Actions CI를 **배포가 아니라 pytest 전용**으로 두어, 팀원 PR이 기존 기능을 깨뜨리는지 자동 확인
- 관련: [README 협업 규칙](https://github.com/uuniz23/PACS-Prototype#협업-규칙), [`.github/workflows/ci.yml`](https://github.com/uuniz23/PACS-Prototype/blob/main/.github/workflows/ci.yml)

### 5-2. 데이터 접근 계층 (PR #14, #20)
- 화면·서비스 코드가 Firestore를 직접 부르지 않도록 **Repo 인터페이스**(레코드 7종, 예외, 값 검사)를 설계
- 같은 인터페이스로 **FirestoreRepo**(실제 저장)와 **InMemoryRepo**(테스트용 가짜 저장소)를 구현
- 두 구현에 똑같이 돌리는 **공통 계약 테스트**를 만들어, Firebase 키가 없는 CI에서도 저장 규칙을 검증
- 실제 Firestore 연결 테스트에서 발견한 문제 2건 수정: `/`가 들어간 문서 ID, 너무 긴 질의 값 거부
- 코드: [`app/services/repo.py`](https://github.com/uuniz23/PACS-Prototype/blob/main/app/services/repo.py), [`firestore_repo.py`](https://github.com/uuniz23/PACS-Prototype/blob/main/app/services/firestore_repo.py), [`tests/test_repo_contract.py`](https://github.com/uuniz23/PACS-Prototype/blob/main/tests/test_repo_contract.py)

### 5-3. 권한과 역할 지정 (PR #19, #26)
- 역할별 권한 규칙(권한표)과 역할 읽기·지정, 역할 변경 기록(`role_history`) 구현
- 처음 관리자를 지정하는 스크립트(`scripts/set_role.py`), 관리자용 "사용자" 화면, 마지막 관리자 변경 방지
- 앱 뼈대 보강: 로그인 후 동작, 사이드바, 준비 중 화면

### 5-4. 정답 박스 데이터 처리 (PR #27)
- RSNA 라벨 CSV 읽기, 박스 값 검증, **화면 좌표 ↔ 원본 픽셀 좌표 변환** 함수와 테스트
- 실제 RSNA 파일로 박스를 그려 확인하는 스크립트(`scripts/check_boxes.py`)

### 5-5. AI 폐렴 의심 분류 (PR #31, #38)
- 사전학습 모델 불러오기, 점수 → 의심/보류/정상 판정, 성능 지표 계산
- 평가 스크립트로 **99장 → 951장 평가**를 거쳐 판정 기준을 0.5/0.3에서 **0.55/0.25로 재설정**
  - 양성을 "정상"으로 놓친 수: 16장 → 12장, 음성 중 헛경보: 41% → 29%
  - 근거: [`reports/ai_eval/large/threshold_choice.md`](https://github.com/uuniz23/PACS-Prototype/blob/main/reports/ai_eval/large/threshold_choice.md)
- 뷰어의 "AI 추론" 버튼과 처리 이력 기록, 서버 메모리(2 GiB)를 고려한 한 번에 하나씩 추론, 시간·메모리 측정 스크립트

### 5-6. 리뷰 반영과 화면 개편·특화 기능 (PR #34, #36, #39, #40~#47)
- 팀원 뷰어 PR 리뷰에서 나온 문제 수정(재실행 시 처리 생략, 결과 읽기 오류 등)
- 로그인·사이드바·PACS식 판독 화면 개편, 관리자 전용 케이스 삭제와 삭제 기록
- 측정을 **영상 클릭 방식**으로 바꾸고 ROI를 넓이 측정에 합침
- **특화 기능 ② 원클릭 보기 필터**, **특화 기능 ③ 등록 영상 자동 점검**
- 이 단계의 시안·코드·테스트 초안은 Claude Code로 작성했고, 방향 결정과 로컬·JCloud 화면 확인, 병합은 본인이 했습니다(각 PR의 "AI 사용 기록" 참고).

### 5-7. JCloud 배포와 운영
- JCloud 인스턴스 생성, 포트 포워딩(내부 8080 → 공인 53128), tmux 상시 실행
- AI 모델을 올릴 때 메모리 부족을 막으려고 스왑 1 GiB 추가
- Firebase Storage를 쓸 수 없게 되어 **영상 파일은 서버 디스크, 정보는 Firestore**로 나누는 구조로 변경
- 관련: [README 배포 (JCloud)](https://github.com/uuniz23/PACS-Prototype#배포-jcloud)

## 6. 실행 화면·시연 자료

<!-- 화면 캡처를 images/ 폴더에 올린 뒤 아래 파일 이름을 맞추면 그대로 보입니다. -->

| 로그인 | 케이스 목록 (자동 점검) |
|---|---|
| ![로그인 화면](images/login.png) | ![케이스 목록](images/cases.png) |

| 뷰어 (박스·측정) | AI 참고 의견·리포트 |
|---|---|
| ![뷰어](images/viewer.png) | ![리포트](images/report.png) |

결과 자료:
- AI 성능 평가 (RSNA 951장): [`reports/ai_eval/large/`](https://github.com/uuniz23/PACS-Prototype/tree/main/reports/ai_eval/large)
- 정답 박스 크기 mm 분포 (측정 도구 근거): [`reports/measure/`](https://github.com/uuniz23/PACS-Prototype/tree/main/reports/measure)
- 테스트: `pytest` 실행 결과 `1757 passed, 245 skipped` (건너뛴 것은 실제 Firestore·AI 모델 연결 테스트)

## 7. 코드 주소와 실행 방법

코드: https://github.com/uuniz23/PACS-Prototype

```bash
git clone https://github.com/uuniz23/PACS-Prototype.git
cd PACS-Prototype

python -m venv .venv
source .venv/bin/activate          # Windows Git Bash: source .venv/Scripts/activate

pip install -r requirements.txt -r requirements-dev.txt
streamlit run streamlit_app.py     # http://localhost:8501
pytest                             # 테스트
```

- Firebase 키는 저장소에 없으며 `.streamlit/secrets.toml`에 따로 넣어야 합니다(키 이름은 `secrets.toml.example` 참고).
- 영상 데이터는 Kaggle에서 직접 받아 `data/`에 둡니다.
- AI 기능은 선택 설치입니다: `pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu` 후 `pip install -r requirements-ai.txt`
- 자세한 설치·배포 방법은 [PACS-Prototype README](https://github.com/uuniz23/PACS-Prototype#readme)에 있습니다.

## 8. 배운 점과 한계

- **배운 점:** 저장 계층을 인터페이스로 분리하니 Firebase 없이도 테스트할 수 있었고, 실제 Firestore에서만 생기는 문제도 같은 테스트로 잡을 수 있었습니다. 개발 초보 팀원들과 Issue·PR·CI 흐름을 맞추면서, 기능 구현만큼 작업을 나누고 검증 규칙을 정하는 일이 중요하다는 것을 배웠습니다.
- **한계:** 새로고침하면 로그아웃되고, 영상 파일은 서버 한 곳에만 있으며, AI 성능은 같은 RSNA 데이터로 평가해 실제보다 좋게 나왔을 수 있습니다. 개선 방향은 [알려진 한계](https://github.com/uuniz23/PACS-Prototype#알려진-한계)에 정리했습니다.
