# WearCast (Autofit) — 날씨 및 미세먼지 기반 AI 코디 추천 텔레그램 봇

**창의적 공학설계(AD) — 3조 팀 프로젝트**

| 항목 | 내용 |
| :--- | :--- |
| **학번** | `[학번 입력]` |
| **이름** | `[이름 입력 (Prashna)]` |
| **소속** | 한국기술교육대학교 |
| **팀** | 3조 |
| **담당 역할** | 텔레그램 알림 모듈(`notifier.py`) 개발, 전체 파이프라인(`main.py`) 통합 및 예외 처리 |
| **개발 언어** | Python |
| **주요 기술** | OpenAI / LLM API, 기상청·에어코리아 공공데이터 API, Telegram Bot API, `schedule`, `python-dotenv`, Git, GitHub |

**개인 제출 GitHub 저장소:**  
https://github.com/prashnaraa-byte/3teamkodifinalsubmission

**팀 GitHub 저장소:**  
`[팀 전체 GitHub 저장소 링크 입력 (해당 시)]`

---

## 1. 프로젝트 소개

**WearCast (Autofit)**는 매일 아침 바쁜 대학생 및 직장인이 일기예보와 미세먼지 수치를 일일이 확인하고 날씨에 맞는 옷차림을 고민하는 번거로움을 줄이기 위해 개발한 **자동화 아침 루틴 AI 코디 추천 텔레그램 봇**입니다.

### ① 기획 배경 및 목적
* 기온, 강수확률, 풍속, 미세먼지($PM_{10}$), 초미세먼지($PM_{2.5}$) 정보를 여러 앱에서 따로 확인해야 하는 불편함을 해결합니다.
* 수집된 실시간 기상·대기질 데이터를 AI(LLM)로 분석하여 즉각적인 의상 조합과 외출 준비물(우산, 마스크, 외투 등)을 제안합니다.

### ② 핵심 기능 요약
* **실시간 기상 및 대기질 수집 (`weather.py`):** 기상청 및 에어코리아 공공데이터 API를 호출해 최신 기온, 강수확률, 풍속, 미세먼지 수치를 수집 및 정제합니다.
* **AI 맞춤형 코디 및 외출 팁 생성 (`recommendation.py`):** 수집된 날씨 데이터를 프롬프트로 구성해 LLM이 현재 날씨 조건에 최적화된 상·하의·외투 조합과 외출 팁을 생성합니다.
* **자동 스케줄링 및 텔레그램 단체 알림 (`main.py`, `notifier.py`):** 매일 정해진 시각(오전 07:30)에 전체 파이프라인을 자동 실행하여 팀원들이 참여하는 텔레그램 단체방으로 코디 추천 결과를 발송합니다.

---

## 2. 프로그램 실행 방법

### ① 저장소 클론 및 필수 패키지 설치
```bash
git clone https://github.com/prashnaraa-byte/3teamkodifinalsubmission.git
cd 3teamkodifinalsubmission
pip install requests schedule python-dotenv openai
```

### ② 환경 변수 설정 (`.env`)
프로젝트 루트 디렉터리에 `.env` 파일을 생성하고 발급받은 API 키와 텔레그램 봇 정보를 입력합니다. (`*.env` 파일은 보안 유지를 위해 Git 저장소에 업로드하지 않습니다.)

```env
WEATHER_API_KEY=발급받은_기상청_API_키
AIRKOREA_API_KEY=발급받은_에어코리아_API_키
OPENAI_API_KEY=발급받은_AI_API_키
TELEGRAM_BOT_TOKEN=발급받은_텔레그램_봇_토큰
TELEGRAM_CHAT_ID=-5431637326
```

### ③ 프로그램 실행
* **정기 스케줄러 실행 (매일 오전 07:30 자동 발송):**
  ```bash
  python3 main.py
  ```
* **즉시 1회 테스트 실행 (스케줄 대기 없이 파이프라인 즉시 검증):**
  ```bash
  python3 -c "from main import job_pipeline; job_pipeline()"
  ```

---

## 3. 담당 역할 및 중요하게 생각하는 구현 부분

저는 3조 팀 프로젝트에서 **텔레그램 알림 모듈(`notifier.py`) 구현**과 **각 팀원의 모듈을 하나의 흐름으로 연결하는 파이프라인 통합(`main.py`)**을 담당했습니다.

### ① Telegram Bot API 연동 및 그룹 채팅방 브로드캐스팅 (`notifier.py`)
* 텔레그램 봇을 팀 단체 채팅방에 초대한 뒤 `getUpdates` 응답을 통해 단체방 고유 Chat ID(`-5431637326`)를 확인하고, `sendMessage` POST 요청으로 추천 코디 메시지가 단체방에 안정적으로 전송되도록 구현했습니다.
* 봇 토큰과 채팅방 ID가 소스 코드에 노출되지 않도록 `os.getenv()`를 통해 `.env` 환경 변수에서 분리하여 로드했습니다.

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

### ② 모듈 간 데이터 파이프라인 통합 및 예외 처리 (`main.py`)
* `weather.py` → `recommendation.py` → `notifier.py` 순서로 데이터가 전달되는 실행 흐름을 `job_pipeline()` 함수로 통합했습니다.
* 외부 공공데이터 API 응답 지연이나 네트워크 오류가 발생하더라도 전체 스케줄러 프로세스가 비정상 종료되지 않도록 `try-except` 예외 처리를 적용해 서비스 안정성을 높였습니다.

---

## 4. 느낀 점 및 향후 수정할 부분

### ① 협업 및 인터페이스 설계의 중요성 체감
각 팀원이 개별적으로 개발한 모듈을 `main.py`에서 하나로 연결하는 과정에서, 개발 초기부터 함수명과 입출력 데이터 형식(Dictionary 키 구조 등)을 명확히 합의하는 것이 협업의 속도와 안정성을 좌우한다는 점을 깊이 느꼈습니다.

### ② 개인화 추천 기능 확장
현재는 그룹 채팅방에 동일한 공통 코디 메시지를 발송하고 있으나, 향후에는 사용자별 선호 스타일(캐주얼, 포멀 등)과 거주 지역 좌표를 데이터베이스에 저장해 개인 맞춤형 코디를 발송하도록 확장하고 싶습니다.

### ③ 오류 처리 및 재시도 로직 고도화
공공데이터 API나 LLM API 호출이 일시적으로 실패할 경우 즉시 종료되지 않고 일정 간격으로 재시도(Retry)하거나 관리자에게 오류 알림을 전송하는 기능을 추가하여 안정성을 높이고 싶습니다.

### ④ 실행 인자(CLI) 옵션 및 사용성 개선
테스트할 때마다 파이썬 인라인 명령어를 입력하는 대신 `python3 main.py --now`와 같이 실행 인자(Argument)만으로 즉시 테스트 발송을 수행할 수 있도록 CLI 인터페이스를 개선할 예정입니다.

---

## 5. 참고 자료 및 소스 코드

* [개인 제출 GitHub 저장소](https://github.com/prashnaraa-byte/3teamkodifinalsubmission)
* 텔레그램 알림 모듈 — `notifier.py`
* 메인 스케줄러 및 파이프라인 — `main.py`
* 기상 및 미세먼지 수집 모듈 — `weather.py`
* AI 코디 추천 모듈 — `recommendation.py`

본 저장소는 창의적 공학설계(AD) 3조 팀 프로젝트에서 제가 담당한 부분과 전체 프로젝트 요약을 정리한 개인 프로젝트 소개 페이지입니다.