# PC TeamRoom Manager

PC방 팀룸 예약 및 대기열 관리 시스템 | C Programming 기말 프로젝트 (개인)

## 프로젝트 목적

일반 좌석 관리 프로그램을 대체하는 대신, 단체 손님의 팀룸 대기 순서와 호출을 별도로 관리하는 도구를 구현한다. 팀룸이 만실일 때 대기번호를 발급하고, 빈 방이 생기면 먼저 기다린 팀을 호출해 순서 누락이나 중복 배정을 줄이는 것이 목표다.

## 주요 기능

- 팀룸 2개(각 5인실)의 상태 조회: 빈 방 / 호출·확보 / 이용 중
- 팀 이름과 인원(2~5명)을 입력해 대기번호 발급(최대 대기 30팀)
- FIFO(선입선출) 방식으로 빈 팀룸 발생 시 다음 팀 자동 호출
- 호출된 번호를 확인한 뒤 입실 처리, 퇴실 시 다음 팀 호출
- 대기 취소 또는 호출 취소(노쇼) 처리 후 순서 유지
- 이용 완료 팀 수, 현재 대기 팀 수 조회 및 잘못된 입력 검증

## 실행 방법

### GCC (Windows / Linux / macOS)

저장소를 내려받고 프로젝트 루트에서 실행한다. GCC가 설치되어 있어야 한다.

```bash
gcc -std=c11 -Wall -Wextra src/main.c -o teamroom
```

Linux/macOS: `./teamroom`  
Windows PowerShell: `./teamroom.exe` (또는 `gcc -std=c11 -Wall -Wextra src/main.c -o teamroom.exe`로 명시)

### Visual Studio 2022 (Windows)

1. 빈 C++ 프로젝트를 생성하고 기존 항목으로 `src/main.c`를 추가한다.
2. 프로젝트 속성의 C/C++ > 명령줄 > 추가 옵션에 `/utf-8`을 입력한다. C 언어 표준은 C11 이상으로 설정한다.
3. Ctrl+F5로 실행한다. 소스 파일 확장자는 반드시 `.c`를 유지한다.

## 실행 화면

### 1. 두 팀룸 만실 및 대기열

![팀룸 현황](screenshots/screen1.png)

### 2. 퇴실 시 다음 팀 자동 호출

![자동 호출](screenshots/screen2.png)

이미지는 실제 콘솔 실행 기록을 읽기 좋게 렌더링한 것이다. 원본 출력은 [demo_log.txt](docs/demo_log.txt)에 있다.

## 프로그램 구조 및 사용한 C 문법

| 문법 | 적용 |
|---|---|
| 변수, 자료형, 연산자 | 대기번호, 방 상태, 대기 팀 수 |
| 배열 및 문자열 | `rooms[]`, `queue[]`, 팀 이름 |
| 구조체 | `Team`은 팀 정보, `Room`은 방 정보 |
| 조건문 | 빈 방 확인, 입력 검증, 메뉴 `switch` |
| 반복문 | 메뉴 반복, 팀룸 탐색, 대기열 이동 |
| 입출력 | `printf`, `puts`, `fgets` |
| 사용자 정의 함수 | `registerTeam`, `callNext`, `removeWait`, `checkIn`, `checkOut`, `cancelTeam` 등 |

### 핵심 알고리즘: FIFO

`queue[0]`에 가장 오래 기다린 팀이 존재한다. `callNext()`는 빈 방을 탐색하고 `queue[0]`을 배정한 뒤 방을 `CALLED`로 변경한다. `removeWait(0)`은 남은 배열 요소를 한 칸씩 앞으로 이동시킨다. 따라서 앞 팀이 호출되거나 취소되어도 남은 팀의 상대적 순서는 유지된다.

방 상태: `EMPTY → CALLED → OCCUPIED → EMPTY`. 호출 취소 시에는 `CALLED → EMPTY`로 돌아간 뒤 다음 팀을 호출한다.

## 검증

GCC C11, `-Wall -Wextra -Werror -pedantic` 옵션으로 컴파일하고 4개 자동 테스트를 통과했다. 실행 환경은 Linux이며, Windows에서의 동작은 별도 확인이 필요하다. Python 3과 GCC가 있는 환경에서 `python tests/test_manager.py`로 재현할 수 있다. 결과: [test_results.txt](docs/test_results.txt).

## 어려움 및 해결 방법

- 대기열의 앞쪽 팀을 제거할 때 순서가 흐트러질 수 있어 `for` 반복문으로 요소를 앞으로 이동하도록 설계했다.
- 빈 방을 호출만 하고 확보하지 않으면 중복 배정이 발생하므로 호출 상태와 이용 상태를 분리했다.
- 잘못된 문자 입력에 대비해 `fgets`와 `strtol`로 입력을 검증했다.

## AI 활용 내용

ChatGPT: 주제 구체화, FIFO 설계, C 소스코드 생성, 오류 처리 및 자동 테스트, 실행 기록과 README·기획서·발표자료 초안 작성에 활용했다. 제출 전 본인이 직접 컴파일·실행하고 코드를 이해해야 한다.

## 개발 소감 (초안 — 직접 실행 후 본인의 경험에 맞게 수정)

실생활의 팀룸 대기 문제를 배열과 조건문으로 해결할 수 있다는 점이 인상적이었다. 단순한 순서 관리뿐 아니라 호출 상태와 이용 상태를 구분하는 것이 중복 배정을 막는 데 중요하다는 것을 알게 되었다.

## 한계 및 향후 개선

현재는 직원이 퇴실을 입력해야 하며 알림은 콘솔 화면에만 표시된다. 게토·피카 등 기존 관리 시스템, SMS, 카카오톡과 연동되지 않는다. 종료 후 데이터는 유지되지 않으며 모든 팀룸의 최대 인원은 동일하게 설정되어 있다. 향후 영구 저장, 다양한 크기의 팀룸, 외부 알림 연동을 검토할 수 있다.

## 저장소 구성

- `src/main.c`: C 소스코드
- `docs/project_plan.pdf`: 프로젝트 기획서
- `docs/presentation.pdf`: 발표자료 (첫 장 학번·GitHub URL 기입 필요)
- `docs/presentation.pptx`: 수정 가능한 발표자료
- `screenshots/`: 실행 화면
- `tests/test_manager.py`: 자동 테스트
