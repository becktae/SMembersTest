# Samsung Members Test — Android UI 자동화 + AI/MCP

Samsung Members 앱(`com.samsung.android.voc`)을 대상으로 UI 요소를 자동 수집하고, 시나리오 기반 테스트를 실행하며, 실패 시 Claude Vision AI가 자동 복구하는 자동화 프레임워크입니다.  
Claude Code MCP를 통해 AI가 테스트 인프라를 직접 제어합니다.

**기본 시나리오**: 커뮤니티 탭 → 게시글 작성 → 게시 확인 → 삭제

---

## 시스템 구조

```
SMembersTest
│
├── 📱 Android 단말 (ADB 연결)
│       └── com.samsung.android.voc (Samsung Members)
│
├── 🔧 Appium Server (http://127.0.0.1:4723)
│       └── UiAutomator2 드라이버 → 앱 조작 / XML dump
│
├── 🗺  UI 맵 수집
│   ├── app_scanner.py       앱 이름 → 패키지 탐색 → XML 수집 → ui_map 저장
│   └── ui_maps/
│       └── com.samsung.android.voc.json
│
├── 🏃 테스트 실행
│   ├── run_app.py           ui_map 기반 범용 시나리오 러너
│   │                         └── 실패 시 AI 자동 분석 + 복구 재시도
│   └── result_log.json      실행 결과 (자동 생성)
│
├── 🤖 AI / MCP 레이어
│   ├── mcp_server.py        MCP 서버 — Claude가 직접 호출하는 17개 툴
│   ├── ai_helper.py         Claude Vision API — 스크린샷 분석 / 좌표 탐색
│   └── .mcp.json            Claude Code MCP 자동 연결 설정
│
└── 🌐 웹 대시보드
    ├── server.py            Flask 서버 (REST API + SSE 실시간 스트림)
    └── dashboard.html       테스트 컨트롤 + 결과 시각화
```

---

## AI / MCP 연동 구조

```
사용자: "커뮤니티 게시글 작성 테스트 실행해줘"
    │
    ▼
Claude Code (MCP Client)
    │  .mcp.json 으로 자동 연결
    ▼
mcp_server.py (MCP Server)
    ├── list_apps()               → ui_maps/ 앱·시나리오 목록
    ├── run_test(package)         → run_app.py 실행
    ├── connect_device()          → Appium 세션 생성
    ├── take_screenshot()         → 현재 화면 캡처
    ├── get_page_source()         → XML dump 조회
    ├── tap(x, y)                 → 좌표 탭
    ├── input_text(...)           → 텍스트 입력
    ├── analyze_failure_with_ai() → Claude Vision 실패 분석
    ├── find_element_on_screen()  → 화면에서 element 좌표 탐색
    └── update_ui_map_element()   → 복구 좌표를 ui_map에 영구 저장
```

### 테스트 실패 시 AI 자동 복구 흐름

```
element 탐색 실패
    │
    ├── 📸 스크린샷 저장          error_HHMMSS.png
    ├── 🗂  XML dump 저장          error_HHMMSS.xml
    ├── 📋 ADB logcat 수집         error_HHMMSS.logcat.txt
    │       └── 필터: 패키지명 · AndroidRuntime · FATAL · ANR · Exception
    │
    ├── 🤖 Claude Vision 호출 (claude-haiku-4-5)
    │       ├── 스크린샷 (이미지)
    │       ├── XML element 구조   ← 화면에 무엇이 있는지
    │       ├── logcat 크래시 로그 ← 앱 내부 에러 원인
    │       │
    │       ├── 현재 화면 상태 파악
    │       ├── 실패 원인 분석 (logcat·XML 근거 포함)
    │       └── 복구 좌표 제안
    │
    ├── 🎯 AI 제안 좌표로 tap() 재시도
    │
    └── ✅ 복구 성공 → PASS로 자동 전환
        (실패 시 ERROR 로그 + ai_analysis 기록)
```

---

## 파일 구성

| 파일 | 역할 |
|------|------|
| `app_scanner.py` | 앱 이름으로 패키지 탐색 + XML 수집 + ui_map 생성 |
| `run_app.py` | ui_map 기반 범용 시나리오 실행기 + AI 자동 복구 |
| `mcp_server.py` | **MCP 서버** — Claude가 직접 호출하는 17개 툴 |
| `ai_helper.py` | **Claude Vision API** 래퍼 — 스크린샷/XML/logcat 종합 분석 |
| `.mcp.json` | Claude Code MCP 자동 연결 설정 |
| `.env.example` | 환경변수 템플릿 |
| `server.py` | Flask 웹 서버 (REST API + SSE 실시간 스트림) |
| `dashboard.html` | 테스트 컨트롤 + 결과 시각화 대시보드 |
| `ui_maps/` | 앱별 UI 맵 JSON |
| `inspector_dumps/` | Appium Inspector 내보내기 XML (로컬 전용) |

---

## MCP 툴 목록 (17개)

| 카테고리 | 툴 | 설명 |
|---------|----|------|
| 조회 | `list_apps` | 테스트 가능한 앱 + 시나리오 목록 |
| 조회 | `get_ui_map` | 특정 앱 ui_map 전체 조회 |
| 조회 | `get_test_result` | 마지막 테스트 결과 |
| 실행 | `run_test` | 시나리오 실행 + 결과 반환 |
| Appium | `connect_device` | 기기 Appium 세션 생성 |
| Appium | `disconnect_device` | 세션 종료 |
| Appium | `launch_app` | 앱 강제 종료 후 재실행 |
| Appium | `take_screenshot` | 현재 화면 캡처 |
| Appium | `get_page_source` | 화면 XML dump |
| Appium | `tap` | 좌표 탭 |
| Appium | `swipe_up` | 위로 스크롤 |
| Appium | `click_element` | resource_id/xpath/content_desc로 클릭 |
| Appium | `input_text` | resource_id/xpath/content_desc로 텍스트 입력 |
| AI 분석 | `analyze_screenshot_with_ai` | 스크린샷 자유 질문 분석 |
| AI 분석 | `analyze_failure_with_ai` | 실패 원인 + 복구 좌표 제안 |
| AI 분석 | `find_element_on_screen` | 화면에서 element 좌표 탐색 |
| ui_map | `update_ui_map_element` | element 필드 수정 (AI 복구 좌표 영구 저장) |

---

## 빠른 시작

### 1. 사전 요구사항

```bash
pip install Appium-Python-Client selenium flask mcp anthropic

# Appium 서버 실행
appium

# Android 단말 ADB 연결 확인
adb devices
```

### 2. 환경변수 설정

```bash
cp .env.example .env
# .env 파일에 ANTHROPIC_API_KEY 입력
export ANTHROPIC_API_KEY="sk-ant-..."
export ANDROID_HOME="/Users/<user>/Library/Android/sdk"
```

### 3. UI 맵 수집

```bash
python app_scanner.py "삼성멤버스"
# → ui_maps/com.samsung.android.voc.json 갱신
```

> **정확도 향상**: Appium Inspector에서 각 화면 XML을 `inspector_dumps/com.samsung.android.voc.xml`에 저장한 뒤 재실행하면 `verified` element 수가 증가합니다.

### 4. 테스트 실행

```bash
# 커뮤니티 게시글 작성→확인→삭제
python run_app.py com.samsung.android.voc community_post_and_delete

# 전체 시나리오
python run_app.py com.samsung.android.voc all
```

### 5. 웹 대시보드

```bash
python server.py
# → http://localhost:5000
```

### 6. Claude Code에서 MCP로 직접 제어

```bash
cd /path/to/SMembersTest
claude  # .mcp.json 자동 인식 → smembers-test MCP 연결
```

Claude에게 자연어로 지시:
```
"삼성 멤버스 커뮤니티 테스트 실행해줘"
"테스트 실패 원인 분석해줘"
"글쓰기 버튼을 화면에서 찾아줘"
```

또는 슬래시 커맨드:
```
/SMembers
/SMembers community_post_and_delete
```

---

## 테스트 시나리오

### community_post_and_delete

커뮤니티 탭에서 테스트 게시글을 작성하고, 게시 완료 후 삭제합니다.

| 단계 | 액션 | 설명 |
|------|------|------|
| 01 | `launch` | Samsung Members 앱 재실행 |
| 02 | `wait` | 앱 초기 로딩 대기 (2500ms) |
| 03 | `click` | 커뮤니티 탭 탭 |
| 04 | `wait` | 커뮤니티 화면 로딩 대기 |
| 05 | `verify_screen` | 크래시 없음 확인 |
| 06 | `click` | 글쓰기 버튼 탭 |
| 07 | `wait` | 글쓰기 화면 로딩 대기 |
| 08 | `input_text` | 게시글 내용 입력 |
| 09 | `click` | 등록 버튼 탭 |
| 10 | `wait` | 게시 처리 대기 (3000ms) |
| 11 | `verify_screen` | 게시 후 화면 정상 확인 |
| 12 | `click` | 첫 번째 게시글 더보기 버튼 탭 |
| 13 | `click` | 삭제 메뉴 탭 |
| 14 | `click` | 삭제 확인 버튼 탭 |
| 15 | `verify_screen` | 삭제 완료 확인 |

---

## 지원 액션 (시나리오 JSON)

| 액션 | 설명 |
|------|------|
| `launch` | 앱 강제 종료 후 재실행 |
| `wait` | `ms` 밀리초 대기 |
| `click` | element 탐색 후 클릭 (resource_id → xpath → content_desc → text → bounds 순) |
| `input_text` | element 탐색 후 `text` 필드 값 입력 |
| `scroll_click` | UIScrollable 스크롤 후 탭 |
| `verify_screen` | 크래시 다이얼로그 감지 |

---

## 실패 시 수집 아티팩트

테스트 스텝이 실패하면 아래 3가지 파일을 자동 저장합니다 (`.gitignore` 제외).

| 파일 | 내용 |
|------|------|
| `error_HHMMSS.png` | 실패 순간 화면 스크린샷 |
| `error_HHMMSS.xml` | 화면 전체 element 구조 (XML dump) |
| `error_HHMMSS.logcat.txt` | ADB logcat — 앱 크래시·ANR·Exception 필터 |

---

## 결과 형식

```json
{
  "scenario_id": "community_post_and_delete",
  "result": "PASS",
  "ai_invoked": false,
  "summary": { "total": 15, "pass": 15, "fail": 0, "error": 0 },
  "elapsed_seconds": 35,
  "steps": [
    {
      "seq": 8,
      "action": "input_text",
      "desc": "게시글 내용 입력",
      "status": "PASS",
      "detail": "텍스트 입력 완료 (xpath=...)"
    }
  ]
}
```

AI 복구 시 step에 `screenshot` · `xml_dump` · `logcat` · `ai_analysis` 필드 추가:

```json
{
  "status": "PASS",
  "detail": "AI 복구 성공 — tap(540, 1420)",
  "ai_analysis": {
    "screen_state":   "글쓰기 화면, 내용 입력란 하단에 위치",
    "failure_reason": "resource_id 불일치 — 앱 업데이트로 변경됨",
    "recovery":       "화면 중앙 입력 영역 탭",
    "coordinates":    [540, 1420]
  }
}
```

| result | 의미 |
|--------|------|
| `PASS` | 전체 시나리오 성공 |
| `FAIL` | 화면 검증 실패 (크래시 감지) |
| `ERROR` | element 미탐색 — 아티팩트 3종 저장 + AI 복구 시도 후 기록 |

---

## element 검증 방법

현재 `ui_maps/com.samsung.android.voc.json`의 element는 모두 `verified: false` (추정값)입니다.

1. Appium Inspector 실행 → Samsung Members 앱 연결
2. 각 화면(커뮤니티, 글쓰기, 더보기 메뉴, 삭제 다이얼로그)에서 File → Save XML
3. `inspector_dumps/com.samsung.android.voc.xml` 에 저장  
   (여러 화면은 `<!-- next_screen -->` 구분자로 이어붙이기)
4. `python app_scanner.py "삼성멤버스"` 재실행 → `verified: true` element 수 증가
