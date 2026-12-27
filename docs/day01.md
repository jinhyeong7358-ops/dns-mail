# 1일차 (10/16) — ns1 설치와 네트워크 3개 분리

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

목표는 ns1 VM에 어댑터 3개(NAT·브리지·호스트 전용)를 붙이고, 기본 경로가 NAT 하나만 남게 고정 IP를 설정하는 것이다. 끝났을 때 상태는 아래 표와 같다.

| 인터페이스 | 어댑터 | 주소 | 프로필 | 기본 경로 |
|---|---|---|---|---|
| enp0s3 | NAT | 10.0.2.15/24 (DHCP) | enp0s3 | 있음 (via 10.0.2.2) |
| enp0s8 | 브리지 (강의실) | 10.10.0.228/24 (고정) | lan | 없음 |
| enp0s9 | 호스트 전용 (관리) | 10.10.56.101/24 (고정) | mgmt | 없음 |

## 1-1. VirtualBox 어댑터 3개 설정 (GUI)

명령 없이 VirtualBox 설정 화면에서 한다. 어댑터 1 = NAT, 어댑터 2 = 어댑터에 브리지, 어댑터 3 = 호스트 전용 어댑터. 어댑터 종류는 세 개 모두 기본값 Intel PRO/1000 MT Desktop (82540EM)을 둔다.

브리지로 연결할 호스트 랜카드는 “어댑터 종류”가 아니라 위쪽 “이름” 칸에서 고른다.

> 📷 원본 워크북 캡처: 어댑터 종류 목록 (기본값 82540EM 유지)

## 1-2. Rocky Linux 10.2 설치 (GUI)

설치 화면에서 호스트 이름 ns1.lab.test, 시간대 Asia/Seoul, Minimal Install, 자동 파티션을 고른다. admin 계정을 관리자(wheel)로 만들고 root는 비활성으로 둔다. enp0s8·enp0s9는 설치 후 nmcli로 설정한다.

> 📷 원본 워크북 캡처: NETWORK & HOST NAME: 어댑터 3개 인식

> 📷 원본 워크북 캡처: INSTALLATION SUMMARY

> 📷 원본 워크북 캡처: 첫 로그인: 커널 6.12.0-211.16.1

## 1-3. 관리망(enp0s9) 고정 IP — VM 콘솔

ssh가 아직 안 되므로 이 단계만 VM 콘솔에서 친다. 호스트 전용 랜카드에 프로필 mgmt를 만들어 10.10.56.101을 주고, 기본 경로는 만들지 않게 한다.

```bash
# enp0s9에 고정 IP 프로필 mgmt 생성 (never-default = 이 랜카드로는 기본 경로 안 만듦)
sudo nmcli con add type ethernet ifname enp0s9 con-name mgmt \
  ipv4.method manual ipv4.addresses 10.10.56.101/24 \
  ipv4.never-default yes ipv6.method disabled

# 프로필 활성화
sudo nmcli con up mgmt
# 기대 결과: Connection successfully activated
```

## 1-4. 호스트 PC에서 ssh 접속과 작업 기록 시작

여기부터는 Windows PowerShell의 ssh 창에서 작업한다(복사·붙여넣기 가능). 첫 접속 때 호스트 키 등록 질문에 yes를 입력한다.

```bash
# 호스트 PC → ns1 관리망 주소로 접속
ssh admin@10.10.56.101
```

```bash
# 로그 폴더를 만들고, 이후 터미널 입출력을 파일에 이어서(-a) 기록
mkdir -p ~/logs && script -a ~/logs/D1-ns1.log
# 기대 결과: Script started, output log file is '/home/admin/logs/D1-ns1.log'.
# 기록 종료는 exit
```

> 📷 원본 워크북 캡처: PowerShell ssh 접속 성공

## 1-5. 패키지 업데이트와 재부팅

설치 직후 모든 패키지를 최신으로 올리고, 새 커널로 부팅한다.

```bash
# 전체 패키지 업데이트 (커널 6.12.0-211.66.1 설치됨)
sudo dnf -y update
# 기대 결과: 마지막 줄 Complete!

# 재부팅 (ssh 연결이 끊김)
sudo reboot
```

재부팅이 끝나면 PowerShell에서 다시 접속하고 기록을 이어서 켠다.

```bash
ssh admin@10.10.56.101
```

```bash
# 같은 로그 파일에 이어서 기록
script -a ~/logs/D1-ns1.log

# 남은 업데이트가 있는지 확인
sudo dnf check-update
# 기대 결과: 패키지 목록 없이 프롬프트로 돌아옴 = 남은 업데이트 없음
```

> 📷 원본 워크북 캡처: 업데이트 완료, 재부팅, ssh 재접속

## 1-6. 설치 직후 기본 상태 기록

런북의 “기본값 vs 우리 설정” 비교용으로, 아무것도 바꾸기 전 상태를 한 번에 찍어 둔다.

```bash
# OS 버전 → Rocky Linux release 10.2 (Red Quartz)
cat /etc/rocky-release

# SELinux 모드 → Enforcing
getenforce

# 랜카드별 방화벽 zone → public (default): enp0s3 enp0s8 enp0s9
sudo firewall-cmd --get-active-zones

# 기본 zone의 허용 규칙 전체 → services: cockpit dhcpv6-client ssh
sudo firewall-cmd --list-all

# 랜카드별 IP 한 줄 요약
ip -br a

# 라우팅 표 (default 줄이 몇 개인지 본다)
ip route

# NetworkManager 프로필 목록 → enp0s3, enp0s8, mgmt, lo
nmcli con show

# 시간대와 NTP 동기화 → Asia/Seoul, synchronized: yes
timedatectl
```

여기서 ip route에 default가 두 줄(enp0s3, enp0s8) 나왔다. 설치 때 자동으로 생긴 enp0s8 프로필이 강의실 DHCP에서 기본 경로까지 받은 것이고, 다음 단계에서 고친다.

> 📷 원본 워크북 캡처: release, SELinux, zone 확인

> 📷 원본 워크북 캡처: 기본 상태 전체: default가 2줄

## 1-7. 브리지(enp0s8) 고정 IP와 기본 경로 정리

IP를 넣기 전에 충돌부터 확인하고, 두 번째 기본 경로를 없앤 뒤 고정 IP 프로필 lan으로 교체한다.

```bash
# 10.10.0.228을 이미 쓰는 장비가 있는지 확인 (-D = 중복 감지)
sudo arping -D -c 3 -I enp0s8 10.10.0.228
# 기대 결과: Received 0 response(s) = 아무도 안 씀 → 사용 가능

# 자동 프로필에서 기본 경로 끌기 → 다시 올려 적용
sudo nmcli con mod enp0s8 ipv4.never-default yes ipv6.method disabled
sudo nmcli con up enp0s8

# default가 enp0s3 한 줄만 남았는지 확인
ip route
ip -br a
```

```bash
# 자동 프로필 삭제
sudo nmcli con delete enp0s8

# 고정 IP 프로필 lan 생성
sudo nmcli con add type ethernet ifname enp0s8 con-name lan \
  ipv4.method manual ipv4.addresses 10.10.0.228/24 \
  ipv4.never-default yes ipv6.method disabled

# 활성화
sudo nmcli con up lan

# 최종 확인
ip -br a
# 기대 결과: enp0s8 UP 10.10.0.228/24
ip route
# 기대 결과: default via 10.0.2.2 dev enp0s3 한 줄만
```

> 📷 원본 워크북 캡처: arping 확인과 never-default 적용

> 📷 원본 워크북 캡처: 최종 상태: lan 10.10.0.228, default 1줄

## 1-8. 1일차 확인 목록

- [ ] ip -br a에 enp0s3 10.0.2.15, enp0s8 10.10.0.228, enp0s9 10.10.56.101이 보인다
- [ ] ip route의 default가 enp0s3 한 줄뿐이다
- [ ] 호스트 PC에서 ssh admin@10.10.56.101이 된다
- [ ] sudo dnf check-update 결과가 비어 있다
- [ ] ~/logs/D1-ns1.log에 작업 기록이 남아 있다
