# 10일차 (10/26) — Thunderbird, 부하 점검, NAT 끈 시연 리허설

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

시연 장면 1~8을 NAT를 끈 상태로 끝까지 리허설한다. 이 날은 터미널 기록이 없어 보고서 내용을 기준으로 적었다.

## 10-1. [mon1] 모니터링용 도구

```bash
# NAT를 켜고 dig 등 설치 후, mon1에서도 zone 통째 복사가 거부되는지 → ; Transfer failed.
sudo dnf install -y bind-utils
dig @10.10.56.101 lab.test AXFR
```

## 10-2. Thunderbird (호스트 PC)

웹메일은 브라우저가 443으로만 접속하므로, 밖의 PC가 메일 표준 포트(993·587)로 직접 접속하는 길은 Thunderbird로 확인한다. 계정 추가 → 이메일 → 이름·주소·비밀번호 → 수동 설정으로 아래 표를 입력한다. 자동 찾기는 .test를 인터넷에서 찾으려 해 실패한다.

| 항목 | 받는 서버 (IMAP) | 보내는 서버 (SMTP) |
|---|---|---|
| 호스트 이름 | 10.10.0.229 | 10.10.0.229 |
| 포트 | 993 | 587 |
| 연결 보안 | SSL/TLS | STARTTLS |
| 인증 방식 | 일반 비밀번호 | 일반 비밀번호 |
| 사용자 이름 | user01 (아이디만) | 받는 서버와 같음 |

Thunderbird 158은 받는 서버와 보내는 서버를 한 화면에서 위아래로 입력한다. user01 → user11로 보내고, user11(웹메일)의 답장이 Thunderbird에 도착하면 통과다.

> 📷 원본 워크북 캡처: Thunderbird 받은 편지함에 user11의 답장 도착

## 10-3. 운영 대시보드 (mon1 Grafana)

“지금 서비스 9개가 응답하는가, 언제 끊겼고 몇 초 만에 돌아왔나”를 보여 주는 대시보드로 교체한다. 관리망에서만 열려 있으므로 발표 PC는 VM이 도는 호스트 PC여야 한다.

| 패널 | 수식 | 보여 주는 것 |
|---|---|---|
| 전체 상태 | min(probe_success) | 하나라도 실패하면 “장애 발생” |
| 응답하는 서비스 | sum(probe_success) | 9 / 9 |
| 가용률 (1시간) | avg(avg_over_time(probe_success[1h])) * 100 | 성공 비율 |
| 끊김 횟수 (1시간) | sum(ceil(changes(probe_success[1h]) / 2)) | 끊김·복구가 각각 한 번씩 바뀌므로 2로 나눔 |
| 중단 시간 합계 | sum(sum_over_time((1 - probe_success)[1h:1s])) | 응답하지 않은 초의 합 |
| 평균 응답 시간 | avg(probe_duration_seconds) * 1000 | 평소 1~2ms |
| 서버별 서비스 | probe_success{server="...",service="..."} | 칸 하나 = 포트 하나 |
| 상태 기록 | min_over_time(probe_success{...}[5s]) | 2초 끊김도 빨간 칸으로 |

> 📷 원본 워크북 캡처: DNS & Mail 운영 대시보드

## 10-4. NAT 끈 시연 리허설

9-3처럼 네 대의 NAT를 끄고 시연 장면 1~8을 순서대로 한다. 장면 8(postfix·dovecot 강제 종료)에서는 대시보드가 “장애 발생” 7 / 9 → 2~3초 뒤 9 / 9로 돌아오고 끊김 횟수가 1 늘어야 한다.

```bash
# [mail1] 장면 8
sudo -v
source ~/recover.sh
recover postfix 25
sleep 10
recover dovecot 993
```

마지막으로 NAT를 다시 켜고(sudo nmcli con up enp0s3) 9-4와 같은 방법으로 백업한 뒤 꺼진 상태 스냅샷을 찍는다.

## 10-5. Thunderbird·Wireshark로 사용자↔서버 TLS 캡처

25번(서버↔서버) 전후 비교는 4·5일차에 찍었다. 여기서는 다른 PC↔서버 구간인 993·587·443이 실제로 암호화되는지 호스트 PC의 Thunderbird와 브라우저로 접속하면서 Wireshark로 본다. 켜는 VM은 ns1과 mail1뿐이다.

호스트 PC와 그 안의 브리지 VM 사이 통신은 랜선으로 나가지 않고 VirtualBox 안에서 바로 오가므로, 호스트 Wireshark에서 “이더넷”을 골라도 잡히지 않는다. 그래서 Wireshark의 SSH remote capture(sshdump)로 mail1의 강의실 랜카드(enp0s8)에서 녹화하고 화면은 호스트 Wireshark에서 실시간으로 본다.

```bash
# [mail1] sshdump는 sudo 비밀번호를 칠 수 없으므로 tcpdump만 비밀번호 없이 허용 (캡처 후 반드시 삭제)
echo 'admin ALL=(root) NOPASSWD: /usr/sbin/tcpdump' | sudo tee /etc/sudoers.d/90-tcpdump
sudo chmod 440 /etc/sudoers.d/90-tcpdump
sudo visudo -c                                  # → parsed OK
sudo -k; sudo -n /usr/sbin/tcpdump --version    # 비밀번호 없이 버전이 나오면 성공
```

Wireshark 첫 화면의 SSH remote capture: sshdump 왼쪽 톱니바퀴를 눌러 아래처럼 채운다.

| 탭 | 항목 | 값 |
|---|---|---|
| Server | Remote SSH server address / port | 10.10.56.102 / 22 |
| Authentication | username / password | admin / admin 비밀번호 |
| Capture | Remote interface | enp0s8 |
| Capture | Remote capture command selection | tcpdump |
| Capture | Gain capture privilege | sudo |
| Capture | No promiscuous mode | 체크 |
| Capture | Remote capture filter | port 993 or port 587 or port 443 |

Thunderbird와 브라우저는 열어 둔 연결을 재사용하므로, 포트마다 프로그램을 완전히 끄고 → 녹화 시작 → 프로그램 켜서 동작 → 정지 → 저장 순서로 한다. 0건 화면은 보기 → 상태 표시줄을 켜서 “패킷: N · 표시됨: 0”이 보이게 찍는다.

| 포트 | 동작 | 필터 | 나와야 하는 것 | 저장 |
|---|---|---|---|---|
| 993 | Thunderbird 켜고 받기 | tcp.port == 993 | 3-way 직후 바로 Client Hello, 나머지 전부 Application Data (IMAP 0줄) | D10-993.pcapng |
| 587 | Thunderbird로 user01@lab.test에 발송 | smtp | 평문은 220 · EHLO · 250-STARTTLS · STARTTLS · 220 Ready 5줄뿐 | D10-587.pcapng |
| 587 | (같은 파일) | frame contains "STARTTLS" → 2건, frame contains "AUTH" → 0건 | 로그인 명령이 평문 어디에도 없음 |  |
| 443 | 시크릿 창으로 https://10.10.0.229 로그인 | tcp.port == 443, http → 0건 | TLSv1.3만, HTTP 평문 0줄 | D10-443.pcapng |

> 📷 원본 워크북 캡처: 993: 3-way 직후 Client Hello, 이후 전부 TLSv1.3 Application Data

> 📷 원본 워크북 캡처: 587: 평문 SMTP는 STARTTLS까지 5줄뿐

> 📷 원본 워크북 캡처: 587: 패킷 262개 중 AUTH 0건

> 📷 원본 워크북 캡처: 443: SYN → Client Hello → Server Hello → TLSv1.3

> 📷 원본 워크북 캡처: 443: 패킷 731개 중 http 0건

```bash
# [mail1] 캡처가 끝나면 비밀번호 없는 tcpdump 허용 제거
sudo rm -f /etc/sudoers.d/90-tcpdump
sudo -k; sudo -n /usr/sbin/tcpdump --version    # → "a password is required"면 정상
```

## 10-6. Wireshark로 패킷 헤더 계층 보기 (VM 필요 없음)

4·5일차에 백업한 25번 녹화 파일로, 메일 한 통에 어떤 헤더가 어떤 순서로 붙는지 본다. 파일은 호스트 PC의 D:\Rocky10.1\backup\D4-smtp-before.pcap(TLS 전)과 D5-smtp-after.pcap(TLS 후)이다. 패킷을 클릭하면 아래 왼쪽 상세 창에 한 줄이 한 계층으로 나오고, 줄을 클릭하면 오른쪽 바이트 창에서 그 헤더의 바이트가 칠해진다.

| 순서 | 할 일 | 보이는 것 |
|---|---|---|
| 1 | D4 파일 열기 → 필터 imf → 남은 한 줄 클릭 | 상세 창에 Frame · Ethernet II · IPv4 · TCP · SMTP · Internet Message Format |
| 2 | Ethernet II → IPv4 → TCP 줄을 차례로 클릭 | 바이트 창 앞에서부터 14 · 20 · 32바이트가 칠해짐 |
| 3 | Internet Message Format 펼치기 | From · To · Subject와 본문 secret-1234 |
| 4 | D5 파일 열기 → 필터 tls.app_data → mail1 → mail2 줄 클릭 | TCP 위가 Transport Layer Security로 끝나고 SMTP · 메일 줄이 없음 |
| 5 | 두 파일 모두 필터를 지우고 통계 → 프로토콜 계층 | D4: TCP > SMTP > IMF / D5: TCP > TLS · SMTP(평문 인사), IMF 없음 |

패킷 496바이트 = 이더넷 14 + IP 20 + TCP 32 + 메일 430이다. TCP가 32바이트인 것은 리눅스가 타임스탬프 옵션 12바이트를 붙이기 때문이다. 이더넷 끝의 FCS는 랜카드가 확인하고 떼어 내므로 캡처에는 나오지 않는다.

> 📷 원본 워크북 캡처: 4일차 평문 메일: 헤더 66B(14+20+32) + 메일 430B, 본문까지 읽힘

> 📷 원본 워크북 캡처: 5일차 같은 25번 연결: TCP 위는 TLS뿐, 17 03 03 = TLS 기록 헤더

> 📷 원본 워크북 캡처: 이더넷 Type 08 00 = 다음 헤더는 IPv4

> 📷 원본 워크북 캡처: 프로토콜 계층: 4일차에는 IMF(메일 내용)가 있고 5일차에는 없음

