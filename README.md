# Lab3

오픈소스프로젝트 실습 3: 쓰레드, 소켓 및 GUI 프로그래밍

## 프로그램

| 번호 | 파일 | 설명 |
|---|---|---|
| 5.2 | `(5.2)thread_demo.c` | pthread 로 쓰레드 3 개 생성, 인자 전달, join 으로 결과 수집 |
| 5.3 | `(5.3)bounded_buffer.c` | 크기 5 원형 버퍼의 생산자-소비자 (뮤텍스, 조건변수, 여러 생산자·소비자) |
| 5.4 | `(5.4)alternate.c` | 부모/자식 쓰레드가 1 초마다 "hello child/parent" 번갈아 출력 (이진 플래그, 뮤텍스, 조건변수) |
| 5.5 | `(5.5)tcp_echo_server.c`, `(5.5)tcp_echo_client.c` | TCP 에코 서버-클라이언트 |
| 5.6 | `(5.6)chat_server.c`, `(5.6)chat_client.c` | select 를 이용한 다중 클라이언트 채팅 (이름 등록, 방) |
| 5.7 | `(5.7)http_server.c` | HTTP GET·POST·CGI 웹서버 (`www/` 폴더 사용) |
| 5.8 | `(5.8)gui_basics.cpp` | Qt 기본 위젯, 버튼 clicked 시그널 연결 |
| 5.9 | `(5.9)editor.cpp` | Qt 파일 편집기 (열기, 저장, 찾기) |
| 5.10 | 팀과제 GUI 메신저 | https://github.com/SexyJaeseok/mini-gui-messenger-team2_1 |

`net.h` 는 5.5~5.7 이 같이 쓰는 헤더이다.

## 빌드

```
sudo apt-get install build-essential pkg-config qtbase5-dev   # 처음 한 번
cd "Lab3 C"   # Lab3 C 폴더로 이동
make          # 전체 컴파일 (C + Qt)
make c        # C 프로그램만 컴파일
make clean    # 실행 파일 삭제
```

## 실행

```
./thread_demo
./bounded_buffer 2 2 4        # 생산자 2, 소비자 2, 생산자당 4 개
./alternate 2                 # 2 번 반복
./gui_basics
./editor
```

서버와 클라이언트는 터미널을 여러 개 열어서 실행한다.

```
# 5.5  (터미널 2개)
./tcp_echo_server 9001
./tcp_echo_client 9001 "Hello TCP"

# 5.6  (터미널 3개, 종료: /quit)
./chat_server 9000
./chat_client alice 9000      # /join study, /rooms, /users
./chat_client bob 9000

# 5.7  (터미널 2개)
chmod +x www/cgi-bin/hello.py
./http_server 8080 www
curl http://127.0.0.1:8080/
curl -X POST --data 'message=hello' http://127.0.0.1:8080/echo
curl 'http://127.0.0.1:8080/cgi-bin/hello.py?name=Linux'
curl --data 'name=Lab3+student' http://127.0.0.1:8080/cgi-bin/hello.py
```

## 팀 과제

5.10 팀 과제: 채팅과 파일 전송이 가능한 GUI 메신저 (C 서버, Qt 5 클라이언트, Ubuntu 24.04)

- 저장소: https://github.com/SexyJaeseok/mini-gui-messenger-team2_1
- 팀원: 박재석, 김시현, 임채민

| 담당 | 구현한 부분 |
|---|---|
| 박재석 | 서버 (`chat_server.c`, `net.h`) |
| 김시현 | Qt GUI 클라이언트 (`messenger.cpp`) |
| 임채민 | 파일 전송 모듈과 시험 (`file_transfer.cpp/h`, `tests`) |

## 환경

Ubuntu, gcc, g++, make, Qt 5
