# 6일차 (10/22) — 사용자 계정, 587 인증 발송, 웹메일(Roundcube), 스팸함 분류

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

다른 PC 브라우저에서 웹메일로 로그인해 메일을 주고받고, 위조 메일은 양쪽 서버 모두 스팸 편지함으로 자동 분류되게 한다. mail1에 user01~10(@lab.test), mail2에 user11~20(@corp.test)을 둔다.

## 6-1. [mail1·mail2] Rspamd가 로그인 사용자를 알게 하기

```bash
# 587로 로그인해 보낸 메일에 DKIM 서명을 하려면 {auth_authen} 매크로가 필요
sudo postconf -e 'milter_mail_macros = i {mail_addr} {client_addr} {client_name} {auth_authen}'
sudo postfix reload
postconf milter_mail_macros
```

## 6-2. 키 백업 (호스트 PC로)

DNS의 공개키와 서버의 개인키는 한 세트다. 잃으면 키도 DNS도 새로 만들어야 하므로 밖에 한 벌 둔다.

```bash
# [mail1] mail2는 파일 이름만 mail2-dkim.tgz
which tar || sudo dnf install -y tar
sudo tar czf /tmp/mail1-dkim.tgz -C /var/lib/rspamd/dkim .
sudo chown admin:admin /tmp/mail1-dkim.tgz && tar tzf /tmp/mail1-dkim.tgz

# [ns1] zone 파일 + DNSSEC 키
sudo tar czf /tmp/ns1-dynamic-D5.tgz -C /var/named dynamic
sudo chown admin:admin /tmp/ns1-dynamic-D5.tgz && tar tzf /tmp/ns1-dynamic-D5.tgz | head
```

```bash
# [호스트 PC]
scp admin@10.10.56.101:/tmp/ns1-dynamic-D5.tgz D:\Rocky10.1\backup\
scp admin@10.10.56.102:/tmp/mail1-dkim.tgz D:\Rocky10.1\backup\
scp admin@10.10.56.103:/tmp/mail2-dkim.tgz D:\Rocky10.1\backup\
```

```bash
# [세 대] 받은 뒤 서버 사본 삭제
rm /tmp/*.tgz
```

## 6-3. [mail1·mail2] Unbound가 test. 아래를 루트에 묻지 않게

위조 메일의 HELO(evil.test)를 조회할 때 루트가 주는 “test. 없음”을 Unbound가 캐시하면, 그 뒤 lab.test 조회까지 실패해 SPF·DMARC가 none이 된다. test.는 직접 답하고(static), 우리 도메인만 통과(transparent)시킨다. 두 서버 모두 적용한다.

```bash
sudo cp -a /etc/unbound/conf.d/lab.conf /etc/unbound/conf.d/lab.conf.d6
sudo sed -i 's/^    local-zone: "test." nodefault$/    local-zone: "test." static\n    local-zone: "lab.test." transparent\n    local-zone: "corp.test." transparent/' /etc/unbound/conf.d/lab.conf

# 기대 결과: test. static / lab.test. transparent / corp.test. transparent / 168.192... nodefault
grep -n 'local-zone' /etc/unbound/conf.d/lab.conf

sudo unbound-checkconf && sudo systemctl restart unbound
dig @127.0.0.1 lab.test TXT +short           # → "v=spf1 mx -all"
dig @127.0.0.1 _dmarc.lab.test TXT +short    # → "v=DMARC1; p=quarantine; ..."
```

## 6-4. [mail1·mail2] 사용자 계정 만들기

비밀번호는 read -s로 입력해 화면·기록에 남기지 않는다. 영문 입력 상태인지 확인하고 친다.

```bash
# [mail1] user01~10 (있는 계정은 비밀번호만 설정)
read -s -p "공통 비밀번호: " PW; echo
for i in $(seq -w 1 10); do u=user$i; id $u >/dev/null 2>&1 || sudo useradd -m -s /sbin/nologin $u; echo "$u:$PW" | sudo chpasswd; echo "$u OK"; done; unset PW
```

```bash
# [mail2] user11~20
read -s -p "공통 비밀번호: " PW; echo
for i in $(seq 11 20); do u=user$i; id $u >/dev/null 2>&1 || sudo useradd -m -s /sbin/nologin $u; echo "$u:$PW" | sudo chpasswd; echo "$u OK"; done; unset PW
```

```bash
# Dovecot이 계정을 찾고 비밀번호를 확인하는지 (mail2는 user15 등)
sudo doveadm user user05
read -s -p "비밀번호: " PW; echo; sudo doveadm auth test user05 "$PW"; unset PW
# 기대 결과: passdb: user05 auth succeeded

# ssh는 admin만 허용
echo "AllowUsers admin" | sudo tee /etc/ssh/sshd_config.d/10-allowusers.conf
sudo sshd -t && echo SSHD-OK
sudo systemctl reload sshd
```

> 📷 원본 워크북 캡처: doveadm user / auth test → auth succeeded

## 6-5. [mail1·mail2] 587 인증 발송 (submission)

25번은 서버 간 전달용, 587번은 사용자가 로그인해 보내는 포트다. 암호화 전에는 로그인을 받지 않고, 로그인한 계정과 보내는 주소가 다르면 거부한다.

```bash
# Postfix가 로그인 확인을 Dovecot에 맡길 소켓
sudo tee -a /etc/dovecot/local.conf > /dev/null <<'EOF'

# D6: Postfix 587 로그인(SASL) 확인용 소켓
auth_mechanisms = plain login
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
}
EOF
sudo doveconf -n > /dev/null && echo CONFIG-OK
sudo systemctl restart dovecot
sudo ls -l /var/spool/postfix/private/auth
```

```bash
# 로그인 계정 = 보내는 주소의 @ 앞부분
# [mail1]
echo '/^(user[0-9]+)@lab\.test$/ ${1}' | sudo tee /etc/postfix/sender_login
# [mail2]
echo '/^(user[0-9]+)@corp\.test$/ ${1}' | sudo tee /etc/postfix/sender_login
```

```bash
# [mail1·mail2 공통]
sudo cp -a /etc/postfix/main.cf /etc/postfix/main.cf.d6 && sudo cp -a /etc/postfix/master.cf /etc/postfix/master.cf.d6
sudo postconf -e 'smtpd_sender_login_maps = regexp:/etc/postfix/sender_login'
sudo postconf -M submission/inet="submission inet n - n - - smtpd"
sudo postconf -P "submission/inet/syslog_name=postfix/submission" "submission/inet/smtpd_tls_security_level=encrypt" "submission/inet/smtpd_tls_auth_only=yes" "submission/inet/smtpd_sasl_auth_enable=yes" "submission/inet/smtpd_sasl_type=dovecot" "submission/inet/smtpd_sasl_path=private/auth" "submission/inet/smtpd_client_restrictions=permit_sasl_authenticated,reject" "submission/inet/smtpd_sender_restrictions=reject_sender_login_mismatch" "submission/inet/smtpd_relay_restrictions=permit_sasl_authenticated,reject" "submission/inet/milter_macro_daemon_name=ORIGINATING"
sudo postfix check && sudo systemctl reload postfix
sudo ss -tlnp | grep ':587 '
```

```bash
# [mail1] 세 가지 시험 (mail2는 user15@corp.test 등으로)
# ① 본인 주소로 로그인 발송 → 235 Authentication successful, 250 queued
read -s -p "비밀번호: " PW; echo; swaks --to user15@corp.test --from user05@lab.test --server mail1.lab.test --port 587 --tls --auth LOGIN --auth-user user05 --auth-password "$PW" --helo mail1.lab.test --header "Subject: D6 587 test" --body "587 auth test"; unset PW

# ② user05로 로그인해 user06 주소로 사칭 → 553 5.7.1 Sender address rejected: not owned by user user05
read -s -p "비밀번호: " PW; echo; swaks --to user15@corp.test --from user06@lab.test --server mail1.lab.test --port 587 --tls --auth LOGIN --auth-user user05 --auth-password "$PW" --helo mail1.lab.test --quit-after RCPT; unset PW

# ③ 로그인 없이 → 554 5.7.1 ... Client host rejected: Access denied
swaks --to user15@corp.test --from user05@lab.test --server mail1.lab.test --port 587 --tls --helo mail1.lab.test --quit-after RCPT
```

> 📷 원본 워크북 캡처: 587 인증 발송: 인증서 검증 후 235 Authentication successful

## 6-6. [mail1·mail2] 웹메일 Roundcube (HTTPS)

nginx 443 → PHP-FPM → Roundcube가 다른 PC의 메일 프로그램과 같은 경로(993 읽기, 587 보내기)로 메일 서버에 접속한다.

```bash
sudo dnf install -y roundcubemail php-intl php-mbstring php-xml php-pdo php-gd php-zip php-cli sqlite nginx policycoreutils-python-utils

# 패키지가 넣은 80번 평문 설정은 끄고 HTTPS 전용 사이트를 따로 만듦
sudo mv /etc/nginx/default.d/roundcubemail.conf /etc/nginx/default.d/roundcubemail.conf.off
```

nginx 사이트 설정이다. 아래는 mail2 기준이며, mail1은 mail2.corp.test 10.10.0.230 10.10.56.103을 mail1.lab.test 10.10.0.229 10.10.56.102로, 인증서 파일의 mail2를 mail1로 바꾼다.

```bash
sudo tee /etc/nginx/conf.d/roundcube.conf > /dev/null <<'EOF'
server_tokens off;
server {
    listen 80;
    server_name mail2.corp.test 10.10.0.230 10.10.56.103;
    return 301 https://$host$request_uri;
}
server {
    listen 443 ssl default_server;
    http2 on;
    server_name mail2.corp.test 10.10.0.230 10.10.56.103;
    ssl_certificate     /etc/pki/tls/certs/mail2.crt;
    ssl_certificate_key /etc/pki/tls/private/mail2.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    root /usr/share/roundcubemail;
    index index.php;
    client_max_body_size 25m;
    location ~ ^/(config|temp|logs|bin|SQL|installer|program/include|program/localization)/ { deny all; }
    location ~ /\. { deny all; }
    location ~ ^/(README|INSTALL|LICENSE|CHANGELOG|UPGRADING) { deny all; }
    location / { try_files $uri $uri/ /index.php?$args; }
    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_pass php-fpm;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param HTTPS on;
    }
}
EOF
```

Roundcube 설정은 우리 값만 담은 새 파일로 덮어쓴다(기본값은 defaults.inc.php가 담당). 첫 줄이 반드시 <?php여야 한다.

```bash
# [mail1]
sudo tee /etc/roundcubemail/config.inc.php > /dev/null <<'EOF'
<?php
// ===== D6 프로젝트 설정 (mail1) — 기본값은 defaults.inc.php =====
$config = [];
$config['db_dsnw'] = 'sqlite:////var/lib/roundcubemail/db/roundcube.db?mode=0640';
$config['imap_host'] = 'ssl://mail1.lab.test:993';
$config['smtp_host'] = 'tls://mail1.lab.test:587';
$config['smtp_user'] = '%u';
$config['smtp_pass'] = '%p';
$config['username_domain'] = 'lab.test';
$config['product_name'] = 'LAB 메일 (lab.test)';
$config['support_url'] = '';
$config['language'] = 'ko_KR';
$config['timezone'] = 'Asia/Seoul';
$config['skin'] = 'elastic';
$config['plugins'] = ['archive', 'zipdownload', 'markasjunk'];
$config['create_default_folders'] = true;
$config['junk_mbox'] = 'Junk';
$config['des_key'] = '__DESKEY__';
EOF
```

```bash
# [mail2]
sudo tee /etc/roundcubemail/config.inc.php > /dev/null <<'EOF'
<?php
// ===== D6 프로젝트 설정 (mail2) — 기본값은 defaults.inc.php =====
$config = [];
$config['db_dsnw'] = 'sqlite:////var/lib/roundcubemail/db/roundcube.db?mode=0640';
$config['imap_host'] = 'ssl://mail2.corp.test:993';
$config['smtp_host'] = 'tls://mail2.corp.test:587';
$config['smtp_user'] = '%u';
$config['smtp_pass'] = '%p';
$config['username_domain'] = 'corp.test';
$config['product_name'] = 'CORP 메일 (corp.test)';
$config['support_url'] = '';
$config['language'] = 'ko_KR';
$config['timezone'] = 'Asia/Seoul';
$config['skin'] = 'elastic';
$config['plugins'] = ['archive', 'zipdownload', 'markasjunk'];
$config['create_default_folders'] = true;
$config['junk_mbox'] = 'Junk';
$config['des_key'] = '__DESKEY__';
EOF
```

```bash
# [mail1·mail2 공통] 권한, 서버마다 다른 세션 암호화 키, 문법 검사
sudo chown root:apache /etc/roundcubemail/config.inc.php
sudo chmod 640 /etc/roundcubemail/config.inc.php
sudo restorecon -v /etc/roundcubemail/config.inc.php
sudo sed -i "s|__DESKEY__|$(openssl rand -base64 18)|" /etc/roundcubemail/config.inc.php
sudo php -l /etc/roundcubemail/config.inc.php      # → No syntax errors detected
sudo grep -c "__DESKEY__" /etc/roundcubemail/config.inc.php   # → 0
```

```bash
# SQLite DB 만들기
SQL=$(rpm -ql roundcubemail | grep 'SQL/sqlite.initial.sql$'); echo "$SQL"
sudo install -d -o apache -g apache -m 750 /var/lib/roundcubemail/db
sudo -u apache sqlite3 /var/lib/roundcubemail/db/roundcube.db < "$SQL"
sudo chmod 640 /var/lib/roundcubemail/db/roundcube.db
sudo ls -l /var/lib/roundcubemail/db/

# SELinux: 웹이 993·587로 접속 허용, DB 폴더 쓰기 허용
sudo setsebool -P httpd_can_network_connect on
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/lib/roundcubemail/db(/.*)?"
sudo restorecon -Rv /var/lib/roundcubemail
```

```bash
sudo nginx -t
sudo systemctl enable --now php-fpm nginx

# 80은 443으로 넘기는 용도
sudo firewall-cmd --permanent --zone=public --add-service=https --add-service=http
sudo firewall-cmd --reload

# [mail1] 확인 (mail2는 mail2.corp.test) → 301 / <title>LAB 메일 (lab.test) / Server: nginx (버전 없음)
curl -sI http://mail1.lab.test/ | head -2
curl -s https://mail1.lab.test/ | grep -o '<title>[^<]*'
curl -sI http://mail1.lab.test/ | grep Server
```

> 📷 원본 워크북 캡처: 웹메일 로그인 화면 (https://10.10.0.229)

## 6-7. [mail1·mail2] 스팸 → 스팸 편지함 (Sieve)

Rspamd의 quarantine은 X-Spam: Yes 헤더만 붙이므로, Dovecot이 저장할 때 그 헤더를 보고 Junk 폴더로 옮긴다.

```bash
sudo dnf install -y dovecot-pigeonhole
sudo mkdir -p /etc/dovecot/sieve
sudo tee /etc/dovecot/sieve/spam-to-junk.sieve > /dev/null <<'EOF'
require ["fileinto", "mailbox"];
# Rspamd가 스팸으로 판정한 메일은 Junk 폴더로
if header :is "X-Spam" "Yes" {
    fileinto :create "Junk";
    stop;
}
EOF

# 저장 프로세스(사용자 권한)는 /etc에 못 쓰므로 미리 컴파일 → .svbin 생김
sudo sievec /etc/dovecot/sieve/spam-to-junk.sieve
sudo ls -l /etc/dovecot/sieve/
```

```bash
sudo cp -a /etc/dovecot/local.conf /etc/dovecot/local.conf.d6
sudo tee -a /etc/dovecot/local.conf > /dev/null <<'EOF'

# ===== D6 Sieve: 스팸 → Junk =====
protocol lmtp {
  mail_plugins = $mail_plugins sieve
}
plugin {
  sieve_before = /etc/dovecot/sieve/spam-to-junk.sieve
}
namespace inbox {
  mailbox Junk {
    auto = subscribe
    special_use = \Junk
  }
}
EOF
sudo doveconf -n > /dev/null && echo CONFIG-OK
sudo systemctl restart dovecot
```

## 6-8. 위조 메일 시험

mail1에서 evil.test인 척 corp.test 주소를 사칭해 mail2로 보낸다. 처음 보는 발송지는 그레이리스트가 먼저 451 ... Try again later로 돌려보내므로, 잠시 뒤 한 번 더 보낸다. 제목은 영어로 쓴다.

```bash
# [mail1 → mail2]
swaks --server 10.10.0.230 --helo evil.test --from ceo@corp.test --to user11@corp.test --header "Subject: D6 spoof Junk test mail2"
```

```bash
# [mail2] 점수·판정 → R_SPF_FAIL, DMARC_POLICY_QUARANTINE, [9.90/15.00] 등
sudo grep "evil.test" /var/log/rspamd/rspamd.log | tail -1

# Junk로 저장됐는지 → sieve: fileinto action: stored mail into mailbox 'Junk'
sudo grep -E "sieve|Junk" /var/log/maillog | tail -3
```

> 📷 원본 워크북 캡처: 위조 메일이 스팸 편지함으로

반대 방향(mail2 → mail1, --from ceo@lab.test --to user01@lab.test --server 10.10.0.229)도 같은 방법으로 확인한다.

## 6-9. 브라우저 시험 (6일차 게이트)

호스트 PC: ns1의 root_ca.crt를 받아 더블클릭 → 인증서 설치 → 신뢰할 수 있는 루트 인증 기관에 넣는다. 개인키(root_ca.key)는 가져오지 않는다.

https://10.10.0.229 (LAB 메일) 에 user01로, https://10.10.0.230 (CORP 메일) 에 user11로 로그인해 서로 보내고 받는다. 아이디는 @ 앞부분만 입력한다.

스팸 편지함에서 위조 메일을 열고 헤더를 눌러 spf=fail, dmarc=fail을 확인한다.

다른 강의실 PC(루트 CA 미설치)에서는 인증서 경고가 정상이다. 고급 → 계속으로 들어가 로그인·송수신한다.

> 📷 원본 워크북 캡처: 루트 CA를 신뢰할 수 있는 루트 인증 기관에 설치

> 📷 원본 워크북 캡처: 스팸 편지함 → 헤더: spf=fail, dmarc=fail, 9.90점, X-Spam: Yes

mail1·mail2 메모리를 5 GB로 올리고 꺼진 상태 스냅샷을 찍는다.

