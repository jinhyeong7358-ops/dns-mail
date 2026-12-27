# 7일차 (10/23) — GTUBE·ClamAV 차단, mon1 추가, 위조 메일 시연

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

양쪽 메일 서버가 스팸 시험 문자열(GTUBE)과 바이러스 시험 파일(EICAR)을 554로 거부하고 정상 메일은 받은 편지함에 도착하게 한다. 네 번째 VM mon1을 만들어 공격자 역할로 위조 메일을 보낸다.

| VM | 호스트 이름 | 브리지 lan | 관리망 mgmt | RAM |
|---|---|---|---|---|
| mon1 (신규) | mon1.lab.test | 10.10.0.231 | 10.10.56.104 | 2 GB |

켜는 순서는 ns1 → mail1 → mail2 → mon1, 끄는 순서는 그 반대다. ns1이 다른 서버에 DNS와 시간을 나눠 주기 때문이다.

## 7-1. [mail1·mail2] 시작 점검

매일 켜자마자 같은 점검을 한다. SPF 조회가 되면 DNS·DNSSEC 경로가 살아 있다는 뜻이다.

```bash
systemctl is-active postfix dovecot rspamd valkey unbound nginx php-fpm   # 전부 active
chronyc tracking | grep -E "System time|Leap"                           # 오차 0.00x초, Normal
dig @127.0.0.1 lab.test TXT +short                                       # → "v=spf1 mx -all"
dig @127.0.0.1 corp.test TXT +short
free -h | grep Mem
```

## 7-2. GTUBE 스팸 시험 (ClamAV 붙이기 전)

Rspamd만으로 먼저 시험해 두면 나중에 문제가 생겨도 Rspamd와 ClamAV 중 어느 쪽인지 나눠 볼 수 있다.

```bash
# [mail2 → mail1] → 554 5.7.1 Gtube pattern
swaks --server 10.10.0.229 --helo mail2.corp.test \
      --from user11@corp.test --to user01@lab.test \
      --header "Subject: D7 GTUBE test" \
      --body 'XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X'
```

> 📷 원본 워크북 캡처: GTUBE → 554 5.7.1 Gtube pattern

```bash
# [mail1 → mail2]
swaks --server 10.10.0.230 --helo mail1.lab.test \
      --from user01@lab.test --to user11@corp.test \
      --header "Subject: D7 GTUBE test 2" \
      --body 'XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X'

# [받은 쪽] 거부 기록
sudo grep "GTUBE" /var/log/rspamd/rspamd.log | tail -1
sudo grep -E "milter-reject|554" /var/log/maillog | tail -2
```

## 7-3. [mail1·mail2] ClamAV 바이러스 검사

순서는 서명 내려받기 → clamd 단독 검사 → Rspamd 연결 → 메일 시험이다. 서명을 메모리에 올리면 약 1 GB를 더 쓰므로 메일 서버 RAM을 5 GB로 둔다.

```bash
# 패키지 확인 (Rocky 10은 clamav-update 대신 clamav-freshclam)
rpm -q clamav clamd clamav-freshclam || sudo dnf install -y clamav clamd clamav-freshclam

# NAT(enp0s3)가 켜져 있어야 서명을 받을 수 있음
nmcli -t -f NAME,DEVICE con show --active | grep enp0s3

# 서명 내려받기 → main.cvd, daily.cvd, bytecode.cvd 각각 Database test passed
sudo freshclam
ls -lh /var/lib/clamav/
```

```bash
# clamd를 서버 안(127.0.0.1:3310)에서만 열기
sudo cp -a /etc/clamd.d/scan.conf /etc/clamd.d/scan.conf.orig
sudo tee -a /etc/clamd.d/scan.conf > /dev/null <<'EOF'

# ===== D7: Rspamd 연동 (로컬 TCP만) =====
TCPSocket 3310
TCPAddr 127.0.0.1
EOF

sudo setsebool -P antivirus_can_scan_system on
sudo systemctl enable --now clamd@scan
systemctl is-active clamd@scan
sudo ss -ltnp | grep 3310      # → 127.0.0.1:3310
free -h | grep Mem             # used가 약 1 GB 늘어남
```

```bash
# clamd 단독 검사용 EICAR 시험 파일 (실제 바이러스 아님)
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > ~/eicar.com
clamdscan -c /etc/clamd.d/scan.conf --stream ~/eicar.com
# 기대 결과: ~/eicar.com: Eicar-Signature FOUND
```

> 📷 원본 워크북 캡처: clamdscan → Eicar-Signature FOUND

```bash
# Rspamd ↔ ClamAV 연결 (발견하면 점수와 상관없이 거부)
sudo tee /etc/rspamd/local.d/antivirus.conf > /dev/null <<'EOF'
clamav {
  type = "clamav";
  servers = "127.0.0.1:3310";
  symbol = "CLAM_VIRUS";
  action = "reject";
  message = '${SCANNER}: virus found: "${VIRUS}"';
  scan_mime_parts = true;
  scan_text_mime = true;
  log_clean = true;
}
EOF

sudo rspamadm configtest && sudo systemctl restart rspamd
systemctl is-active rspamd
```

```bash
# [mail1 → mail2] EICAR 첨부 → 554 5.7.1 clamav: virus found: "Eicar-Signature"
swaks --server 10.10.0.230 --helo mail1.lab.test \
      --from user01@lab.test --to user11@corp.test \
      --header "Subject: D7 EICAR test" \
      --attach @/home/admin/eicar.com

# [mail2 → mail1] 반대 방향
swaks --server 10.10.0.229 --helo mail2.corp.test \
      --from user11@corp.test --to user01@lab.test \
      --header "Subject: D7 EICAR test mail1" \
      --attach @/home/admin/eicar.com

# [받은 쪽] 탐지 기록
sudo grep "CLAM_VIRUS" /var/log/rspamd/rspamd.log | tail -1
```

> 📷 원본 워크북 캡처: EICAR 첨부 → 554 5.7.1 clamav: virus found

```bash
# [mail1 → mail2] 정상 메일은 통과 → [1.90/15.00] no action, status=sent ... Saved
swaks --server 10.10.0.230 --helo mail1.lab.test \
      --from user01@lab.test --to user11@corp.test \
      --header "Subject: D7 clean mail test" --body "normal mail after ClamAV"
```

## 7-4. mon1 만들기 (복제)

base(또는 ns1-D1 스냅샷)를 완전한 복제, 모든 네트워크 어댑터의 새 MAC 주소 생성으로 복제하고 RAM 2 GB로 둔다. 복제본에는 ns1의 이름과 IP(10.10.0.228)가 남아 있으므로 네트워크를 올리기 전에 바꾼다.

```bash
# [mon1 콘솔] 이름과 관리망 (MAC 고정 해제)
sudo hostnamectl set-hostname mon1.lab.test
sudo nmcli con mod mgmt connection.interface-name enp0s9 802-3-ethernet.mac-address "" ipv4.addresses 10.10.56.104/24

# 브리지에 남은 ns1 IP를 확인하고 바꾼 뒤 올림
nmcli -g connection.interface-name,802-3-ethernet.mac-address,ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns,connection.zone con show lan
sudo nmcli con mod lan ipv4.addresses 10.10.0.231/24
sudo nmcli con mod lan connection.zone public connection.autoconnect yes
sudo nmcli con mod mgmt connection.zone internal connection.autoconnect yes
nmcli -g ipv4.addresses con show lan     # → 10.10.0.231/24
sudo nmcli con up lan
sudo nmcli con up mgmt
ip -br a
```

```bash
# [mon1 콘솔] 복제 원본과 같은 machine-id·ssh 호스트 키를 새로 (빠뜨리면 ns1과 지문이 같아짐)
sudo rm -f /etc/machine-id && sudo systemd-machine-id-setup
sudo rm -f /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo restorecon -Rv /etc/ssh
sudo reboot
```

```bash
# [호스트 PC] 처음 접속하기 전 예전 키 지우기
ssh-keygen -R 10.10.56.104
ssh admin@10.10.56.104
```

```bash
# [mon1] 방화벽: ssh는 internal에만, cockpit 제거 (8일차 Prometheus가 9090 사용)
sudo firewall-cmd --permanent --zone=public --remove-service=ssh
sudo firewall-cmd --permanent --zone=public --remove-service=cockpit
sudo firewall-cmd --permanent --zone=internal --remove-service=cockpit
sudo firewall-cmd --reload
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --list-services

# 다른 서버까지
ping -c2 10.10.0.228
ping -c2 10.10.0.229
ping -c2 10.10.56.101
```

```bash
# [mon1] 서버 4대 이름 등록
sudo tee -a /etc/hosts > /dev/null <<'EOF'
10.10.0.231   mon1.lab.test   mon1
10.10.0.228   ns1.lab.test    ns1
10.10.0.229   mail1.lab.test  mail1
10.10.0.230   mail2.corp.test mail2
EOF
tail -4 /etc/hosts
```

## 7-5. [ns1] mon1을 DNS와 시간 서버에 등록

우리는 vi로 고쳤다. 아래 명령은 같은 결과를 내는 붙여넣기용이다. serial은 두 zone 모두 2026102301로 올린다.

```bash
sudo cp -a /var/named/dynamic/lab.test.zone /var/named/dynamic/lab.test.zone.d7
sudo cp -a /var/named/10.10.0.rev /var/named/10.10.0.rev.d7

# lab.test: serial 올리고 mail1 줄 아래에 mon1 A 레코드
sudo sed -i -E 's/\( 20[0-9]{8} /( 2026102301 /' /var/named/dynamic/lab.test.zone
sudo sed -i '/^mail1 /a mon1    IN A   10.10.0.231' /var/named/dynamic/lab.test.zone

# 역방향: serial 올리고 PTR 추가
sudo sed -i -E 's/\( 20[0-9]{8} /( 2026102301 /' /var/named/10.10.0.rev
echo '231     IN PTR mon1.lab.test.' | sudo tee -a /var/named/10.10.0.rev > /dev/null

sudo named-checkzone lab.test /var/named/dynamic/lab.test.zone                 # → serial 2026102301, OK
sudo named-checkzone 0.10.10.in-addr.arpa /var/named/10.10.0.rev
sudo rndc reload

dig @127.0.0.1 mon1.lab.test +short          # → 10.10.0.231
dig @127.0.0.1 -x 10.10.0.231 +short       # → mon1.lab.test.
```

```bash
# [ns1] mon1에도 시간 제공
echo "allow 10.10.56.104" | sudo tee -a /etc/chrony.conf
sudo systemctl restart chronyd
```

```bash
# [mail1] mon1 이름이 DNSSEC 검증되어 풀리는지 → flags에 ad
dig @127.0.0.1 mon1.lab.test +dnssec | grep -E "flags:|^mon1"
```

> 📷 원본 워크북 캡처: mon1.lab.test A + RRSIG, flags에 ad

```bash
# [mon1] ns1을 시간 서버로 (pool·server·allow·local 줄은 모두 주석)
sudo cp -a /etc/chrony.conf /etc/chrony.conf.orig
sudo sed -i -E 's/^(pool|server|allow|local) /#&/' /etc/chrony.conf
echo "server 10.10.56.101 iburst" | sudo tee -a /etc/chrony.conf
sudo systemctl restart chronyd
chronyc sources        # → ^* 10.10.56.101

# 위조 시연용 도구
sudo dnf install -y epel-release
sudo dnf install -y swaks
swaks --version
```

## 7-6. [mon1] 위조 메일 시연

공격자 역할의 mon1이 user01@lab.test를 사칭해 mail2의 user11에게 보낸다. lab.test의 SPF는 MX(mail1)만 허용하므로 같은 도메인 이름의 mon1이 보내도 fail이다.

```bash
swaks --server 10.10.0.230 --helo evil.test \
      --from user01@lab.test --to user11@corp.test \
      --header "Subject: D7 spoof demo from mon1" \
      --body "Please send me your password."
```

mail2 웹메일(user11) 스팸 편지함 → 헤더에서 다음을 확인한다.

spf=fail ... does not designate 10.10.0.231 as permitted sender, dmarc=fail, 약 10점

Received: from evil.test (mon1.lab.test [10.10.0.231]) — 거짓 이름(HELO)과 함께 실제 IP·PTR 이름이 남는다

> 📷 원본 워크북 캡처: mail2 웹메일 user11 스팸 편지함의 D7 spoof demo

> 📷 원본 워크북 캡처: ), spf=fail, dmarc=fail, 10.00점]

처음 쓰는 “보낸 네트워크 + 보낸 사람 + 받는 사람” 조합이면 그레이리스트가 먼저 451을 돌려준다. 이미 통과한 조합이면 바로 250으로 접수된다.

## 7-7. [mail1·mail2] 사용자 계정 20개 로그인 점검

```bash
# [mail1] mail2는 user{11..20}
read -s -p "공통 비밀번호: " PW; echo
for u in user{01..10}; do
  if sudo doveadm auth test "$u" "$PW" >/dev/null 2>&1; then echo "$u OK"; else echo "$u FAIL"; fi
done; unset PW
```

> 📷 원본 워크북 캡처: mail1 user01~10 모두 OK

