# DNS & Mail — DNS부터 메일까지 직접 만들고, 지키고, 살린다

- 기간: 2026-10 (10일, 하루에 관문 하나씩)
- 팀: 3명 (김진형 팀장, 팀원 2명)
- 환경: VirtualBox VM 4대, Rocky Linux 10.2

## 무엇을 만들었나

회사 2곳(`lab.test`, `corp.test`)이 서로 메일을 주고받는 환경을 VM 4대로 만들었습니다.

| 목표 | 방법 |
|---|---|
| 신뢰 | DNSSEC로 DNS 답이 위조되지 않았는지 확인 |
| 보안 | TLS 암호화, 로그인 인증, SPF·DKIM·DMARC, 스팸·바이러스 필터 |
| 가용성 | 서비스가 죽으면 systemd가 자동으로 다시 켬(2.6초), 1초 단위 감시, 알림 |

## 전체 구성 (팀 작업)

| 서버 | 역할 | 프로그램 |
|---|---|---|
| ns1 | DNS 권한 서버, 시간 기준, 인증서 발급 | BIND, chrony |
| mail1 (lab.test) | 메일 서버 | Postfix, Dovecot, Rspamd, ClamAV, Unbound, Valkey, nginx + Roundcube |
| mail2 (corp.test) | 메일 서버 (상대 회사) | mail1과 같은 구성 |
| mon1 | 바깥에서 감시, 위조 메일 발송 시험 | blackbox_exporter, Prometheus, Grafana |

메일 한 통이 가는 길: 웹메일(HTTPS) → Postfix 587 → Rspamd 검사 → 상대 서버 25(TLS) → Dovecot → 메일함

네트워크는 강의실망·관리망·NAT 3개로 나누고, 인터넷 출구는 NAT 하나로 정해 NAT를 꺼도 서비스가 동작하게 했습니다.

## 내 담당

| 한 일 | 내용 |
|---|---|
| 팀장 | 프로젝트 기획, Jira 일정 관리(하루 관문 1개, 매일 작업 보고서) |
| DNS·BIND·DNSSEC 정리와 발표 | ns1 BIND 설정(`recursion no`, `allow-transfer none`, 질문 허용 범위 축소), zone 3개(lab.test, corp.test, 역방향), DNSSEC(`dnssec-policy default`, ECDSA P-256) 구성을 정리하고 발표 |
| OSI 7계층·전체 구조 | 메일 한 통이 7계층을 거쳐 가는 과정과 전체 아키텍처 정리 |
| mon1 서버 구축 | 메일 서버 밖에 둔 네 번째 VM. 바깥에서 서비스를 감시하고 위조 메일 발송 시험에 사용 |
| 발표 | 주제 개요, 일정, DNS 기초, BIND 구축, OSI 7계층, 전체 구조 |

## 팀원 담당

- 팀원D: 메일 서버 구축, 암호화·인증·필터 기능 구현과 검증, 워크북 작성
- 팀원C: 문제 원인 분석과 해결, 시연 시나리오, 시연 영상

## 팀 워크북 (팀 작업)

팀 3명이 같이 쓴 워크북을 일차별 문서로 옮겼습니다. 서버에서 실제로 친 명령과 기대 결과가 순서대로 들어 있습니다. 내부 IP는 `10.10.x.x`로 바꿔 적었고 캡처 그림은 넣지 않았습니다.

| 문서 | 내용 |
|---|---|
| [읽는 법](docs/00-how-to-read.md) | 표기 규칙, 명령 출처 |
| [1일차](docs/day01.md) | ns1 설치와 네트워크 3개 분리 |
| [2일차](docs/day02.md) | ns1 DNS·시간 서버, mail1·mail2 복제 |
| [3일차](docs/day03.md) | DNSSEC 서명, 검증 리졸버, step CLI 인증서 |
| [4일차](docs/day04.md) | 방화벽 zone 분리, Postfix·Dovecot, 평문 송수신 |
| [5일차](docs/day05.md) | 릴레이 차단, TLS·IMAPS, Rspamd, SPF·DKIM·DMARC |
| [6일차](docs/day06.md) | 사용자 계정, 587 인증 발송, 웹메일(Roundcube), 스팸함 분류 |
| [7일차](docs/day07.md) | GTUBE·ClamAV 차단, mon1 추가, 위조 메일 시연 |
| [8일차](docs/day08.md) | mon1 모니터링, 자동 재시작과 복구 시간표, Slack 알림 |
| [9일차](docs/day09.md) | Grafana 대시보드, NAT 끄기 점검, 설정 백업 |
| [10일차](docs/day10.md) | Thunderbird, 부하 점검, NAT 끈 시연 리허설 |
| [트러블슈팅](docs/troubleshooting.md) | 일차별로 막혔던 일과 해결 |
| [부록](docs/appendix-grafana-dashboard.md) | Grafana 대시보드 JSON |

## 배운 것

- zone 파일을 고칠 때는 serial 올리기 → `named-checkzone` → reload 순서를 지켜야 다른 서버가 바뀐 내용을 받습니다.
- 감시를 안(프로세스 상태)과 밖(포트 접속) 둘 다 둬야 "프로세스는 살아 있는데 응답이 없는" 경우를 잡을 수 있습니다.
