# 4일차 (10/21) — 방화벽 zone 분리, Postfix·Dovecot, 평문 송수신

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

ssh는 관리망에서만 열고, mail1·mail2가 TLS 없이 서로 메일을 주고받게 한다. 패킷을 녹화해 본문이 그대로 보이는 “TLS 적용 전” 증거를 남긴다(5일차에 비교).

## 4-1. [호스트 PC] 호스트 전용 DHCP 서버 끄기

GUI에서 끈 설정이 적용되지 않을 수 있어 VBoxManage로 끄고 확인한다. PowerShell 기준이며, VirtualBox를 기본 위치에 설치한 경우다.

```bash
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" dhcpserver modify --network="HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter" --disable

# 기대 결과: Enabled: No
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list dhcpservers
```

## 4-2. [ns1] DNSSEC 키·루트 CA 파일을 호스트 PC로 백업

같은 VM 안의 백업은 스냅샷을 되돌리면 함께 사라지므로 밖으로 꺼낸다.

```bash
# [ns1] 최소 설치에는 tar가 없음
sudo dnf install -y tar

# 키 파일(K*) 6개 + ~/ca 폴더를 한 파일로
sudo tar czf ~/ns1-keys-D3.tgz -C /var/named/dynamic $(sudo sh -c 'cd /var/named/dynamic && ls K*') -C ~ ca
sudo chown admin:admin ~/ns1-keys-D3.tgz && chmod 600 ~/ns1-keys-D3.tgz

# 내용 확인 → K*.key/.private/.state 6개, ca/ 아래 5개
tar tzf ~/ns1-keys-D3.tgz
```

```bash
# [호스트 PC] 받는 쪽에서 실행
scp admin@10.10.56.101:~/ns1-keys-D3.tgz D:\Rocky10.1\backup\
```

```bash
# [ns1] 받은 뒤 VM 안 복사본 삭제
rm ~/ns1-keys-D3.tgz
```

## 4-3. [세 대] 방화벽 zone 분리

관리망(enp0s9)을 internal zone으로 옮기고 ssh는 internal에만 둔다. 강의실·NAT 쪽(public)에는 서비스 포트만 남는다.

| 서버 | internal (enp0s9) | public (enp0s3, enp0s8) |
|---|---|---|
| ns1 | dns ntp ssh | dns ntp |
| mail1·mail2 | ssh | imaps smtp smtp-submission |

ns1은 internal에 dns·ntp를 먼저 열고 관리망을 옮긴다. 순서가 바뀌면 메일 서버의 DNS와 시간이 끊긴다.

```bash
# [ns1]
sudo firewall-cmd --permanent --zone=internal --add-service=dns --add-service=ntp
sudo firewall-cmd --permanent --zone=internal --remove-service=mdns --remove-service=samba-client --remove-service=dhcpv6-client --remove-service=cockpit

# 관리망을 internal로 (nmcli = 재부팅 후에도 유지, firewall-cmd = 지금 바로)
sudo nmcli con mod mgmt connection.zone internal
sudo firewall-cmd --zone=internal --change-interface=enp0s9

sudo firewall-cmd --permanent --zone=public --remove-service=ssh
sudo firewall-cmd --reload
```

```bash
# [mail1·mail2]
sudo firewall-cmd --permanent --zone=internal --remove-service=mdns --remove-service=samba-client --remove-service=dhcpv6-client --remove-service=cockpit
sudo nmcli con mod mgmt connection.zone internal
sudo firewall-cmd --zone=internal --change-interface=enp0s9

# 메일 포트 열고 public의 ssh 닫기
sudo firewall-cmd --permanent --zone=public --add-service=smtp --add-service=smtp-submission --add-service=imaps
sudo firewall-cmd --permanent --zone=public --remove-service=ssh
sudo firewall-cmd --reload
```

```bash
# [세 대 확인] internal: enp0s9 / public: enp0s8 enp0s3
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=internal --list-services
sudo firewall-cmd --zone=public --list-services
```

바꾼 뒤 새 PowerShell 창에서 ssh admin@10.10.56.101~.103 접속이 되는지 확인한다.

## 4-4. [mail1·mail2] Postfix 기본 설정 (TLS 임시 끄기)

smtpd/smtp_tls_security_level을 기본값 may로 두면 처음부터 암호화돼 “전” 캡처를 못 만든다. none은 5일차에 반드시 되돌리는 임시값이다.

```bash
# 패킷 녹화 도구
sudo dnf install -y tcpdump

# 원본 백업 후 현재 기본값 확인
sudo cp -a /etc/postfix/main.cf /etc/postfix/main.cf.orig
postconf -n
postconf smtpd_tls_security_level smtp_tls_security_level   # → 둘 다 may
```

```bash
# [mail1]
sudo postconf -e 'myhostname = mail1.lab.test' 'mydomain = lab.test' 'myorigin = $mydomain' 'inet_interfaces = all' 'inet_protocols = ipv4' 'mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain' 'mynetworks = 127.0.0.0/8' 'mailbox_transport = lmtp:unix:private/dovecot-lmtp' 'smtpd_tls_security_level = none' 'smtp_tls_security_level = none'
```

```bash
# [mail2]
sudo postconf -e 'myhostname = mail2.corp.test' 'mydomain = corp.test' 'myorigin = $mydomain' 'inet_interfaces = all' 'inet_protocols = ipv4' 'mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain' 'mynetworks = 127.0.0.0/8' 'mailbox_transport = lmtp:unix:private/dovecot-lmtp' 'smtpd_tls_security_level = none' 'smtp_tls_security_level = none'
```

| 설정 | 값 | 이유 |
|---|---|---|
| inet_interfaces | all | 상대 서버가 접속해야 함 (기본 localhost) |
| inet_protocols | ipv4 | IPv6 경로 지연 방지 |
| mydestination | + $mydomain | 자기 도메인 메일을 직접 받음 |
| mynetworks | 127.0.0.0/8 | 자기 자신만 릴레이 (넓히면 스팸 중계 서버) |
| mailbox_transport | lmtp:unix:private/dovecot-lmtp | 받은 메일을 Dovecot에 넘김 |
| smtpd/smtp_tls_security_level | none | 평문 캡처용 임시값 |

```bash
# 문법 검사 (출력 없으면 통과) → 시작
sudo postfix check
sudo systemctl enable --now postfix
sudo systemctl restart postfix

# 바뀜 값 비교, 25번 열림 확인 → 0.0.0.0:25 master
sudo diff /etc/postfix/main.cf.orig /etc/postfix/main.cf
sudo ss -tlnp | grep ':25 '
```

```bash
# [mail2 → mail1] 인사만 하고 끊기 → 220 mail1.lab.test ESMTP Postfix, 250 목록에 STARTTLS 없음
swaks --server 10.10.0.229 --helo mail2.corp.test --quit-after EHLO
```

## 4-5. [mail1·mail2] Dovecot (LMTP 배달, Maildir)과 테스트 계정

기본 conf.d는 건드리지 않고 우리 설정을 local.conf 하나에 모은다. 두 서버 동일하다.

```bash
sudo tee /etc/dovecot/local.conf > /dev/null <<'EOF'
protocols = imap lmtp
mail_location = maildir:~/Maildir
auth_username_format = %Ln

service lmtp {
  unix_listener /var/spool/postfix/private/dovecot-lmtp {
    mode = 0600
    user = postfix
    group = postfix
  }
}
EOF
```

| 설정 | 뜻 |
|---|---|
| mail_location = maildir:~/Maildir | 메일 한 통 = 파일 하나 |
| auth_username_format = %Ln | user11@corp.test에서 도메인을 떼고 user11로 계정을 찾음 |
| unix_listener … dovecot-lmtp | Postfix가 쓰는 소켓을 Postfix 폴더 안에 만듦 |

```bash
# 설정 검사 → CONFIG-OK
sudo doveconf -n > /dev/null && echo CONFIG-OK
sudo systemctl enable --now dovecot
systemctl is-active dovecot

# 소켓 생성 확인 → srw------- postfix postfix ... dovecot-lmtp
sudo ls -l /var/spool/postfix/private/dovecot-lmtp
```

> 📷 원본 워크북 캡처: Dovecot LMTP 소켓: srw——- postfix postfix

```bash
# 메일만 받고 서버 셸에는 못 들어오는 계정 (비밀번호는 6일차에)
# [mail1]
sudo useradd -m -s /sbin/nologin user01
sudo useradd -m -s /sbin/nologin user02

# [mail2]
sudo useradd -m -s /sbin/nologin user11
sudo useradd -m -s /sbin/nologin user12

# SELinux가 막은 것이 없는지 → <no matches>
sudo ausearch -m avc -ts recent
```

## 4-6. 송수신과 평문 패킷 증거

mail2에서 녹화를 먼저 켜고, mail1에서 보낸 뒤, mail2에서 Ctrl+C로 녹화를 멈춘다.

```bash
# [mail2] 녹화 시작 (같은 이름 파일이 있으면 먼저 sudo rm -f)
sudo tcpdump -i enp0s8 -s 0 -w /tmp/smtp-before.pcap port 25
```

```bash
# [mail1] 본문에 표식 문자열(secret-1234)을 넣어 발송
swaks --from user01@lab.test --to user11@corp.test --server 127.0.0.1 --helo mail1.lab.test --header "Subject: D4 plaintext test" --body "D4 plaintext body: secret-1234"
# 기대 결과: 250 2.0.0 Ok: queued as <큐번호>

# 전달 결과 → relay=mail2.corp.test[10.10.0.230]:25 ... status=sent
sudo journalctl -u postfix --since "10 min ago" --no-pager | grep "status="
```

> 📷 원본 워크북 캡처: D4-10 mail1 평문 발송: EHLO 목록에 STARTTLS 없음, 250 queued

```bash
# [mail2] 녹화 멈춘 뒤 (Ctrl+C → "15 packets captured" 등)

# 배달 확인 → relay=...[private/dovecot-lmtp] ... status=sent (... Saved)
sudo journalctl -u postfix --since "10 min ago" --no-pager | grep "status="
sudo ls -l /home/user11/Maildir/new/
sudo sh -c 'cat /home/user11/Maildir/new/*'    # 메일 파일 내용: Received 경로와 본문

# 평문 증거: 패킷에서 보낸 사람·받는 사람·제목·본문이 그대로 보임
sudo tcpdump -r /tmp/smtp-before.pcap -A 2>/dev/null | grep -E "EHLO|MAIL FROM|RCPT TO|Subject:|secret-1234"

# 녹화 파일 보관
mkdir -p ~/pcap && sudo cp /tmp/smtp-before.pcap ~/pcap/D4-smtp-before.pcap && sudo chown admin:admin ~/pcap/D4-smtp-before.pcap
```

> 📷 원본 워크북 캡처: mail2 user11 메일함에 도착한 메일

> 📷 원본 워크북 캡처: D4-14 패킷에 보낸 사람·받는 사람·제목·본문이 그대로 보임

```bash
# [mail2 → mail1] 반대 방향
swaks --from user11@corp.test --to user01@lab.test --server 127.0.0.1 --helo mail2.corp.test --header "Subject: D4 reply" --body "reply"

# [mail1] 도착 확인 → Subject: D4 reply
sudo sh -c 'grep -h "^Subject:" /home/user01/Maildir/new/*'
```

> 📷 원본 워크북 캡처: D4-15 반대 방향 도착: Subject D4 reply

```bash
# [호스트 PC] 녹화 파일을 백업 폴더로
scp admin@10.10.56.103:~/pcap/D4-smtp-before.pcap D:\Rocky10.1\backup\
```

세 VM을 끄고 스냅샷을 찍는다. 호스트 PowerShell에서 바로 끄려면 다음처럼 한다.

```bash
ssh -t admin@10.10.56.102 sudo poweroff
```

