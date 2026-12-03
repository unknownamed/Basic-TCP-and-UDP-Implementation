# TCP·UDP 에코 통신과 전송 속도 실험

**Windows Winsock으로 TCP·UDP 에코 통신과 전송 속도 비교 실험을 구현한 네트워크 프로그래밍 과제입니다.**

서버·클라이언트의 소켓 생성부터 데이터 송수신까지 구현하고, 지연·손실 조건에 따른 결과를 보고서로 정리했습니다.

## 실행 시연

원본 C 소스를 Windows에서 컴파일해 서버와 클라이언트를 실행했습니다. 아래 GIF는 실제 콘솔 출력을 16:9 프레임에 배치한 데모입니다.

### TCP 에코 통신

<img src="docs/images/tcp-echo-demo.gif" width="720" alt="TCP 서버 연결, 메시지 전송, 에코 응답과 종료">

[TCP 에코 시연](https://cdn.jsdelivr.net/gh/unknownamed/Basic-TCP-and-UDP-Implementation@1eaeffcbca61f9e7ce1a4c5eaa2be4a75d15c419/docs/demo/playback-1.mp4)

서버 실행 → 클라이언트 연결 → 메시지 전송 → 에코 응답 → `quit` 종료 흐름입니다.

### UDP 에코 통신

<img src="docs/images/udp-echo-demo.gif" width="720" alt="UDP 메시지 전송, 서버 수신, 에코 응답과 종료">

[UDP 에코 시연](https://cdn.jsdelivr.net/gh/unknownamed/Basic-TCP-and-UDP-Implementation@1eaeffcbca61f9e7ce1a4c5eaa2be4a75d15c419/docs/demo/playback-2.mp4)

데이터그램 전송과 서버의 응답을 확인할 수 있습니다.

### 전송 속도 실험

<img src="docs/images/tcp-udp-throughput-demo.gif" width="720" alt="프로토콜과 속도를 선택하고 TCP UDP 5초 전송 결과 확인">

[전송 속도 비교 시연](https://cdn.jsdelivr.net/gh/unknownamed/Basic-TCP-and-UDP-Implementation@1eaeffcbca61f9e7ce1a4c5eaa2be4a75d15c419/docs/demo/playback-3.mp4)

TCP 500 bytes/sec와 UDP 1,000 bytes/sec를 선택해 각각 5초 동안 전송한 로컬 실행 예시입니다. 화면의 수치는 해당 실행에서 프로그램이 출력한 값입니다.

[빌드·실행 환경](docs/demo-capture.md)

`C` · `Winsock2` · `GCC` · `GNU Make` · `Clumsy`

[실험 과정·결과](LEARNING-NOTES.md) · [제출 보고서 PDF](docs/보고서.pdf) · [소스 모음](sources)

## 구현 구성

| 프로그램 | 역할 |
| --- | --- |
| `TCP_echo_server.c` / `TCP_client.c` | 연결형 TCP 에코 통신 |
| `UDP_echo_server.c` / `UDP_client.c` | 데이터그램 UDP 에코 통신 |
| `TCP_UDP_server.c` / `TCP_UDP_client.c` | TCP·UDP 선택 및 전송 속도 실험 |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Echo Server
    C->>S: 메시지 전송 (TCP 또는 UDP)
    S-->>C: 받은 메시지 반환
```

Windows에서 MSVC로도 소스 6개를 컴파일했습니다. 전송 실험 클라이언트는 500·1,000·2,000바이트 중 선택한 길이만큼 고정 크기 버퍼를 사용합니다.

## 빌드

Windows에서 MinGW GCC와 GNU Make를 사용합니다. Winsock 라이브러리 `ws2_32`가 링크되며, `sources/Makefile`의 정리 명령은 Windows용입니다.

```powershell
git clone https://github.com/unknownamed/Basic-TCP-and-UDP-Implementation.git
cd Basic-TCP-and-UDP-Implementation/sources
make
```

개별 빌드 예시:

```powershell
gcc -Wall TCP_echo_server.c -o TCP_echo_server.exe -lws2_32
gcc -Wall TCP_client.c -o TCP_client.exe -lws2_32
```

## 실행

서버를 먼저 실행하고, 다른 터미널에서 대응하는 클라이언트를 실행합니다. 기본 연결 대상은 `127.0.0.1:5000`입니다.

```powershell
# 터미널 1
.\TCP_echo_server.exe
```

```powershell
# 터미널 2
.\TCP_client.exe
```

UDP 실험은 `UDP_echo_server.exe`와 `UDP_client.exe`로 실행합니다. 클라이언트에서 메시지를 입력하면 에코 응답을 확인할 수 있으며 `quit`으로 종료합니다. 같은 포트를 사용하는 실험은 서버를 종료한 뒤 다음 실험을 시작합니다.

## 설정한 속도와 양쪽에서 측정한 속도가 다른 이유

클라이언트 메뉴의 속도는 보내려는 목표값입니다. 실험 보고서는 5초 전송 뒤 클라이언트와 서버가 각각 계산한 처리량을 함께 남겼습니다. 다음은 보고서에 기록된 TCP 결과이며 단위는 모두 **바이트/초**입니다.

| 설정 | 클라이언트 측정 | 서버 측정 |
| ---: | ---: | ---: |
| 500 | 493.49 | 495.55 |
| 1,000 | 992.85 | 996.22 |
| 2,000 | 1,984.13 | 1,996.01 |

예를 들어 1,000으로 설정해도 양쪽 출력은 정확히 1,000이 아닙니다. 보낸 쪽과 받은 쪽이 각자 관찰한 데이터량·시간으로 값을 계산하므로, 결과를 인용할 때는 측정 지점도 함께 적어야 합니다. 에코 시연은 메시지가 되돌아오는지를 보여주고, 속도 실험은 일정 시간 동안 처리한 양을 봅니다. 지연·손실을 추가한 조건은 보고서에서 기본 조건과 나누어 비교할 수 있습니다. [측정 기록](LEARNING-NOTES.md) · [송신 측 코드](sources/TCP_UDP_client.c) · [수신 측 코드](sources/TCP_UDP_server.c)

## 전송 속도 비교

`TCP_UDP_server.exe` 실행 후 `TCP_UDP_client.exe`의 메뉴에서 프로토콜과 전송 속도를 선택합니다.

- 전송 속도: 500 / 1,000 / 2,000 bytes/sec
- 전송 시간: 5초
- 보고서의 비교 조건: 기본 환경 및 Clumsy를 통한 지연·손실 환경

실험에서는 뚜렷한 성능 차이가 관찰되지 않은 조건도 있습니다. 상세 설정과 측정값은 [실험 보고서](LEARNING-NOTES.md)에 정리되어 있으며, 측정 결과를 다른 네트워크 환경에 그대로 일반화하지 않습니다.
