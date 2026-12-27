# 트러블슈팅

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

본문대로 하다 막히면 해당 일차 표에서 증상(화면에 나온 메시지)을 찾는다. 공통 습관은 세 가지다. 명령 전에 프롬프트로 서버를 확인하고, 시스템 설정은 sudo로 시작하고, 설정을 바꾼 뒤에는 양쪽 서버 모두 결과로 확인한다.

## 1일차

| 증상 | 원인 | 해결 |
|---|---|---|
| 어댑터 2의 “이름” 칸에 “선택하지 않음”만 보임 | VirtualBox 브리지 드라이버(NDIS6)가 없거나 꺼짐 | VirtualBox 설치 프로그램 다시 실행 → Repair |
| nmcli con add → Insufficient privileges | sudo 누락 | sudo !!로 직전 명령을 sudo로 재실행 |
| VM 콘솔 login:에서 Login incorrect | ssh 명령을 VM 콘솔 로그인 칸에 입력 | ssh는 호스트 PC PowerShell에서 입력 |
| ip route에 default가 2줄 | 설치 때 자동 생긴 enp0s8 프로필이 강의실 DHCP의 기본 경로를 받음 | never-default 적용 후 고정 프로필 lan으로 교체 (1-7) |

> 📷 원본 워크북 캡처: VirtualBox 설치 프로그램 Repair 선택

## 2일차

| 증상 | 원인 | 해결 |
|---|---|---|
| named.conf:19: missing ';' before 'allow-query' | 수정 중 윗줄 끝 ;가 지워짐 | 오류 줄 번호의 바로 윗줄 끝에 ; 추가 |
| tail: cannot open '/etc/named.conf' ... Permission denied | named.conf는 root·named만 읽기 가능 | sudo tail |
| zone 파일을 한 줄씩 넣다가 >가 계속 나옴 | heredoc은 EOF까지 입력을 받음 | Ctrl+C 후 블록 전체를 한 번에 붙여넣기 |
| cd: /var/named: Permission denied, 이어서 chown: cannot access | admin은 /var/named에 못 들어가 홈 폴더에서 파일을 찾음 | cd 없이 전체 경로 사용 |
| diff: /etc/named.conf.orig: Permission denied | sudo cp로 만든 백업도 권한이 그대로 | sudo diff |
| VM 이름 변경 후 VERR_PATH_NOT_FOUND로 부팅 실패 | 이름 변경이 중간에 실패해 설정 파일과 디스크 폴더가 갈라짐 | 목록에서 “제거만” → 머신 → 추가로 원래 폴더의 ns1.vbox 재등록 |
| 복제한 mail1이 ns1과 같은 MAC | 복제 때 MAC 정책 기본값 선택 | 설정 → 네트워크 → 고급의 MAC 새로고침 버튼. 다음부터 “모든 어댑터의 새 MAC 주소 생성” |
| rm -f etc/ssh/... 효과 없음, poweroff → Access denied | 경로 앞 / 누락, sudo 누락 | /etc/..., sudo poweroff |
| mail2에서 dig: command not found | bind-utils 설치 전 | sudo dnf install -y bind-utils |

## 3일차

| 증상 | 원인 | 해결 |
|---|---|---|
| journalctl ... \\| grep "lab.test"가 로그 전체를 출력 | 서버 이름 ns1.lab.test에 lab.test가 들어 있음 | grep -E "zone (lab\\|corp)\.test\\|DNSKEY"로 좁힘 |
| ns1 로그 managed-keys-zone: Unable to fetch DNSKEY set '.' | 권한 서버에 기본으로 켜진 dnssec-validation이 루트 키를 받으려다 시간 초과 | dnssec-validation no; (3-3) |
| dig @127.0.0.1 mirrors.rockylinux.org → communications error ... timed out 뒤 늦게 답 | Unbound가 NAT로 못 나가는 IPv6로 질의하다 5초 대기 | do-ip6: no, prefetch: yes |
| mail2에서 flags: qr aa rd ra, ANSWER: 0 | lab.conf를 만들지 않아 Unbound가 기본 차단 목록으로 .test에 직접 답함 | ls /etc/unbound/conf.d/로 파일 확인 후 작성·재시작. aa가 보이면 ns1에 안 물은 것 |
| 오타 mail2.crop.test 질의 뒤 정상 이름 mail2.corp.test까지 NXDOMAIN | 루트의 “test. 없음” 응답을 Unbound가 캐시 (6일차에 원인 확인) | aggressive-nsec: no + 재시작으로 임시 해결, 6-3의 test. static으로 근본 해결 |
| Unbound 재시작 직후 인터넷 이름 SERVFAIL | 루트 서버 목록·키를 새로 받는 몇 초 | 다시 질의하면 NOERROR |
| 설정 블록을 다른 서버 창에 덧붙임 | 창 착각 | 덧붙이기(tee -a) 대신 최종본을 tee로 덮어쓰기. 프롬프트의 서버 이름 확인 |
| 자기 이름 mail1.lab.test가 fd17:... IPv6로 풀림 | getent hosts는 IPv6를 먼저 찾고, 없으면 자기 NIC 주소를 대신 내놓음 | /etc/hosts에 자기 이름만 등록, getent ahosts로 확인 |

## 4일차

| 증상 | 원인 | 해결 |
|---|---|---|
| 첫 발송이 mail2에서 550 5.1.1 ... User unknown in local recipient table | mail2에 받는 계정(user11)을 만들기 전에 보냄 | 계정·Dovecot을 먼저 준비 (4-5 → 4-6 순서) |
| mail1 반송 알림이 status=deferred (... dovecot-lmtp: No such file or directory) | 반송 알림을 넣을 Dovecot이 mail1에 아직 없음 | mail1 Dovecot 설정 후 sudo postqueue -f → 같은 큐 번호가 status=sent |
| tcpdump: /tmp/smtp-before.pcap: Permission denied | tcpdump는 실행 직후 권한을 낮춰 기존 파일을 덮어쓰지 못함 | sudo rm -f /tmp/smtp-before.pcap 후 다시 녹화 |
| ns1 셸에서 scp ... D:\Rocky10.1\backup\ 실행 → 끝의 \가 줄 이음이 되어 다음 입력(비밀번호)이 명령에 섞임 | 호스트로 받는 scp를 VM 안에서 실행 | scp는 받는 쪽(호스트 PowerShell)에서 실행. 노출된 비밀번호는 바로 변경 |
| VBoxManage 앞의 &에서 오류 | &는 PowerShell 문법인데 cmd에서 실행 | PowerShell에서 실행하거나 cmd에서는 & 없이 |
| sudo poweroff가 Windows 쪽에서 실행됨 | 기록(script)이 꺼진 창에서 exit를 한 번 더 쳐 ssh가 끊김 | ssh -t admin@IP sudo poweroff 또는 VirtualBox 머신 → ACPI 종료 |
| swaks가 Helo string required | --helo를 주지 않음 | --helo <서버이름> 추가 |
| clamav-update가 설치 안 됨 | Rocky 10 EPEL에서 패키지 이름이 clamav-freshclam으로 바뀜 | dnf provides '*/freshclam'으로 확인 |

> 📷 원본 워크북 캡처: 첫 발송 실패: 550 User unknown → 반송 알림 deferred

## 5일차

| 증상 | 원인 | 해결 |
|---|---|---|
| 릴레이 시험이 454 4.7.1 (임시 거부) | 기본값 defer_unauth_destination | reject_unauth_destination → 554 |
| 설정을 바꿨는데도 그대로 454 | 시험하는 쪽(mail1)에서 바꿈. 거부는 받는 쪽(--server) 설정 | 상대 서버에도 적용 |
| 로그 시각이 하루 전(Oct 21 21:42)으로 찍힘 | 켜진 상태 스냅샷에서 복원되어 메모리의 시계로 시작 | ns1 → mail1·2 순서로 sudo chronyc makestep. 앞으로 꺼진 스냅샷만 복원 |
| openssl s_client 출력 없음 → Permission denied ... lab-root-ca.crt | step이 만든 root_ca.crt가 600이고 sudo cp가 권한을 그대로 가져감 | chmod 644 (루트 인증서는 공개 파일). 2>/dev/null이 오류를 숨김 |
| mail2에 993과 143이 함께 열림 | heredoc 첫 줄을 <<'EOF(따옴표 빠짐)로 입력해 아무것도 안 쓰임 | local.conf 전체를 덮어쓰기(tee)로 다시 작성 |
| Rspamd 헤더가 안 붙음 | milter_headers 기본값 skip_local = true (사설 IP는 내부로 보고 생략) | skip_local = false |
| Authentication-Results: none, SPF 검사 생략 | local.d/options.inc는 기본값에 덧붙임(merge)이라 10.10.0.0/16이 남음 | override.d/options.inc로 옮겨 값 교체. rspamadm configdump options로 확인 |
| zone 수정 명령에서 No such file, DKIM TXT가 안 보임 | zone 명령을 mail1에서 실행 / 공개키를 ns1에 보내기 전에 추가 | 프롬프트가 ns1인지 확인. scp로 보낸 뒤 추가 |
| zone reload up-to-date | serial을 안 올려 바뀐 것이 없다고 판단 | serial 올린 뒤 다시 reload |
| mail2 → mail1 dkim=none | mail2에 dkim_signing.conf가 없어 기본 selector dkim으로 키를 찾음 | 서명 설정 추가 후 재시작. Rspamd 로그의 cannot load dkim key 경로 확인 |

## 6일차

| 증상 | 원인 | 해결 |
|---|---|---|
| 위조 메일이 spf=none, dmarc=none (6.40점) | HELO evil.test 조회 때 루트의 “test. 없음”을 Unbound가 캐시해 lab.test 조회까지 실패 | local-zone: "test." static + lab.test.·corp.test. transparent (6-3) |
| mail2는 고쳤는데 mail1만 계속 spf=none | Unbound 수정을 mail2만 확인하고 mail1에는 적용 안 함 | 양쪽 서버 모두 적용하고 헤더의 spf=·dmarc= 값으로 확인 |
| 첫 위조 메일이 451 4.7.1 Try again later | 처음 보는 발송지에 그레이리스트가 먼저 작동 (정상) | 잠시 뒤 다시 발송 |
| 위조 메일이 받은 편지함에 X-Spam: Yes만 달고 들어옴 | Rspamd의 quarantine은 헤더·점수만 추가 | Sieve로 Junk 이동 (6-7) |
| 비밀번호가 맞는데 인증 실패 | 한글 입력 상태로 비밀번호 입력 | 영문 입력으로 비밀번호 다시 설정 |
| mail2에서 user05 인증 실패 | user05는 mail1 계정 (10명씩 분산) | mail2는 user11~20으로 시험 |
| php: command not found | 웹용 php-fpm만 있고 터미널용 php-cli가 없음 | sudo dnf install -y php-cli |
| config.inc.php 설정이 두 번 들어감 / 백업 실패 | EPEL 패키지는 이 파일을 만들지 않음. tee -a가 <?php 없는 새 파일을 만들었고 명령을 섞어 붙여 두 번 실행 | 삭제 후 <?php로 시작하는 파일을 tee로 새로 작성 |
| mail2 DB 만들기 실패 bash: : No such file or directory | 복사 때 닫는 "가 빠져 > 프롬프트가 뜨고 Ctrl+C로 취소해 SQL 변수가 비었음 | SQL=... 줄부터 다시 실행 |
| swaks 한글 제목이 깨짐 | swaks가 한글 제목을 인코딩하지 않음 | 시험 메일 제목은 영어로 |
| 웹메일에 스팸 편지함이 안 보임 | 창이 좁아 폴더 목록이 접힘. 상단 “스팸 편지함” 버튼은 신고 버튼 | 폴더 아이콘 클릭 또는 창 최대화 |
| Wireshark hosts 파일이 적용 안 됨 | 메모장이 hosts.txt로 저장 | 확장자 제거 |

## 7일차

| 증상 | 원인 | 해결 |
|---|---|---|
| mon1 lan 연결에 10.10.0.228(ns1 IP)이 남아 있음 | 복제 원본이 ns1 설정 시점의 복사본 | 네트워크를 켜기 전에 10.10.0.231로 바꾼 뒤 con up |
| 복제 기본값이 “NAT 어댑터 MAC만 포함” | 그대로 두면 브리지·호스트 전용 MAC이 원본과 같아짐 | “모든 네트워크 어댑터의 새 MAC 주소 생성” 선택 |
| mon1 nmcli con mod 실패 | 802-3ethernet(하이픈 누락), 옵션 사이 띄어쓰기 누락 | 명령을 짧게 나눠 입력, 802-3-ethernet.mac-address |
| mon1 창에서 ns1 zone 파일을 열려고 함 (No such file) | 창 착각 (창이 4개) | 프롬프트로 서버 확인. 터미널 탭 이름을 서버 이름으로 |
| rspamadm configtest에 task_timeout 8.00 is less than maximum symbols cache timeout 9.00 | ClamAV 등 검사가 늘어 검사 시간 한도가 빠듯 | syntax OK면 동작함. 8-4의 task_timeout = 10s |
| mon1 위조 메일이 451 없이 바로 250 | 그레이리스트는 “보낸 네트워크(/19) + 보낸 사람 + 받는 사람” 조합을 기억. 전날 같은 조합이 통과 | 451을 보이려면 처음 쓰는 받는 사람으로 보내고 5분 대기 |

## 8일차

| 증상 | 원인 | 해결 |
|---|---|---|
| Rspamd가 멈춘 동안 GTUBE가 받은 편지함에 들어옴 | milter_default_action 기본값 accept | tempfail → 451 (8-4) |
| clamd만 멈춘 동안 바이러스 메일이 스팸 편지함에 배달됨 | Rspamd가 CLAM_VIRUS_FAIL을 기록만 하고 다른 점수로 add header 처리 | force_actions로 soft reject(451). 이미 배달된 시험 메일은 sudo doveadm expunge -u user11 mailbox Junk subject "..."로 삭제 |
| unbound 복구만 15~16초 | 재시작마다 unbound-anchor.service가 인터넷에서 루트 앵커를 받으려 약 14초 대기 | systemctl mask unbound-anchor.service unbound-anchor.timer → 2.3초 |
| 어제 측정 기록을 보려니 -- No entries -- | journal이 메모리에만 저장돼 VM을 끄면 사라짐. 폴더만 만들어서는 안 바뀜 | journald.conf.d에 Storage=persistent (8-7) |
| 웹훅 파일 크기가 534바이트, 내용이 read -s -p "Webhook URL...로 시작 | 프롬프트 줄째로 붙여넣어 명령 문자열이 URL 자리에 들어감 | read -s -p "URL: " U 후 URL만 붙여넣기. echo ${#U}로 길이 확인 |
| blackbox_exporter 압축 풀기 실패 | 최소 설치에 tar 없음 | sudo dnf install -y tar 먼저 |
| Prometheus 그래프에 2~3초 끊김이 안 보임 | 짧은 끊김이 기본 해상도에 묻힘 | min_over_time(probe_success[5s]), 해상도 1s |

> 📷 원본 워크북 캡처: D8-04a Rspamd 정지 + accept: GTUBE가 그대로 통과

## 9일차

| 증상 | 원인 | 해결 |
|---|---|---|
| Grafana 데이터 소스 저장 시 dial tcp [::1]:9090: connect: permission denied | ① SELinux가 grafana의 9090 연결을 막음 (AVC grafana_t → websm_port_t) ② localhost가 IPv6 [::1]로 해석됨 | setsebool -P grafana_can_tcp_connect_prometheus_port on, URL을 http://127.0.0.1:9090으로 |
| 데이터 소스가 연결 안 됨 | 종류를 Wild GraphQL Data Source로 잘못 고름 | 기본 Prometheus 선택 |
| recover 결과가 6.2초로 길게 나옴 | sudo 비밀번호 입력 시간이 측정에 섞임 | 측정 전에 sudo -v |
| 호스트에서 mon1로 scp할 때 yes가 입력 안 됨 | 한글 입력 상태 | scp -o StrictHostKeyChecking=accept-new ... |
| 대시보드에 부팅 직후 postfix 끊김 1 | postfix가 뜨기 전에 mon1이 먼저 점검 (장애 아님) | 무시 |

> 📷 원본 워크북 캡처: Grafana → Prometheus 연결 실패와 SELinux 원인

## 10일차

| 증상 | 원인 | 해결 |
|---|---|---|
| mon1 ssh 지문이 ns1과 같음 | VirtualBox 복제는 MAC만 새로 만들고 /etc/ssh 키와 machine-id는 그대로 복사 | mon1에서 키 삭제 후 ssh-keygen -A, systemd-machine-id-setup, 재부팅. 호스트에서 ssh-keygen -R 10.10.56.104 (7-4에 반영) |
| mon1 prometheus만 Restart=on-failure | 패키지 기본값 | drop-in 10-restart.conf (8-3에 반영) |
| mon1 dig: command not found | bind-utils 미설치 | NAT 켜고 sudo dnf install -y bind-utils |
| Thunderbird 자동 찾기 실패 | .test를 인터넷에서 찾으려 함 | 수동 설정 |
| Thunderbird 보내는 서버 연결 실패 | 보내는 서버에 mail2 주소(.230)가 들어감 | .229로 수정 |
| 8일차에 넣은 Thunderbird 계정이 사라짐 | 계정 설정이 저장되지 않음 | 처음부터 다시 추가 |
| 호스트 Wireshark “이더넷”에 993 패킷이 안 잡힘 | 호스트와 브리지 VM 사이 통신은 VirtualBox 안에서 바로 오감 | sshdump로 mail1 enp0s8에서 녹화 (10-5) |
| 443이 Client Hello 없이 TLSv1.2 · Ignored Unknown Record로 표시 | 브라우저가 녹화 전에 열어 둔 연결을 재사용, 핸드셰이크를 못 봐서 겉 헤더(0x0303)만으로 표시 | 브라우저를 모두 끄고 녹화 시작 후 시크릿 창으로 접속 |
| smtp.req.command == "STARTTLS"가 0건 | 587 통신이 없는 녹화 파일을 열어 둔 상태 | 587 파일인지 tcp.port == 587로 먼저 확인, 검색은 frame contains "…"로 |
| 프로토콜 계층 통계에서 5일차가 TLS 100%로만 나옴 | 표시 필터(tls.app_data)가 걸린 채 열어 필터에 맞는 패킷만 셈 | 필터를 지운 뒤 다시 열기 (10-6) |

