# 2일차 (10/17, 10/19) — ns1 DNS·시간 서버, mail1·mail2 복제

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

ns1에 BIND로 zone 3개(lab.test, corp.test, 역방향)를 올리고 chrony 시간 서버를 만든다. ns1을 복제해 mail1·mail2를 만들고, 두 대가 ns1의 DNS와 시간을 쓰게 한다. 게이트는 다른 강의실 PC에서 nslookup mail1.lab.test 10.10.0.228 성공이다.

| VM | 호스트 이름 | 브리지 lan (enp0s8) | 호스트 전용 mgmt (enp0s9) |
|---|---|---|---|
| ns1 | ns1.lab.test | 10.10.0.228 | 10.10.56.101 |
| mail1 | mail1.lab.test | 10.10.0.229 | 10.10.56.102 |
| mail2 | mail2.corp.test | 10.10.0.230 | 10.10.56.103 |

## 2-1. [ns1] BIND 설치와 원본 백업

```bash
# BIND(DNS 서버)와 dig 등 질의 도구 설치
sudo dnf install -y bind bind-utils

# 설정 원본 보관 (나중에 바뀜 점 비교용)
sudo cp /etc/named.conf /etc/named.conf.orig
```

## 2-2. [ns1] named.conf 수정

설치 직후 BIND는 자기 자신(127.0.0.1)에만 답한다. 줄을 지우지 않고 값만 세 곳 바꾼다.

| 줄 | 기본값 | 바꾼 값 | 이유 |
|---|---|---|---|
| listen-on port 53 | { 127.0.0.1; } | { any; } | 모든 주소에서 질의 받음 |
| allow-query | { localhost; } | { 10.10.0.0/24; 10.10.56.0/24; localhost; } | 강의실망·관리망만 허용 |
| recursion | yes | no | 우리 도메인만 답함 |

```bash
sudo vi /etc/named.conf
```

vi 안에서 :를 누른 뒤 아래 치환 명령을 한 줄씩 붙여넣고 Enter를 친다. 앞의 :는 빼고 복사한다.

```text
%s/listen-on port 53 { 127.0.0.1; }/listen-on port 53 { any; }/
%s/allow-query     { localhost; }/allow-query     { 10.10.0.0\/24; 10.10.56.0\/24; localhost; }/
%s/recursion yes;/recursion no;/
```

그다음 파일 맨 끝(G로 이동, o로 새 줄)에 zone 3개를 붙여넣고 :wq로 저장한다.

```text
zone "lab.test" IN {
    type primary;
    file "lab.test.zone";
    allow-transfer { none; };
};
zone "corp.test" IN {
    type primary;
    file "corp.test.zone";
    allow-transfer { none; };
};
zone "0.10.10.in-addr.arpa" IN {
    type primary;
    file "10.10.0.rev";
    allow-transfer { none; };
};
```

```bash
# 문법 검사 (아무것도 안 나오면 통과)
sudo named-checkconf

# 끝부분 확인 (named.conf는 읽을 때도 sudo 필요)
sudo tail -20 /etc/named.conf
```

## 2-3. [ns1] zone 파일 3개 작성

각 블록을 EOF까지 통째로 한 번에 붙여넣는다. 한 줄씩 넣으면 >가 계속 나오고 앞 공백이 빠질 수 있다.

```bash
# 정방향 zone: lab.test (ns1, mail1 주소와 MX)
sudo tee /var/named/lab.test.zone > /dev/null <<'EOF'
$TTL 300
@       IN SOA ns1.lab.test. admin.lab.test. ( 2026101701 3600 900 604800 300 )
        IN NS  ns1.lab.test.
        IN MX  10 mail1.lab.test.
ns1     IN A   10.10.0.228
mail1   IN A   10.10.0.229
EOF
```

```bash
# 정방향 zone: corp.test (mail2 주소와 MX)
sudo tee /var/named/corp.test.zone > /dev/null <<'EOF'
$TTL 300
@       IN SOA ns1.lab.test. admin.lab.test. ( 2026101701 3600 900 604800 300 )
        IN NS  ns1.lab.test.
        IN MX  10 mail2.corp.test.
mail2   IN A   10.10.0.230
EOF
```

```bash
# 역방향 zone: IP → 이름(PTR)
sudo tee /var/named/10.10.0.rev > /dev/null <<'EOF'
$TTL 300
@       IN SOA ns1.lab.test. admin.lab.test. ( 2026101701 3600 900 604800 300 )
        IN NS  ns1.lab.test.
228     IN PTR ns1.lab.test.
229     IN PTR mail1.lab.test.
230     IN PTR mail2.corp.test.
EOF
```

```bash
# 소유자·권한·SELinux 라벨 맞추기 (/var/named에는 cd 못 하므로 전체 경로로)
sudo chown root:named /var/named/lab.test.zone /var/named/corp.test.zone /var/named/10.10.0.rev
sudo chmod 640 /var/named/lab.test.zone /var/named/corp.test.zone /var/named/10.10.0.rev
sudo restorecon -v /var/named/lab.test.zone /var/named/corp.test.zone /var/named/10.10.0.rev

# zone 파일 문법 검사 → 세 개 모두 "loaded serial 2026101701" + OK
sudo named-checkzone lab.test /var/named/lab.test.zone
sudo named-checkzone corp.test /var/named/corp.test.zone
sudo named-checkzone 0.10.10.in-addr.arpa /var/named/10.10.0.rev
```

## 2-4. [ns1] 서비스 시작, 방화벽, 질의 확인

```bash
# 지금 시작 + 부팅 때 자동 시작
sudo systemctl enable --now named
systemctl status named --no-pager
# 기대 결과: Active: active (running)

# DNS(53) 허용
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
```

```bash
dig @localhost mail1.lab.test +short       # → 10.10.0.229
dig @localhost mail2.corp.test +short      # → 10.10.0.230
dig @localhost MX lab.test +short          # → 10 mail1.lab.test.
dig @localhost -x 10.10.0.229 +short     # → mail1.lab.test. (역방향)
dig @10.10.0.228 mail1.lab.test +short   # → 10.10.0.229 (브리지 주소로 질의)
```

```bash
# 오늘 named 로그를 파일로 보관 ("all zones loaded", "running" 확인용)
sudo journalctl -u named --since today --no-pager > ~/logs/D2-named.log

# 원본과 비교 (백업 파일도 권한이 같아 sudo 필요)
sudo diff /etc/named.conf.orig /etc/named.conf > ~/logs/D2-named-diff.txt
```

## 2-5. [ns1] 프로젝트 시간 서버(chrony)

ns1은 인터넷 NTP와 맞추고, 메일 서버 두 대에만 시간을 준다. local stratum 10은 NAT를 꺼도 자기 시계로 계속 알려 주게 한다.

```bash
sudo tee -a /etc/chrony.conf > /dev/null <<'EOF'

# ns1 = project time source (serve mail1, mail2 only)
allow 10.10.56.102
allow 10.10.56.103
allow 10.10.0.229
allow 10.10.0.230
local stratum 10
EOF
```

```bash
# 끝 8줄로 추가됐는지 확인
tail -8 /etc/chrony.conf

sudo systemctl restart chronyd

# NTP(UDP 123) 허용
sudo firewall-cmd --permanent --add-service=ntp
sudo firewall-cmd --reload

# 동기화 상태: 잠시 뒤 ^* 표시가 붙은 서버가 현재 기준
chronyc sources
timedatectl
```

## 2-6. VirtualBox 정리 (GUI)

ns1을 sudo poweroff로 끄고 스냅샷 ns1-D2완료를 찍는다.

VirtualBox를 재시작하고 탐색기 창을 닫은 뒤 설정 → 일반 → 이름을 base → ns1로 바꾼다. 디스크 파일(base.vdi) 이름은 바꾸지 않는다.

네트워크 관리자 → 호스트 전용 네트워크 → DHCP 서버 사용 해제 (.101~ 자동 배정과 겹침 방지).

> 📷 원본 워크북 캡처: 호스트 전용 네트워크 DHCP 서버: 사용 안 함

## 2-7. mail1·mail2 복제와 정체성 변경

ns1 스냅샷 **ns1-D1(BIND 설치 전)**을 오른쪽 클릭 → 복제 → 완전한 복제, MAC 정책은 모든 네트워크 어댑터의 새 MAC 주소 생성을 고른다. 복제본은 ns1과 IP가 같으므로, 어댑터 2·3의 “케이블 연결됨”을 끄고 켜서 VM 콘솔에서 아래를 입력한다.

> 📷 원본 워크북 캡처: 복제 창: 완전한 복제 + 모든 네트워크 어댑터의 새 MAC 주소 생성

```bash
# [mail1 콘솔] mail2는 주석의 값으로 바꿔 입력
sudo hostnamectl set-hostname mail1.lab.test              # mail2: mail2.corp.test
sudo nmcli con mod lan ipv4.addresses 10.10.0.229/24    # mail2: 10.10.0.230/24
sudo nmcli con mod mgmt ipv4.addresses 10.10.56.102/24  # mail2: 10.10.56.103/24

# 복제 원본과 같은 machine-id·ssh 호스트 키를 새로 만듦 (경로 앞 / 빠뜨리지 않기)
sudo rm -f /etc/machine-id && sudo systemd-machine-id-setup
sudo rm -f /etc/ssh/ssh_host_*
sudo poweroff
```

케이블을 다시 연결하고 켜서, 호스트 PC에서 예전 호스트 키를 지우고 접속한다.

```bash
ssh-keygen -R 10.10.56.102
ssh admin@10.10.56.102
```

## 2-8. [mail1·mail2] DNS와 시간을 ns1에 연결

ns1을 DNS 1순위로 두고 NAT DNS는 2순위로 남겨 dnf 같은 외부 이름도 계속 풀리게 한다.

```bash
# [mail1] mail2는 검색 순서를 "corp.test lab.test"로
sudo nmcli con mod mgmt ipv4.dns 10.10.56.101 ipv4.dns-search "lab.test corp.test" ipv4.dns-priority 50

# ssh가 이 연결로 들어와 있으므로 con up 대신 reapply (접속 안 끊김)
sudo nmcli device reapply enp0s9

# 기대 결과: search lab.test corp.test / 첫 nameserver 10.10.56.101
cat /etc/resolv.conf

sudo dnf install -y bind-utils
```

```bash
# [mail1] 이름 확인
dig mail2.corp.test +short    # → 10.10.0.230
dig MX lab.test +short        # → 10 mail1.lab.test.
dig -x 10.10.0.228 +short   # → ns1.lab.test.

# [mail2] 이름 확인
dig mail1.lab.test +short     # → 10.10.0.229
dig MX corp.test +short       # → 10 mail2.corp.test.
```

```bash
# [mail1·mail2 공통] 인터넷 pool 대신 ns1을 시간 서버로
sudo sed -i 's/^pool /#pool /' /etc/chrony.conf
echo "server 10.10.56.101 iburst" | sudo tee -a /etc/chrony.conf
sudo systemctl restart chronyd

# 기대 결과: ^* 10.10.56.101 (처음엔 ^?, 1분쯤 뒤 ^*)
chronyc sources
```

```bash
# [mail2] 다른 VM까지 ping (관리망 · 브리지)
ping -c 2 10.10.56.101
ping -c 2 10.10.56.102
ping -c 2 10.10.0.229
```

## 2-9. D2 게이트 — 다른 강의실 PC에서

```bash
nslookup mail1.lab.test 10.10.0.228    # → Address: 10.10.0.229
nslookup mail2.corp.test 10.10.0.228   # → Address: 10.10.0.230
ping 10.10.0.228
```

