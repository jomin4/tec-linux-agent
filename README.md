<div align="center">

# tec-linux-agent

**C로 만드는 터미널 텍스트 에디터 `kilo`를 단계별로 따라 하며 배우는 학습 저장소**

![Language](https://img.shields.io/badge/language-C99-00599C?logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20WSL2-FCC624?logo=linux&logoColor=black)
![Build](https://img.shields.io/badge/build-make%20%7C%20gcc-lightgrey)
![Progress](https://img.shields.io/badge/progress-Chapter%203%20(in%20progress)-2ea44f)
![Study](https://img.shields.io/badge/study%20with-Claude%20Code-D97757)

</div>

---

## 1. 이 저장소는

[Build Your Own Text Editor](https://viewsourcecode.org/snaptoken/kilo/index.html) 튜토리얼을 따라, 라이브러리 없이 C 하나로 터미널 텍스트 에디터를 처음부터 만들어 가는 학습 기록이에요.
이 튜토리얼의 에디터는 [antirez의 kilo](http://antirez.com/news/108)를 기반으로 하며, 원문은 총 8개 장, 184스텝으로 구성돼 있어요.

이 저장소의 특징은 **코드를 읽는 방식**이에요. 각 스텝마다 아래 순서로 학습해요.

| 순서 | 내용 |
|---|---|
| 한마디 요약 | 이번 스텝이 하는 일을 한 문장으로 |
| 목표 | 장 목표, 스텝 목표, 끝나면 달라지는 점 |
| 구조 그림 | 영역과 화살표로 그린 아키텍처 다이어그램 |
| 색깔 번호 코드 | 변경된 줄에 실행 순서 번호를 붙이고 줄마다 문법과 역할 설명 |
| 흐름 패널 | 키를 누르면 코드가 처리되는 흐름과 터미널 결과를 재현 |
| 예측 퀴즈 | 실행 전에 결과를 예측해 보기 |

> 스텝 번호는 이 저장소가 학습 순서대로 붙인 번호예요. 원문의 스텝 번호와 다를 수 있어요.

## 2. 지금까지 한 것

| 장 | 주제 | 상태 | 이 저장소에서 다룬 스텝 |
|---|---|---|---|
| 1 | Setup (WSL2, gcc, make) | 완료 | 환경 구성 |
| 2 | Entering raw mode | 완료 | 1~14 |
| 3 | Raw input and output | **진행 중** | 15~21 |

**2장 요약 (raw 모드 진입)**
`termios`로 터미널을 raw 모드로 바꾸고(`ECHO`, `ICANON`, `ISIG`, `IXON`, `ICRNL`, `OPOST` 등 플래그 해제), `atexit`로 종료 시 원래 설정을 복구해요. 키 입력은 `read`로 한 바이트씩 받고, 시스템콜 실패는 `die()`로 처리해요. 코드는 `includes / data / terminal / init` 구역으로 나눠요.

**3장 요약 (진행 중)**
키 읽기와 처리를 `editorReadKey`, `editorProcessKeypress`로 분리하고, `Ctrl-Q`로 종료해요. 화면은 VT100 이스케이프 시퀀스(`ESC[2J` 지우기, `ESC[H` 커서 이동)와 `~` 줄 그리기로 다루고, 전역 상태를 `struct editorConfig E`로 모았어요.

## 3. 프로그램 구조 (현재)

```mermaid
flowchart LR
  subgraph init["/*** init ***/"]
    main["main()<br/>while (1)"]
  end
  subgraph output["/*** output ***/"]
    refresh["editorRefreshScreen()"]
    draw["editorDrawRows()<br/>~ 24줄"]
  end
  subgraph input["/*** input ***/"]
    process["editorProcessKeypress()<br/>switch (c)"]
  end
  subgraph terminal["/*** terminal ***/"]
    read["editorReadKey()"]
    raw["enableRawMode()<br/>disableRawMode()"]
    die["die()"]
  end
  subgraph data["/*** data ***/"]
    E["struct editorConfig E<br/>orig_termios"]
  end

  main --> raw
  main --> refresh
  refresh --> draw
  main --> process
  process --> read
  raw --> E
  read -. "실패" .-> die
  process -- "Ctrl-Q" --> exit(["exit(0)"])
```

화면 갱신은 매 반복마다 아래 순서로 터미널에 바이트를 보내요.

| 순서 | 보내는 바이트 | 의미 |
|---|---|---|
| 1 | `ESC [ 2 J` (4바이트) | 화면 전체 지우기 |
| 2 | `ESC [ H` (3바이트) | 커서를 1행 1열로 |
| 3 | `~\r\n` × 24 | 빈 줄 표시 |
| 4 | `ESC [ H` (3바이트) | 커서를 다시 맨 위로 |

## 4. 남은 과정

원문은 8개 장, 184스텝이에요. 아래 표는 원문의 장 구성을 따르되, 장 안의 세부 항목은 제가 정리한 **개략**이에요. 정확한 스텝 목록은 각 장의 원문 페이지를 확인하세요.

| 장 | 원문 제목 | 상태 | 주요 내용 (개략) |
|---|---|---|---|
| 1 | Setup | 완료 | 개발 환경, Makefile |
| 2 | Entering raw mode | 완료 | termios, raw 모드, 에러 처리 |
| 3 | Raw input and output | 진행 중 | 아래 표 참고 |
| 4 | A text viewer | 예정 | 파일 열기, 여러 줄 표시, 스크롤, 탭 렌더링, 상태 표시줄 |
| 5 | A text editor | 예정 | 글자 삽입, 파일 저장, 수정 표시, 백스페이스, Enter, 다른 이름으로 저장 |
| 6 | Search | 예정 | 문자열 검색, 증분 검색 |
| 7 | Syntax highlighting | 예정 | 색 입히기, 숫자/문자열/주석/키워드 강조 |
| 8 | Appendices | 예정 | 확장 아이디어 |

**3장 남은 항목 (개략)**

| 순서 | 항목 | 상태 |
|---|---|---|
| 1 | 창 크기 구하기 (`ioctl`, 커서 위치 질의) | 예정 |
| 2 | 추가 버퍼 (`abuf`)로 한 번에 쓰기 | 예정 |
| 3 | 다시 그리는 동안 커서 숨기기 | 예정 |
| 4 | 줄을 하나씩 지우기 | 예정 |
| 5 | 환영 메시지 | 예정 |
| 6 | 커서 이동, 방향키, 화면 밖으로 못 나가게 막기 | 예정 |
| 7 | Page Up/Down, Home/End, Delete 키 | 예정 |

## 5. 빌드와 실행

Linux 또는 WSL2(Ubuntu)에서 실행해요. raw 모드를 쓰기 때문에 **진짜 터미널**에서 실행해야 해요.

```bash
cd kilo
make
./kilo
```

| 입력 | 동작 |
|---|---|
| `Ctrl-Q` | 종료 (화면을 지우고 터미널 복구) |
| 그 외 키 | 아직 아무 동작 없음 |
| `echo x \| ./kilo` | 터미널이 아니라서 `tcgetattr` 에러로 종료 |

터미널이 이상해졌다면 `reset`을 입력하세요.

## 6. 폴더 구성

```text
.
├── kilo/
│   ├── kilo.c          # 에디터 소스 (한 파일)
│   └── Makefile
├── .claude/skills/
│   └── kilo-code-study/  # 학습 진행 형식을 정리한 Claude Code 스킬
├── .gitattributes      # 줄바꿈을 LF로 고정
└── README.md
```

## 7. 참고 자료

| 구분 | 자료 | 용도 |
|---|---|---|
| 튜토리얼 | [Build Your Own Text Editor](https://viewsourcecode.org/snaptoken/kilo/index.html) | 학습의 기준이 되는 원문 (8개 장, 184스텝) |
| 튜토리얼 소스 | [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) | 원문 저장소와 변경 이력 |
| 원작 | [antirez - Kilo, a text editor in less than 1000 LOC](http://antirez.com/news/108) | 튜토리얼이 기반으로 삼은 에디터 |
| termios | [termios(7)](https://man7.org/linux/man-pages/man7/termios.7.html) | 터미널 인터페이스, 입력 모드 |
| raw 모드 | [cfmakeraw(3)](https://man7.org/linux/man-pages/man3/cfmakeraw.3.html) | raw 모드가 해제하는 플래그 |
| 이스케이프 시퀀스 | [VT100 User Guide](https://vt100.net/docs/vt100-ug/chapter3.html) | `ESC[2J`, `ESC[H` 등 제어 시퀀스 |
| 이스케이프 시퀀스 | [XTerm Control Sequences](https://www.x.org/docs/xterm/ctlseqs.pdf) | xterm 계열 확장 시퀀스 |

**라이선스 메모**
- 원작 kilo는 BSD 2-Clause 라이선스로 알려져 있어요 (검색 결과 기준, 원본 LICENSE 파일은 직접 확인하지 않았어요).
- 튜토리얼 본문의 라이선스는 확인하지 못해서, 이 저장소에는 **원문을 복사하지 않고 링크로만 인용**해요.
- 이 저장소의 코드는 학습 목적으로 튜토리얼을 따라 작성한 것이에요.

## 8. 학습 방식

이 저장소는 [Claude Code](https://claude.com/claude-code)와 함께 학습하며 만들고 있어요. 스텝마다 코드 반영, 빌드, 검증, 시각화 설명이 이뤄지고, 진행 형식은 `.claude/skills/kilo-code-study/SKILL.md`에 정리돼 있어요.
