# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

Samsung Members 앱(`com.samsung.android.voc`) Android UI 자동화 테스트 프레임워크.  
Appium + Claude Vision AI 기반으로 시나리오를 실행하고, 실패 시 AI가 자동 복구합니다.

**기본 시나리오**: 커뮤니티 탭 → 게시글 작성 → 게시 확인 → 삭제

---

## 주요 명령어

### 환경 설정

```bash
pip install Appium-Python-Client selenium flask mcp anthropic

# Appium 서버 실행 (별도 터미널)
appium

# ADB 연결 확인
adb devices
```

### UI 맵 수집 (최초 1회 또는 앱 업데이트 시)

```bash
# 실시간 수집 (Appium 필요)
python app_scanner.py "삼성멤버스"

# Inspector XML이 있을 때 (더 정확)
# 1. Appium Inspector로 각 화면 XML 저장
# 2. inspector_dumps/com.samsung.android.voc.xml 에 저장
# 3. 아래 명령 재실행
python app_scanner.py "삼성멤버스"
```

### 테스트 실행

```bash
# 특정 시나리오
python run_app.py com.samsung.android.voc community_post_and_delete

# 전체 시나리오
python run_app.py com.samsung.android.voc all
```

### 웹 대시보드

```bash
python server.py
# → http://localhost:5000
```

### Claude Code MCP 직접 제어

```bash
cd /Users/becktae/project/SMembersTest
claude  # .mcp.json 자동 인식 → smembers-test MCP 연결
```

Claude에게 자연어로 지시:
```
"삼성 멤버스 커뮤니티 테스트 실행해줘"
"테스트 실패 원인 분석해줘"
"글쓰기 버튼을 화면에서 찾아줘"
```

---

## 아키텍처

```
SMembersTest
│
├── 📱 Android 단말 (ADB 연결)
│       └── com.samsung.android.voc (Samsung Members)
│
├── 🔧 Appium Server (http://127.0.0.1:4723)
│       └── UiAutomator2 드라이버
│
├── 🗺  UI 맵
│   ├── app_scanner.py       앱 이름 → 패키지 탐색 → XML 수집 → ui_map 저장
│   └── ui_maps/
│       └── com.samsung.android.voc.json   (elements + scenarios)
│
├── 🏃 테스트 실행
│   ├── run_app.py           ui_map 기반 시나리오 러너 + AI 자동 복구
│   └── result_log.json      실행 결과
│
├── 🤖 AI / MCP 레이어
│   ├── mcp_server.py        MCP 서버 (17개 툴) — Claude가 직접 호출
│   ├── ai_helper.py         Claude Vision (claude-haiku-4-5) 래퍼
│   └── .mcp.json            MCP 자동 연결 설정
│
└── 🌐 웹 대시보드
    ├── server.py            Flask + SSE 실시간 스트림
    └── dashboard.html       테스트 컨트롤 + 결과 시각화
```

### 데이터 흐름

```
run_app.py
  → ui_maps/com.samsung.android.voc.json 로드
  → Appium 연결
  → 시나리오 스텝 순차 실행
      실패 시: 스크린샷 + XML dump + logcat 수집
             → ai_helper.analyze_test_failure() 호출
             → AI 복구 좌표로 tap() 재시도
  → result_log.json 저장
```

---

## ui_map 구조

`ui_maps/com.samsung.android.voc.json`의 핵심 구조:

```json
{
  "elements": {
    "tab_community": { "content_desc": "커뮤니티", "verified": false },
    "btn_write_post": { "content_desc": "글쓰기", "verified": false },
    "input_post_content": { "resource_id": "...id/et_content", "verified": false },
    "btn_submit_post": { "text": "등록", "verified": false },
    "btn_my_post_options": { "content_desc": "더보기", "verified": false },
    "btn_delete_post": { "text": "삭제", "verified": false },
    "btn_confirm_delete": { "resource_id": "android:id/button1", "verified": false }
  },
  "scenarios": [
    { "id": "community_post_and_delete", "steps": [...] }
  ]
}
```

**중요**: 현재 모든 element는 `verified: false` (추정값). 실제 기기에서 `app_scanner.py` 또는 Appium Inspector로 검증 필요.

element 탐색 우선순위: `resource_id` → `xpath` → `content_desc` → `text` → `bounds`

---

## 지원 시나리오 액션

| 액션 | 설명 |
|------|------|
| `launch` | 앱 강제 종료 후 재실행 |
| `wait` | `ms` 밀리초 대기 |
| `click` | element 탐색 후 클릭 |
| `input_text` | element 탐색 후 `text` 필드 값 입력 |
| `scroll_click` | UIScrollable 스크롤 후 탭 |
| `verify_screen` | 크래시 다이얼로그 감지 |

---

## 실패 아티팩트

스텝 실패 시 자동 저장 (`.gitignore` 제외):

| 파일 | 내용 |
|------|------|
| `error_HHMMSS.png` | 실패 순간 스크린샷 |
| `error_HHMMSS.xml` | 화면 element XML dump |
| `error_HHMMSS.logcat.txt` | ADB logcat 필터 로그 |

---

## element 검증 방법

1. Appium Inspector 실행 → Samsung Members 앱 연결
2. 각 화면(커뮤니티, 글쓰기, 더보기메뉴, 삭제다이얼로그)에서 XML 저장
3. `inspector_dumps/com.samsung.android.voc.xml` 에 저장 (여러 화면은 `<!-- next_screen -->` 구분자로 합치기)
4. `python app_scanner.py "삼성멤버스"` 재실행 → verified element 수 증가
