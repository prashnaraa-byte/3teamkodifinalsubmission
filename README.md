# 🧥 WearCast (Autofit) — 날씨 및 미세먼지 기반 AI 코디 추천 텔레그램 봇

```text
+------------------------------------------------------------------------------+
|  PROJECT & SUBMISSION SUMMARY                                                |
+------------------------------------------------------------------------------+
|  Project Name : WearCast (Autofit) - Automated Morning Outfit AI Assistant   |
|  Repository   : https://github.com/prashnaraa-byte/3teamkodifinalsubmission  |
|  Team         : 3조 (Team 3)                                                 |
|  My Role      : Telegram Notification Module (notifier.py) & Pipeline Lead     |
|  Tech Stack   : Python, OpenAI / LLM API, KMA Weather API, AirKorea API,     |
|                 Telegram Bot API, schedule, python-dotenv                    |
+------------------------------------------------------------------------------+
```

```text
+------------------------------------------------------------------------------+
|  SYSTEM PIPELINE ARCHITECTURE                                                |
+------------------------------------------------------------------------------+
|                                                                              |
|   [weather.py]              [recommendation.py]           [notifier.py]      |
|  기상청 & 에어코리아  --->   수집된 기상 데이터 기반   --->  텔레그램 봇 API를   |
|  실시간 날씨·미세먼지         LLM 맞춤형 의상 조합 &        통한 단체방 자동     |
|  데이터 수집 & 정제          외출 팁 생성                  메시지 발송          |
|                                      ^                           ^           |
|                                      +------ [main.py] ----------+           |
|                                     (매일 07:30 스케줄링 & 예외 처리)         |
+------------------------------------------------------------------------------+
```

---

## 1. 프로젝트 소개 (Project Overview)

**WearCast**는 매일 아침 바쁜 대학생 및 직장인이 일기예보와 미세먼지 수치를 일일이 확인하고 옷을 고르는 번거로움을 줄이기 위해 개발한 **자동화 아침 루틴 AI 서비스**입니다.

### ✨ 핵심 기능
1. **실시간 기상/대기질 수집 (`weather.py`):** 기상청 및 에어코리아 공공데이터 API를 통해 기온, 강수확률, 풍속, 미세먼지($PM_{10}$), 초미세먼지($PM_{2.5}$) 데이터를 수집합니다.
2. **AI 맞춤형 코디 추천 (`recommendation.py`):** 수집된 날씨 데이터를 바탕으로 LLM(AI)이 현재 날씨에 가장 적합한 의상 조합과 외출 팁을 생성합니다.
3. **자동 스케줄링 및 텔레그램 알림 (`main.py`, `notifier.py`):** 매일 정해진 시간(오전 07:30)에 전체 파이프라인을 자동 실행하여 팀원들의 텔레그램 단체방으로 코디 추천 결과를 발송합니다.

---

## 2. 프로그램 실행 방법 (How to Run)

### ① 저장소 클론 및 패키지 설치
```bash
git clone https://github.com/prashnaraa-byte/3teamkodifinalsubmission.git
cd 3teamkodifinalsubmission
pip install requests schedule python-dotenv
```

### ② 환경 변수 설정 (`.env`)
프로젝트 루트 경로에 `.env` 파일을 생성하고 발급받은 API 키와 텔레그램 봇 정보를 입력합니다. *(보안을 위해 `.env` 파일은 GitHub에 업로드하지 않습니다.)*
```env
WEATHER_API_KEY=your_kma_api_key
AIRKOREA_API_KEY=your_airkorea_api_key
OPENAI_API_KEY=your_llm_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=-5431637326
```

### ③ 프로그램 실행
* **정기 스케줄러 실행 (매일 오전 07:30 자동 발송):**
  ```bash
  python3 main.py
  ```
* **즉시 1회 테스트 실행 (대기 없이 파이프라인 즉시 검증):**
  ```bash
  python3 -c "from main import job_pipeline; job_pipeline()"
  ```

---

## 3. 담당 역할 및 중요하게 생각하는 구현 부분 (My Contribution)

저는 본 프로젝트에서 **텔레그램 알림 모듈(`notifier.py`) 개발**과 **전체 실행 파이프라인(`main.py`) 통합**을 담당했습니다.

### ① 텔레그램 알림 전송 모듈 (`notifier.py`)
* **가독성 중심의 메시지 포맷팅 & 단체방 연동:** 텔레그램 봇이 팀 단체방에 초대된 뒤 `getUpdates`로 확인한 Chat ID(`-5431637326`)를 활용하여, 기온·미세먼지 등급·추천 상·하의·외출 준비물이 한눈에 들어오도록 구조화된 알림 메시지를 `sendMessage` POST 요청으로 전송했습니다.
* **보안 관리:** `python-dotenv`를 적용해 봇 토큰(`TELEGRAM_BOT_TOKEN`)과 채팅방 ID(`TELEGRAM_CHAT_ID`)가 소스 코드에 하드코딩되지 않고 `.env`로 분리되도록 설계했습니다.

```python
import os
import requests

def send_telegram_alert(message: str):
    token = os.getenv("TELEGRAM_BOT_TOKEN")
    chat_id = os.getenv("TELEGRAM_CHAT_ID")

    if not token or not chat_id:
        print("텔레그램 토큰 또는 채팅 ID가 설정되지 않았습니다.")
        return

    url = f"https://api.telegram.org/bot{token}/sendMessage"
    response = requests.post(url, json={"chat_id": chat_id, "text": message})
    response.raise_for_status()
```

### ② 모듈 간 파이프라인 통합 및 예외 처리 (`main.py`)
* **안정적인 데이터 흐름 연결:** `weather.py` $\rightarrow$ `recommendation.py` $\rightarrow$ `notifier.py`로 이어지는 실행 순서를 `job_pipeline()` 함수로 통합했습니다.
* **API 장애 대응 예외 처리:** 공공데이터 API 응답 지연이나 네트워크 오류가 발생하더라도 전체 스케줄러 프로세스가 비정상 종료되지 않도록 `try-except` 예외 처리를 적용했습니다.

---

## 4. 느낀 점 및 향후 수정할 부분 (Reflection & Future Work)

### 💡 느낀 점
* 각 팀원이 개별적으로 개발한 모듈을 `main.py`에서 하나로 연결하는 과정에서 **사전에 함수명과 입출력 데이터 형식을 명확히 합의하는 것**이 협업의 핵심이라는 점을 체감했습니다.
* `.env` 파일을 통한 환경 변수 분리와 GitHub 브랜치·PR 기반 협업을 직접 경험하며 실무적인 개발 워크플로우를 익힐 수 있었습니다.

### 🚀 향후 개선할 부분
* **개인화 추천 기능 추가:** 현재는 단체 채팅방에 공통 코디를 발송하지만, 향후에는 사용자별 선호 스타일(캐주얼, 포멀 등)과 거주 지역 좌표를 DB에 저장해 개인 맞춤형 메시지를 발송하도록 확장하고 싶습니다.
* **일회성 테스트 CLI 옵션 추가:** 매번 파이프라인 코드를 수정하거나 인라인 명령어를 치지 않고 `python3 main.py --now`처럼 실행 인자(Argument)만으로 즉시 테스트할 수 있도록 CLI 기능을 개선할 예정입니다.