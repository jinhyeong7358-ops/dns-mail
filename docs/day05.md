# 5일차 (10/22) — 릴레이 차단, TLS·IMAPS, Rspamd, SPF·DKIM·DMARC

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

두 메일 서버가 서로 검증된 TLS로만 메일을 주고받고, 받은 메일마다 Rspamd가 SPF·DKIM·DMARC를 검사해 양방향 모두 pass가 나오게 한다. 설정은 받는 서버에서, DNS는 ns1에서 serial부터 바꾼다.

## 5-1. [세 대] 시계 맞추기

스냅샷은 꺼진 상태로 찍고 복원한다. 켜진 상태 스냅샷은 복원하면 시계가 그 순간으로 돌아간다. 작업 시작 전 ns1 → mail1·mail2 순서로 시계를 맞춘다.

```bash
# [ns1] 인터넷 시간 서버에 ^*가 있는지 확인 후 즉시 맞춤
chronyc sources
sudo chronyc makestep    # → 200 OK
date

# [mail1·mail2]
sudo chronyc makestep
date                     # 세 서버 시각이 같은지
```

## 5-2. [mail1·mail2] 릴레이 차단과 VRFY 끄기

25번이 강의실에 열려 있으므로, 다른 PC가 우리 서버를 거쳐 외부로 메일을 보낼 수 없어야 한다. 기본값 defer는 454(임시 거부), reject는 554(영구 거부)다.

```bash
sudo postconf -e 'smtpd_relay_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination'
sudo postconf -e 'disable_vrfy_command = yes'
sudo postfix reload
postconf smtpd_relay_restrictions disable_vrfy_command
```

```bash
# [mail1 → mail2] 외부 수신자로 시험 → 554 5.7.1 ... Relay access denied, EHLO 목록에 VRFY 없음
swaks --to test@example.com --from user01@lab.test --server 10.10.0.230 --helo mail1.lab.test --quit-after RCPT

# [mail2 → mail1] 반대 방향
swaks --to test@example.com --from user11@corp.test --server 10.10.0.229 --helo mail2.corp.test --quit-after RCPT
```

> 📷 원본 워크북 캡처: D5-01 554 Relay access denied, VRFY 없음

## 5-3. [mail1·mail2] STARTTLS(25) — 우리 인증서

한 단계씩 올린다. 먼저 may(암호화 제안)로 켜고 확인한 뒤, 보내는 쪽을 verify(인증서·이름 검증)로 올린다. 받는 쪽은 may를 유지한다(7일차 평문 위조 시연용).

```bash
# 루트 CA는 공개 파일 → 644 (600이면 openssl이 읽지 못함)
sudo chmod 644 /etc/pki/ca-trust/source/anchors/lab-root-ca.crt

sudo cp -a /etc/postfix/main.cf /etc/postfix/main.cf.d4
```

```bash
# [mail1]
sudo postconf -e 'smtpd_tls_cert_file = /etc/pki/tls/certs/mail1.crt' 'smtpd_tls_key_file = /etc/pki/tls/private/mail1.key' 'smtpd_tls_security_level = may' 'smtp_tls_security_level = may' 'smtp_tls_CAfile = /etc/pki/tls/certs/ca-bundle.crt' 'smtpd_tls_loglevel = 1' 'smtp_tls_loglevel = 1'
```

```bash
# [mail2]
sudo postconf -e 'smtpd_tls_cert_file = /etc/pki/tls/certs/mail2.crt' 'smtpd_tls_key_file = /etc/pki/tls/private/mail2.key' 'smtpd_tls_security_level = may' 'smtp_tls_security_level = may' 'smtp_tls_CAfile = /etc/pki/tls/certs/ca-bundle.crt' 'smtpd_tls_loglevel = 1' 'smtp_tls_loglevel = 1'
```

```bash
sudo postfix check
sudo postfix reload

# [mail1] 상대(mail2) 25번의 인증서 검증 → subject=CN=mail2.corp.test, Verify return code: 0 (ok)
openssl s_client -connect 10.10.0.230:25 -starttls smtp -servername mail2.corp.test -verify_hostname mail2.corp.test -CAfile /etc/pki/ca-trust/source/anchors/lab-root-ca.crt </dev/null 2>&1 | grep -E "subject=|Verify return code"

# [mail2] 반대로 mail1 검증
openssl s_client -connect 10.10.0.229:25 -starttls smtp -servername mail1.lab.test -verify_hostname mail1.lab.test -CAfile /etc/pki/ca-trust/source/anchors/lab-root-ca.crt </dev/null 2>&1 | grep -E "subject=|Verify return code"
```

> 📷 원본 워크북 캡처: D5-02 25번 STARTTLS 인증서 검증: Verify return code 0

4일차와 같은 방법으로 녹화해 평문이 사라졌는지 비교한다.

```bash
# [mail2] 녹화 시작
sudo tcpdump -i enp0s8 -s 0 -w /tmp/smtp-after.pcap port 25
```

```bash
# [mail1] 발송
swaks --from user01@lab.test --to user11@corp.test --server 127.0.0.1 --helo mail1.lab.test --header "Subject: D5 TLS test" --body "D5 TLS body: secret-1234"

# 전달 로그 → "Trusted TLS connection established to mail2.corp.test..." + status=sent
sleep 3; sudo journalctl -u postfix --since "2 min ago" --no-pager | grep -E "TLS connection established|status=sent"
```

```bash
# [mail2] Ctrl+C로 녹화 멈춘 뒤 → EHLO·STARTTLS만 보이고 MAIL FROM·Subject·secret-1234는 없음
sudo tcpdump -r /tmp/smtp-after.pcap -A 2>/dev/null | grep -E "EHLO|STARTTLS|MAIL FROM|RCPT TO|Subject:|secret-1234"

# 녹화 파일 보관
sudo cp /tmp/smtp-after.pcap ~/pcap/D5-smtp-after.pcap
sudo chown admin:admin ~/pcap/D5-smtp-after.pcap
```

> 📷 원본 워크북 캡처: TLS 적용 전후 비교: 같은 녹화·같은 검색, 적용 후에는 STARTTLS 뒤가 암호화

```bash
# [mail1·mail2] 보내는 쪽을 인증서·호스트 이름까지 검증하도록
sudo postconf -e 'smtp_tls_security_level = verify' 'smtp_tls_verify_cert_match = hostname'
sudo postfix reload

# [mail1] 다시 발송 → 로그 앞 단어가 Trusted → Verified
swaks --from user01@lab.test --to user11@corp.test --server 127.0.0.1 --helo mail1.lab.test --header "Subject: D5 verify test" --body "verify"
sleep 3; sudo journalctl -u postfix --since "2 min ago" --no-pager | grep -E "TLS connection established|status="
```

> 📷 원본 워크북 캡처: D5-05 Verified TLS connection established

## 5-4. [mail1·mail2] IMAPS(993)만 열기

4일차 local.conf 끝에 덧붙인다. mail2는 인증서 경로의 mail1을 mail2로 바꾼다. <<'EOF'의 따옴표까지 그대로 복사한다.

```bash
sudo tee -a /etc/dovecot/local.conf > /dev/null <<'EOF'

# D5: IMAPS(993)만 사용, 우리 인증서
ssl = required
ssl_cert = </etc/pki/tls/certs/mail1.crt
ssl_key = </etc/pki/tls/private/mail1.key
ssl_min_protocol = TLSv1.2
service imap-login {
  inet_listener imap {
    port = 0
  }
}
EOF
```

```bash
sudo doveconf -n > /dev/null && echo CONFIG-OK
sudo systemctl restart dovecot

# 993만 보여야 함 (143 없음)
sudo ss -tlnp | grep dovecot

# [mail1] mail2의 993 인증서 검증 → subject=CN=mail2.corp.test, Verify return code: 0, * OK
openssl s_client -connect 10.10.0.230:993 -servername mail2.corp.test -verify_hostname mail2.corp.test -CAfile /etc/pki/ca-trust/source/anchors/lab-root-ca.crt </dev/null 2>&1 | grep -E "subject=|Verify return code|\* OK"
```

> 📷 원본 워크북 캡처: D5-06 IMAPS 993 인증서 검증

## 5-5. [mail1·mail2] Valkey와 Rspamd 연결

Postfix는 milter로 메일을 Rspamd에 보여 주고, Rspamd는 학습·통계를 Valkey에 저장한다. 둘 다 127.0.0.1에서만 기다린다.

```bash
sudo systemctl enable --now valkey
sudo ss -tlnp | grep 6379      # → 127.0.0.1:6379

# Valkey 연결
sudo tee /etc/rspamd/local.d/redis.conf > /dev/null <<'EOF'
servers = "127.0.0.1:6379";
EOF

# 검사 결과 헤더 붙이기 (실습망은 모두 사설 IP라 skip_local = false)
sudo tee /etc/rspamd/local.d/milter_headers.conf > /dev/null <<'EOF'
use = ["x-spamd-result", "x-spam-status", "authentication-results"];
# 실습망은 모두 사설 IP라 내부 메일에도 헤더를 붙임
skip_local = false;
skip_authenticated = false;
EOF

# 사설 IP도 외부처럼 SPF/DKIM/DMARC 검사 (기본값을 "바꾸는" 것이라 override.d)
sudo tee /etc/rspamd/override.d/options.inc > /dev/null <<'EOF'
# 실습망(10.10.x)도 외부처럼 SPF/DKIM/DMARC를 검사하도록 내부는 자기 자신만
local_addrs = ["127.0.0.0/8", "::1"];
EOF
```

```bash
# 설정 검사 → syntax OK (task_timeout 경고는 8일차에 처리)
sudo rspamadm configtest
sudo systemctl enable --now rspamd
sudo ss -tlnp | grep rspamd    # → 127.0.0.1:11332 등

# 적용된 local_addrs 확인
sudo rspamadm configdump options | grep -A3 local_addrs
```

```bash
# Postfix → Rspamd milter 연결 (Rspamd가 멈춰도 메일은 받도록 accept)
sudo cp -a /etc/postfix/main.cf /etc/postfix/main.cf.d5tls
sudo postconf -e 'smtpd_milters = inet:127.0.0.1:11332' 'non_smtpd_milters = $smtpd_milters' 'milter_default_action = accept' 'milter_protocol = 6'
sudo postfix reload
```

```bash
# [mail1] 시험 발송
swaks --from user01@lab.test --to user11@corp.test --server 127.0.0.1 --helo mail1.lab.test --header "Subject: D5 rspamd test" --body "rspamd test"

# [mail2] 받은 메일에 X-Spamd-Result 헤더가 붙었는지
sudo sh -c 'f=$(ls -t /home/user11/Maildir/new/* | head -1); grep -E "^X-Spamd-Result:|^Authentication-Results:" -A3 "$f"'
```

> 📷 원본 워크북 캡처: D5-07 X-Spamd-Result 헤더

## 5-6. [ns1] SPF 레코드

zone을 고칠 때는 항상 serial을 올리고 → 추가 → 검사 → reload 순서다. mx -all은 “MX 서버 IP만 허용, 나머지는 거부”다.

```bash
sudo sed -i 's/2026101701/2026102201/' /var/named/dynamic/lab.test.zone /var/named/dynamic/corp.test.zone
echo '@       IN TXT "v=spf1 mx -all"' | sudo tee -a /var/named/dynamic/lab.test.zone /var/named/dynamic/corp.test.zone > /dev/null

sudo named-checkzone lab.test /var/named/dynamic/lab.test.zone     # → serial 2026102201, OK
sudo named-checkzone corp.test /var/named/dynamic/corp.test.zone
sudo rndc reload lab.test
sudo rndc reload corp.test

dig @localhost TXT lab.test +short    # → "v=spf1 mx -all"
```

## 5-7. DKIM 키 만들기와 서명

보내는 서버의 Rspamd가 개인키로 서명하고, 받는 서버가 DNS의 공개키로 확인한다.

```bash
# [mail1] mail2는 lab.test → corp.test 로 바꿔 입력
sudo mkdir -p /var/lib/rspamd/dkim
sudo rspamadm dkim_keygen -s s1 -d lab.test -b 2048 -k /var/lib/rspamd/dkim/lab.test.s1.key > ~/lab.test.s1.txt
sudo chown -R _rspamd:_rspamd /var/lib/rspamd/dkim && sudo chmod 600 /var/lib/rspamd/dkim/*.key

# DNS에 넣을 공개키 레코드 → s1._domainkey IN TXT ( "v=DKIM1; k=rsa; " "p=..." ) ;
cat ~/lab.test.s1.txt
```

```bash
# [mail1·mail2 공통] 서명 설정 (도메인·selector로 키 파일을 찾음)
sudo tee /etc/rspamd/local.d/dkim_signing.conf > /dev/null <<'EOF'
path = "/var/lib/rspamd/dkim/$domain.$selector.key";
selector = "s1";
use_domain = "header";
allow_username_mismatch = true;
EOF

sudo rspamadm configtest
sudo systemctl restart rspamd

# 공개키 파일을 ns1로 (mail2는 corp.test.s1.txt)
scp ~/lab.test.s1.txt admin@10.10.56.101:~
```

```bash
# [ns1] serial 올리고 두 공개키 추가
sudo sed -i 's/2026102201/2026102202/' /var/named/dynamic/lab.test.zone /var/named/dynamic/corp.test.zone
cat ~/lab.test.s1.txt | sudo tee -a /var/named/dynamic/lab.test.zone > /dev/null
cat ~/corp.test.s1.txt | sudo tee -a /var/named/dynamic/corp.test.zone > /dev/null

sudo named-checkzone lab.test /var/named/dynamic/lab.test.zone
sudo named-checkzone corp.test /var/named/dynamic/corp.test.zone
sudo rndc reload lab.test
sudo rndc reload corp.test

# 공개키가 보이는지 → "v=DKIM1; k=rsa; " "p=MIIB..."
dig @localhost TXT s1._domainkey.lab.test +short
dig @localhost TXT s1._domainkey.corp.test +short
```

## 5-8. [ns1] DMARC — none으로 확인 후 quarantine

DMARC는 From 도메인과 일치하는 SPF·DKIM 중 하나만 통과해도 pass다. 먼저 p=none(기록만)으로 정상 메일이 모두 pass인지 보고, p=quarantine(실패하면 스팸함)으로 올린다.

```bash
sudo sed -i 's/2026102202/2026102203/' /var/named/dynamic/lab.test.zone /var/named/dynamic/corp.test.zone
echo '_dmarc  IN TXT "v=DMARC1; p=none; adkim=r; aspf=r"' | sudo tee -a /var/named/dynamic/lab.test.zone /var/named/dynamic/corp.test.zone > /dev/null
sudo named-checkzone lab.test /var/named/dynamic/lab.test.zone
sudo named-checkzone corp.test /var/named/dynamic/corp.test.zone
sudo rndc reload lab.test
sudo rndc reload corp.test
dig @localhost TXT _dmarc.lab.test +short   # → "v=DMARC1; p=none; adkim=r; aspf=r"
```

5-9의 확인에서 양방향 pass를 본 뒤 quarantine으로 올린다.

```bash
sudo sed -i 's/2026102203/2026102204/; s/p=none/p=quarantine/' /var/named/dynamic/lab.test.zone /var/named/dynamic/corp.test.zone
sudo named-checkzone lab.test /var/named/dynamic/lab.test.zone
sudo named-checkzone corp.test /var/named/dynamic/corp.test.zone
sudo rndc reload lab.test
sudo rndc reload corp.test
dig @localhost TXT _dmarc.corp.test +short  # → "v=DMARC1; p=quarantine; adkim=r; aspf=r"
```

우리 팀은 중간에 serial을 한 번 더 올려 최종 serial이 2026102205였다. serial은 이전 값보다 크기만 하면 된다.

## 5-9. [mail1·mail2] SPF·DKIM·DMARC 확인

```bash
# [mail1·mail2] ns1에서 바뀜 레코드를 바로 보도록 Unbound 캐시 비우기
sudo unbound-control flush_zone lab.test
sudo unbound-control flush_zone corp.test
dig @127.0.0.1 TXT lab.test +dnssec | grep -E "flags|TXT"   # ad 유지 확인
```

```bash
# [mail1 → mail2]
swaks --from user01@lab.test --to user11@corp.test --server 127.0.0.1 --helo mail1.lab.test --header "Subject: D5 dmarc test" --body "dmarc test"

# [mail2] → dkim=pass header.d=lab.test header.s=s1 / spf=pass / dmarc=pass
sleep 3; sudo sh -c 'f=$(ls -t /home/user11/Maildir/new/* | head -1); grep -E "^Subject:" "$f"; grep -E "^Authentication-Results:" -A4 "$f"'
```

> 📷 원본 워크북 캡처: D5-10 SPF·DKIM·DMARC 모두 pass (p=none 단계)

```bash
# [mail2 → mail1]
swaks --from user11@corp.test --to user01@lab.test --server 127.0.0.1 --helo mail2.corp.test --header "Subject: D5 dmarc reverse" --body "dmarc reverse"

# [mail1] → dkim=pass header.d=corp.test / spf=pass / dmarc=pass (policy=quarantine)
sleep 3; sudo sh -c 'f=$(ls -t /home/user01/Maildir/new/* | head -1); grep -E "^Subject:" "$f"; grep -E "^Authentication-Results:" -A4 "$f"'
```

> 📷 원본 워크북 캡처: D5-11 반대 방향 pass (policy=quarantine)

```bash
# [호스트 PC] TLS 후 녹화 파일 백업
scp admin@10.10.56.103:~/pcap/D5-smtp-after.pcap D:\Rocky10.1\backup\
```

세 VM을 끄고 스냅샷 *-D5완료-꺼짐을 찍는다.

> 📷 원본 워크북 캡처: D5-12 꺼진 상태 스냅샷

