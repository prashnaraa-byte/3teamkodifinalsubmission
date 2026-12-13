# WearCast (Autofit) — 날씨 및 미세먼지 기반 AI 코디 추천 텔레그램 봇

## 창의적 공학설계(AD) — 3조 팀 프로젝트

| 항목 | 내용 |
| :--- | :--- |
| **학번** | 2026100753|
| **이름** | 싱프라쉬나 |
| **소속** | 한국기술교육대학교 |
| **팀** | 3조 |
| **담당 역할** | 텔레그램 알림 모듈(`notifier.py`) 구현, 메인 파이프라인(`main.py`) 통합 및 예외 처리, 환경 변수(`.env`) 보안 구성 |
| **개발 언어** | Python |
| **주요 기술** | 기상청/에어코리아 API, LLM API, Telegram Bot API, `schedule`, `python-dotenv` |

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
매일 정해진 시간(오전 07:30)에 전체 파이프라인을 실행하여 코디 추천 결과를 텔레그램 채팅방으로 발송합니다.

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
실행 후 스케줄러가 백그라운드에서 대기하며 매일 오전 07:30에 날씨 조회, 코디 추천 생성, 텔레그램 발송 순서로 자동 실행됩니다.

---

## 3. 중요하게 구현한 부분

본 프로젝트에서 제가 맡은 핵심 영역은 **텔레그램 알림 모듈(`notifier.py`) 구현**과 **전체 자동화 파이프라인(`main.py`) 통합 및 안정성 확보**입니다. 각 모듈이 따로 동작하는 수준을 넘어, 실제 운영 환경에서 정해진 시간에 오류 없이 데이터를 전달하고 메시지를 발송할 수 있도록 연결하는 데 중점을 두었습니다.

### ① 텔레그램 알림 전송 모듈 (`notifier.py`)
* **구조화된 메시지 포맷팅:** AI 코디 추천 결과와 기상·대기질 정보를 모바일 텔레그램 채팅방에서도 한눈에 파악할 수 있도록 항목별로 정리해 발송하도록 구현했습니다. 기온, 미세먼지 상태, 추천 의상 조합, 외출 시 유의점/준비물 등이 읽기 쉽게 구분되도록 구성해 매일 아침 빠르게 확인할 수 있게 했습니다.
* **Telegram Bot API 연동 및 보안 관리:** `TELEGRAM_BOT_TOKEN`과 `TELEGRAM_CHAT_ID` 같은 민감한 인증 정보를 소스 코드에 직접 적지 않고 `.env` 환경 변수로 분리해 불러오도록 구성했습니다. 이를 통해 저장소에 비밀키가 노출되는 위험을 줄이고 팀원 간 설정 관리도 깔끔하게 유지했습니다.

### ② 파이프라인 통합 및 실행 흐름 제어 (`main.py`)
* **모듈 간 데이터 흐름 연결:** `weather.py`에서 수집·정제한 기상 및 대기질 데이터를 `recommendation.py`에 전달해 코디 추천 프롬프트/생성에 활용하고, 도출된 최종 추천 결과를 `notifier.py`로 넘겨 텔레그램으로 전송하는 일련의 실행 흐름을 하나로 통합했습니다.
* **스케줄 기반 자동 실행 및 예외 처리:** 매일 지정된 시각(오전 07:30)에 파이프라인이 자동으로 동작하도록 스케줄링 구조를 갖추고, 외부 API 호출 지연이나 네트워크 일시 오류, 데이터 누락 등 예기치 못한 상황이 발생하더라도 전체 프로세스가 갑작스럽게 중단되지 않도록 예외 처리를 적용했습니다.
* **협업 인터페이스 정렬:** 팀원들이 각각 구현한 기상 수집, AI 추천 로직과 알림 발송 모듈이 매끄럽게 맞물리도록 입출력 데이터 구조와 호출 순서를 맞추며 통합 테스트를 진행했습니다.

---

## 4. 느낀 점 및 향후 수정할 부분

### ① 협업 및 인터페이스 일치의 중요성
팀원들과 모듈을 나누어 개발할 때 각 함수의 반환값 형식과 키 구조를 사전에 명확히 합의하는 것이 통합 단계의 오류를 줄이는 핵심이라는 점을 배웠습니다.

### ② 환경 변수 관리 및 GitHub 협업 경험
`.env`를 활용한 민감 정보 분리와 팀 저장소(`Autofit_teamproject`)에서의 브랜치·PR 기반 협업 과정을 직접 경험하며 실무적인 개발 워크플로우를 익혔습니다.

### ③ 향후 수정할 부분
사용자별 선호 스타일과 거주 지역 좌표를 반영한 개인화 추천 기능을 추가하고, 정해진 스케줄 시간을 기다리지 않고 명령줄 인자로 즉시 테스트할 수 있는 CLI 실행 옵션을 보완하고 싶습니다.

---

## 5. 참고 자료 및 소스 코드

* **팀 프로젝트 GitHub 저장소:** https://github.com/hwangjh0220/Autofit_teamproject
* **개인 정리 GitHub 저장소:** https://github.com/prashnaraa-byte/3teamkodifinalsubmission
* **메인 실행 파일 (`main.py`):** https://github.com/hwangjh0220/Autofit_teamproject/blob/main/main.py
* **기상/대기질 수집 모듈 (`weather.py`):** https://github.com/hwangjh0220/Autofit_teamproject/blob/main/weather.py
* **AI 코디 추천 모듈 (`recommendation.py`):** https://github.com/hwangjh0220/Autofit_teamproject/blob/main/recommendation.py
* **텔레그램 알림 모듈 (`notifier.py`):** https://github.com/hwangjh0220/Autofit_teamproject/blob/main/notifier.py

본 저장소는 창의적 공학설계(AD) 3조 팀 프로젝트에서 제가 담당한 부분을 정리한 개인 프로젝트 소개 페이지입니다.  
전체 프로젝트 소스 코드는 위의 **팀 프로젝트 GitHub 저장소**에서 확인할 수 있습니다.