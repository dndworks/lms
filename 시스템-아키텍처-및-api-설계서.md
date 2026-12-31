# 디앤디웍스 학생 관리·학부모 조회 포털 설계서 (v1.0)

## 1. Google Sheets DB 탭 구조 및 컬럼 명세

모든 1행 헤더는 Apps Script 및 프론트엔드 파싱 오류를 방지하기 위해 \*\*영문 스네이크 케이스(`snake_case`)\*\*로 통일합니다.

### ① `students` (학생 기본 정보)

| 컬럼명 (영문 키) | 타입/예시 | 설명 및 제약조건 |
| :--- | :--- | :--- |
| `student_id` | String (`S001`) | 고유 식별자 (PK) |
| `student_name` | String (`김철수`) | 학생 성명 |
| `parent_name` | String (`김영희`) | 학부모 성명 |
| `parent_phone` | String (`010-1234-5678`) | 연락처 (하이픈 포함 텍스트 서식) |
| `track` | Enum (`OA_DIAT`, `BLOCK_AICO`, `TEXT_COSPRO`) | 소속 트랙 |
| `level` | Enum (`Lv1`, `Lv2`, `Lv3`, `Lv4`) | 단계 (Lv1\~2: 조건부 무료, Lv3\~4: 유료) |
| `status` | Enum (`ACTIVE`, `HOLD`, `DROPPED`, `GRADUATED`) | 재원 상태 (과제 미이행 시 `HOLD` 전환) |
| `missed_count` | Number (`0`, `1`, `2`) | 누적/연속 과제 미제출 횟수 (자동 계산 또는 수동 갱신) |
| `drive_folder_url` | URL | 학생 개인 Google Drive 포트폴리오 폴더 링크 |
| `auth_code` | String (`DND-101`) | 학부모 로그인용 고유 학생 코드 |
| `pin_hash` | String (SHA-256) | 학부모 4\~6자리 PIN 해시값 (평문 저장 금지) |
| `updated_at` | Timestamp | 최종 수정 일시 |

### ② `progress_logs` (주차별 진도 / 과제)

| 컬럼명 (영문 키) | 타입/예시 | 설명 및 제약조건 |
| :--- | :--- | :--- |
| `log_id` | String (`L0001`) | 고유 로그 ID (PK) |
| `student_id` | String (`S001`) | 외래키 (`students.student_id`) |
| `week_no` | Number (`1`, `2`, ...) | 주차 번호 |
| `session_date` | Date (`2026-03-07`) | 수업 일자 |
| `attendance` | Enum (`PRESENT`, `LATE`, `ABSENT`) | 출석 상태 |
| `assignment_status` | Enum (`SUBMITTED`, `MISSED`, `RESUBMIT`, `EXEMPT`) | 과제 제출 여부 |
| `progress_rate` | Number (`0`\~`100`) | 해당 주차 진도율(%) |
| `coach_note` | String | 코치 내부 메모 (학부모 비공개 가능) |
| `updated_at` | Timestamp | 저장 일시 |

### ③ `reports` (포트폴리오 / 성과 리포트)

| 컬럼명 (영문 키) | 타입/예시 | 설명 및 제약조건 |
| :--- | :--- | :--- |
| `report_id` | String (`R001`) | 고유 리포트 ID (PK) |
| `student_id` | String (`S001`) | 외래키 |
| `period_label` | String (`2026년 3월`) | 리포트 대상 기간 (월간/분기) |
| `summary_text` | String | 핵심 성취 요약 (학부모 노출) |
| `strengths` | String | 강점 및 우수 사례 |
| `next_goal` | String | 다음 달 목표 및 가정 내 협조 사항 |
| `portfolio_url` | URL | 해당 기간 대표 산출물(드라이브/링크) |
| `is_published` | Boolean (`TRUE`/`FALSE`) | 학부모 포털 공개 여부 |
| `created_at` | Timestamp | 작성 일시 |

### ④ `access_logs` (인증 / 접근 로그)

| 컬럼명 (영문 키) | 타입/예시 | 설명 및 제약조건 |
| :--- | :--- | :--- |
| `timestamp` | Timestamp | 요청 일시 |
| `role` | Enum (`ADMIN`, `PARENT`) | 요청자 권한 |
| `identifier` | String (`DND-101` / `ADMIN`) | 시도한 계정 코드 |
| `action` | String (`LOGIN`, `GET_STUDENT_DATA` 등) | 호출한 API 액션명 |
| `result` | Enum (`SUCCESS`, `FAIL`, `DENIED`) | 처리 결과 |
| `note` | String | 실패 사유 등 |

---

## 2. Apps Script Web App API 계약

* **Base URL**: Google Apps Script 배포 URL (`https://script.google.com/macros/s/{DEPLOYMENT_ID}/exec`)
* **통신 규약**: CORS Preflight(`OPTIONS`) 에러를 피하기 위해 모든 요청은 `POST`로 보내되, `Content-Type: text/plain;charset=utf-8` 헤더로 JSON 문자열을 Body에 담아 전송합니다.
* **권한 설정**: 배포 시 실행 권한은 **나(소유자)**, 액세스 권한은 \*\*모든 사용자(Anyone)\*\*로 설정하되, 모든 액션 내부에서 토큰/PIN 검증을 수행합니다.

| `action` 명 | 권한 | 요청 Payload (핵심 필드) | 응답 Data (요약) |
| :--- | :--- | :--- | :--- |
| `admin_login` | Public | `password` | `ok`, `session_token` (임시 유효 토큰) |
| `get_students` | Admin | `token`, `track?`, `level?`, `status?` | 필터링된 학생 배열 (경고 대상 `missed_count >= 2` 플래그 포함) |
| `save_progress` | Admin | `token`, `student_id`, `week_no`, `attendance`, `assignment_status`, `progress_rate`, `coach_note` | 저장 성공 여부 및 갱신된 `missed_count` |
| `update_status` | Admin | `token`, `student_id`, `status`, `level` | 변경된 학생 상태 정보 |
| `save_report` | Admin | `token`, `student_id`, `period_label`, `summary_text`, `strengths`, `next_goal`, `portfolio_url`, `is_published` | 생성/수정된 리포트 ID |
| `parent_view` | Parent | `auth_code`, `pin` | 본인 자녀의 `profile`, `progress_logs`, `published reports` (타 학생 정보 및 `coach_note` 절대 제외) |

---

## 3. GitHub Pages 화면 구성 (정적 프론트엔드)

단일 저장소 내에서 **관리자 화면**과 **학부모 화면**을 탭 또는 별도 경로(`index.html` = 학부모용, `admin.html` = 관리자용)로 분리합니다. (HTML/JS 내 개인정보 및 PIN 하드코딩 금지)

### ① 관리자 대시보드 (`admin.html`)

* **로그인 영역**: 관리자 비밀번호 입력 -> `session_token`을 `sessionStorage`에 보관.
* **상단 KPI 카드**: 전체 재원생 / 조건부 무료(Lv.1\~2) / 유료(Lv.3\~4) / **과제 2회 이상 미제출 경고 인원**
* **필터 & 학생 목록**: 트랙(`OA_DIAT`, `BLOCK_AICO`, `TEXT_COSPRO`), 레벨, 상태별 필터링. `missed_count >= 2`인 학생은 **붉은색 경고 뱃지** 표시 및 원클릭 `HOLD`(보류) 상태 변경 버튼 제공.
* **빠른 입력 패널(모달)**: 선택한 학생의 주차별 출석·과제·진도율 저장 및 성과 리포트 작성/공개 토글.

### ② 학부모 조회 포털 (`index.html`)

* **인증 영역**: `학생 코드(예: DND-101)` + `PIN 번호` 입력. (브라우저 로컬 저장 최소화)
* **요약 헤더**: 학생명, 트랙, 현재 단계(Lv), 전체 평균 진도율(프로그레스 바), **Google Drive 포트폴리오 바로가기 버튼**.
* **주차별 진도 타임라인**: 출석 상태, 과제 제출 여부(`제출완료`/`미제출`), 주차별 진도율.
* **성과 리포트 카드**: `is_published = TRUE`로 설정된 월간/분기 리포트(성취 요약, 강점, 다음 목표, 대표 산출물 링크).

---

## 4. 1단계 MVP 개발 순서 및 테스트 체크리스트

### 개발 순서

1. **Sheet 세팅**: 4개 탭 생성 및 헤더 컬럼 입력, 더미 데이터 2\~3건 삽입 (PIN은 해시값 테스트용).
2. **Apps Script API 구현**: `doPost` 라우터, SHA-256 PIN 검증, `admin_login` 및 `parent_view` 먼저 구현 후 배포.
3. **학부모 포털(`index.html`) 연결**: 실제 API 호출을 통해 본인 자녀 데이터만 정상 렌더링되는지 확인.
4. **관리자 대시보드(`admin.html`) 연결**: 목록 필터링 -> 과제/진도 저장 -> 미제출 경고 -> 상태 변경 -> 리포트 작성 순으로 구현.

### 테스트 체크리스트

* \[ \] 잘못된 `auth_code` 또는 `pin` 입력 시 접근 거부 및 `access_logs`에 `FAIL` 기록 확인
* \[ \] 학부모 API 응답 JSON에 타 학생 정보나 `coach_note`(내부 메모)가 포함되지 않는지 개발자 도구(Network 탭)로 검증
* \[ \] CORS 에러 없이 GitHub Pages 도메인(또는 로컬 `http-server`)에서 `POST` 요청이 정상 통과하는지 확인
* \[ \] 과제 `MISSED` 2회 입력 시 관리자 화면에서 경고 뱃지가 즉시 표시되는지 확인
* \[ \] 리포트 `is_published = FALSE`일 때 학부모 화면에 노출되지 않는지 확인