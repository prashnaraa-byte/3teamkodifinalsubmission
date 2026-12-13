# WearCast (Autofit) — 날씨 및 미세먼지 기반 AI 코디 추천 텔레그램 봇

## 창의적 공학설계(AD) — 3조 팀 프로젝트

| 항목 | 내용 |
| :--- | :--- |
| **학번** | 2026100753 |
| **이름** | 싱프라쉬나 |
| **소속** | 한국기술교육대학교 |
| **팀** | 3조 |
| **담당 역할** | 텔레그램 알림 모듈(`notifier.py`) 구현 및 환경 변수(`.env`) 관리 |
| **개발 언어** | Python |
| **주요 기술** | Telegram Bot API, `python-dotenv`, 기상청/에어코리아 API, LLM API |

* **팀 GitHub 저장소 (실제 프로젝트 코드):** https://github.com/hwangjh0220/Autofit_teamproject
* **개인 제출용 GitHub 저장소:** https://github.com/prashnaraa-byte/3teamkodifinalsubmission

---

## 1. 프로젝트 소개

**WearCast (Autofit)**는 매일 아침 바쁜 대학생과 직장인이 기온, 강수확률, 바람, 미세먼지 수치를 일일이 확인하고 옷을 고르는 번거로움을 줄이기 위해 개발한 자동화 아침 루틴 AI 서비스입니다.

### ① 실시간 기상 및 대기질 수집 (`weather.py`)
기상청 및 에어코리아 공공데이터 API를 통해 오늘의 기온, 강수확률, 풍속, 미세먼지($PM_{10}$), 초미세먼지($PM_{2.5}$) 데이터를 수집하고 정리합니다.

### ② AI 맞춤형 코디 추천 (`recommendation.py`)
수집된 기상 및 대기질 데이터를 바탕으로 LLM이 현재 날씨와 체감 조건에 맞는 의상 조합과 외출 팁을 생성합니다.

### ③ 자동 스케줄링 및 텔레그램 알림 (`main.py`, `notifier.py`)
정해진 일정에 맞춰 전체 파이프라인이 실행되면 생성된 코디 추천 결과를 텔레그램 채팅방으로 발송합니다.

---

## 2. 프로그램 실행 방법

### ① 팀 프로젝트 저장소 클론 및 패키지 설치
```bash
git clone https://github.com/hwangjh0220/Autofit_teamproject.git
cd Autofit_teamproject
pip install -r requirements.txt
```

### ② 환경 변수 설정 (`.env`)
프로젝트 루트 폴더에 `.env` 파일을 만들고 발급받은 API 키와 텔레그램 봇 토큰 및 채팅방 ID를 설정합니다.
```env
WEATHER_API_KEY=your_weather_api_key
AIRKOREA_API_KEY=your_airkorea_api_key
LLM_API_KEY=your_llm_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id
```

### ③ 프로그램 실행
```bash
python3 main.py
```
실행 후 기상 조회, 코디 추천 생성, 텔레그램 발송 흐름으로 동작합니다.

---

## 3. 중요하게 구현한 부분

본 프로젝트에서 제가 담당한 부분은 **텔레그램 알림 모듈(`notifier.py`) 구현**과 **환경 변수(`.env`) 설정 및 보안 관리**입니다.

### ① 텔레그램 알림 전송 모듈 (`notifier.py`)
* **메시지 구성 및 발송:** 추천 코디와 기상·대기질 정보를 텔레그램 채팅방에서 읽기 쉽게 정리해 발송하도록 `notifier.py`를 구현했습니다.
* **오류 상황 대응:** 메시지 전송 과정이나 입력 값이 비어 있는 경우 등 예외 상황에서도 알림 처리가 안정적으로 동작하도록 구성했습니다.

### ② 환경 변수(`.env`) 관리
* **민감 정보 분리:** `TELEGRAM_BOT_TOKEN`과 `TELEGRAM_CHAT_ID` 등 민감한 설정 값을 코드에 직접 하드코딩하지 않고 `.env` 환경 변수로 분리해 관리했습니다.
* **저장소 보안 유지:** 실제 비밀키가 Git 저장소에 올라가지 않도록 환경 변수 기반으로 불러오는 구조를 적용했습니다.

---

## 4. 느낀 점 및 향후 수정할 부분

### ① 모듈 간 협업과 인터페이스 이해
팀원들과 각자 맡은 모듈을 연동할 때 `notifier.py`가 기대하는 입력 데이터 형태와 반환값을 명확히 맞추는 것이 중요하다는 점을 배웠습니다.

### ② 환경 변수 및 설정 관리 경험
`.env`를 통해 토큰과 채팅 ID 같은 설정 값을 분리해 다루면서 프로젝트 설정 관리와 보안의 중요성을 체감했습니다.

### ③ 향후 수정할 부분
사용자별 선호 스타일과 알림 형식을 더 세밀하게 맞출 수 있도록 메시지 포맷 옵션을 확장하고 싶습니다.

---

## 5. 참고 자료 및 소스 코드

* **팀 프로젝트 GitHub 저장소:** https://github.com/hwangjh0220/Autofit_teamproject
* **개인 제출용 GitHub 저장소:** https://github.com/prashnaraa-byte/3teamkodifinalsubmission
* **텔레그램 알림 모듈 (`notifier.py`):** https://github.com/hwangjh0220/Autofit_teamproject 에서 확인 가능

본 저장소는 창의적 공학설계(AD) 3조 팀 프로젝트에서 제가 담당한 부분을 정리한 개인 프로젝트 소개 저장소이며, 전체 프로젝트 코드는 위 팀 프로젝트 GitHub 저장소에서 확인할 수 있습니다.