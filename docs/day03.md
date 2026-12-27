# 3일차 (10/20) — DNSSEC 서명, 검증 리졸버, step CLI 인증서

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

ns1이 lab.test·corp.test를 자동 서명하고, mail1·mail2의 Unbound가 그 서명을 검증해 ad 플래그를 붙이게 한다. 끝으로 ns1에서 step CLI로 사설 루트 CA(서명용 인증서·키 파일 한 쌍)를 만들어 메일 서버 인증서 2장을 발급·설치한다.

각 서버에서 기록을 켤 때는 서버 이름이 파일 이름에 자동으로 들어가게 한다.

```bash
script -a ~/logs/D3-$(hostname -s).log
```

## 3-1. [세 대 공통] 방화벽에서 안 쓰는 서비스 제거

```bash
# 어댑터별 MAC이 VM마다 다른지 확인
ip -br link

sudo firewall-cmd --permanent --remove-service=cockpit
sudo firewall-cmd --permanent --remove-service=dhcpv6-client
sudo firewall-cmd --reload

# 기대 결과: ns1 → dns ntp ssh / mail1·mail2 → ssh
sudo firewall-cmd --list-services
```

> 📷 원본 워크북 캡처: 세 VM의 MAC이 서로 다른지 확인 (ip -br link)

## 3-2. [mail1·mail2] 저장소와 메일 패키지 설치

DNS를 Unbound로 잠그기 전에 인터넷이 필요한 설치를 먼저 끝낸다.

```bash
# CRB·EPEL 저장소
sudo dnf config-manager --set-enabled crb
sudo dnf install -y epel-release

# 메일 서버 패키지
sudo dnf install -y unbound postfix dovecot swaks valkey nginx php-fpm

# Rspamd 공식 저장소 (OS 버전에 맞는 주소를 자동으로 만듦)
source /etc/os-release
EL_VERSION=$(echo -n $PLATFORM_ID | sed "s/.*el//")
echo $EL_VERSION    # → 10
sudo curl -o /etc/yum.repos.d/rspamd.repo https://rspamd.com/rpm-stable/centos- HYPERLINK "https://rspamd.com/rpm-stable/centos-$%7BEL_VERSION%7D/rspamd.repo"${EL_VERSION} HYPERLINK "https://rspamd.com/rpm-stable/centos-$%7BEL_VERSION%7D/rspamd.repo"/rspamd.repo
sudo dnf install -y rspamd
```

```bash
# [mail1만] 바이러스 검사기
sudo dnf install -y clamav clamd clamav-update
```

## 3-3. [ns1] DNSSEC 자동 서명 켜기

서명을 켜면 BIND가 zone 파일 옆에 서명본을 쓴다. SELinux는 /var/named/에 쓰기를 막고 /var/named/dynamic/은 허용하므로 두 zone 파일을 옮긴다. 원본은 백업으로 남는다.

```bash
# zone 파일을 dynamic/으로 복사, 소유자 named로
sudo cp /var/named/lab.test.zone /var/named/corp.test.zone /var/named/dynamic/
sudo chown named:named /var/named/dynamic/lab.test.zone /var/named/dynamic/corp.test.zone
sudo restorecon -v /var/named/dynamic/lab.test.zone /var/named/dynamic/corp.test.zone

# named.conf 백업 후, 두 zone의 file 줄을 바꾸고 서명 설정 3줄 추가
sudo cp /etc/named.conf /etc/named.conf.d2
sudo sed -i 's#file "lab.test.zone";#file "dynamic/lab.test.zone";\n    dnssec-policy default;\n    inline-signing yes;\n    key-directory "/var/named/dynamic";#' /etc/named.conf
sudo sed -i 's#file "corp.test.zone";#file "dynamic/corp.test.zone";\n    dnssec-policy default;\n    inline-signing yes;\n    key-directory "/var/named/dynamic";#' /etc/named.conf

# ns1은 답만 하고 검증은 메일 서버 Unbound가 맡음 → 루트 키 조회 경고 끄기
sudo sed -i 's/dnssec-validation yes;/dnssec-validation no;/' /etc/named.conf
```

```bash
# 바뀜 zone 블록 확인 (dnssec-policy, inline-signing, key-directory 포함)
sudo grep -A7 'zone "lab.test"' /etc/named.conf
sudo grep -A7 'zone "corp.test"' /etc/named.conf

sudo named-checkconf
sudo systemctl restart named

# 서명 시작 로그 → "(signed): loaded serial", "(CSK) is now active"
sudo journalctl -u named --since "3 min ago" --no-pager | grep -E "zone (lab|corp)\.test|DNSKEY"

# 키 파일(K*.key/.private/.state)과 서명본(*.signed) 생성 확인
sudo ls -l /var/named/dynamic/
```

> 📷 원본 워크북 캡처: 서명 설정이 들어간 zone 블록

```bash
# 답에 서명(RRSIG)이 붙는지 확인 → flags에 aa, ANSWER: 2 (A + RRSIG)
dig @localhost mail1.lab.test A +dnssec +multi

# Unbound가 믿을 출발점(DS) 값 뽑아 파일로 저장
dig @localhost lab.test DNSKEY | dnssec-dsfromkey -2 -f - lab.test | tee ~/ds-lab.txt
dig @localhost corp.test DNSKEY | dnssec-dsfromkey -2 -f - corp.test | tee ~/ds-corp.txt
# 기대 결과: lab.test. IN DS <키번호> 13 2 <해시>  ← 3-4에서 이 값을 씁니다
```

> 📷 원본 워크북 캡처: RRSIG가 붙은 답과 DS 값 2줄

## 3-4. [mail1·mail2] Unbound 검증 리졸버

우리 도메인은 ns1에게 묻고(stub-zone), 받은 서명을 DS와 대조한다. 인터넷 이름은 루트부터 직접 찾는다. trust-anchor 두 줄은 3-3에서 나온 자기 DS 값으로 바꿔 넣는다. 아래는 우리 팀 값이다.

```bash
sudo tee /etc/unbound/conf.d/lab.conf > /dev/null <<'EOF'
server:
    local-zone: "test." nodefault
    local-zone: "168.192.in-addr.arpa." nodefault
    domain-insecure: "0.10.10.in-addr.arpa"
    private-domain: "lab.test"
    private-domain: "corp.test"
    trust-anchor: "lab.test. DS 1281 13 2 037DB90CD62656DA4B800594DE6635385AF3EA13845E0BE4A6BDCE0EB15933F9"
    trust-anchor: "corp.test. DS 42469 13 2 12E0765986836DBD3D13F0825B22D89C0EE5D9E4E03DBDACD25088AA41187C70"
    val-log-level: 2
    do-ip6: no
    prefetch: yes
    aggressive-nsec: no
stub-zone:
    name: "lab.test"
    stub-addr: 10.10.56.101
stub-zone:
    name: "corp.test"
    stub-addr: 10.10.56.101
stub-zone:
    name: "0.10.10.in-addr.arpa"
    stub-addr: 10.10.56.101
EOF
```

| 설정 | 하는 일 |
|---|---|
| local-zone … nodefault | Unbound가 기본으로 막는 .test와 사설 역방향을 풀어 줌 |
| domain-insecure | 서명하지 않은 역방향 zone은 검증 생략 |
| private-domain | 사설 IP 응답 허용 |
| trust-anchor | ns1에서 뽑은 DS를 검증 출발점으로 믿음 |
| val-log-level: 2 | 검증 실패 이유를 로그에 남김 |
| do-ip6: no | NAT가 못 내보내는 IPv6 질의를 하지 않음 (5초 지연 제거) |
| prefetch: yes | 자주 쓰는 이름을 만료 전에 미리 갱신 |
| aggressive-nsec: no | 루트의 “.test 없음” 증명이 stub-zone을 덮어쓰지 않게 함 |
| stub-zone | 우리 도메인은 인터넷 대신 ns1(10.10.56.101)에게 질의 |

```bash
# unbound.conf가 conf.d/*.conf를 읽는지 확인 (include 줄)
grep -n "include" /etc/unbound/unbound.conf

sudo unbound-checkconf
sudo systemctl enable --now unbound
systemctl is-active unbound
```

```bash
# 검증 성공 → flags: qr rd ra ad (ad = 서명 확인됨)
dig @127.0.0.1 mail2.corp.test +dnssec | grep flags
dig @127.0.0.1 MX lab.test +dnssec

# 역방향은 서명 안 했으므로 ad 없이 답만 → ns1.lab.test.
dig @127.0.0.1 -x 10.10.0.228 +short

# zone 통째 복사 거부 확인 → ; Transfer failed.
dig @10.10.56.101 lab.test AXFR

# 인터넷 이름과 루트 키 검증 → NOERROR, ad
dig @127.0.0.1 download.rockylinux.org | grep -E "status|Query time"
dig @127.0.0.1 . DNSKEY +dnssec | grep flags

# 검증 실패 로그 (없으면 정상)
sudo journalctl -u unbound --since "10 min ago" --no-pager | grep -iE "validation|fail" | tail -5
```

> 📷 원본 워크북 캡처: mail1 lab.conf 최종본, checkconf, flags: qr rd ra ad

## 3-5. [mail1·mail2] 시스템 DNS를 Unbound 하나로

NAT DNS를 보조로 남기면 Unbound가 거절한 위조 응답을 검증 없는 NAT DNS가 다시 답해 DNSSEC이 무력해지므로 뺀다.

```bash
# NAT가 주는 DNS 무시, 관리망 DNS를 127.0.0.1(Unbound)로
sudo nmcli con mod enp0s3 ipv4.ignore-auto-dns yes ipv6.ignore-auto-dns yes
sudo nmcli con mod mgmt ipv4.dns 127.0.0.1
sudo nmcli device reapply enp0s3
sudo nmcli device reapply enp0s9

# 기대 결과: nameserver 127.0.0.1 한 줄만
cat /etc/resolv.conf
```

메일 서버는 자기 이름이 IPv4로 풀려야 하므로 /etc/hosts에 자기 이름만 등록한다. 상대 서버 이름은 DNSSEC을 거치도록 적지 않는다.

```bash
# [mail1]
grep -q "mail1.lab.test" /etc/hosts || echo "10.10.0.229  mail1.lab.test  mail1" | sudo tee -a /etc/hosts

# [mail2]
grep -q "mail2.corp.test" /etc/hosts || echo "10.10.0.230  mail2.corp.test  mail2" | sudo tee -a /etc/hosts
```

```bash
# 프로그램이 실제로 쓰는 경로로 확인
getent ahosts $(hostname)          # 첫 줄이 자기 IPv4인지
getent ahostsv4 mail2.corp.test    # [mail1] → 10.10.0.230
getent hosts download.rockylinux.org

# 저장소 접근도 정상인지 → Metadata cache created.
sudo dnf makecache
```

## 3-6. [ns1] step CLI로 루트 CA·서버 인증서 발급

.test는 공인 CA가 발급하지 않으므로 step CLI로 사설 루트 CA를 만든다. 여기서 CA는 따로 띄우는 서버(step-ca)가 아니라 root_ca.crt·root_ca.key 파일 한 쌍이고, step CLI가 이 키로 서버 인증서에 서명한다. 인증서에는 이름과 IP 2개를 담는다.

```bash
# step CLI 설치
sudo dnf install -y https://dl.smallstep.com/cli/docs-cli-install/latest/step-cli_amd64.rpm

# 루트 CA 파일(키 포함)을 둘 작업 폴더 (나만 읽기)
mkdir -p ~/ca && chmod 700 ~/ca && cd ~/ca

# 루트 CA = 서명용 인증서·키 파일 한 쌍 (CA 서버를 띄우는 것이 아님)
step certificate create "Lab Root CA" root_ca.crt root_ca.key --profile root-ca --no-password --insecure

# 서버 인증서 2장 (--not-after 2160h = 90일. 빼면 24시간짜리)
step certificate create mail1.lab.test mail1.crt mail1.key --profile leaf --ca root_ca.crt --ca-key root_ca.key --no-password --insecure --not-after 2160h --san mail1.lab.test --san 10.10.0.229 --san 10.10.56.102
step certificate create mail2.corp.test mail2.crt mail2.key --profile leaf --ca root_ca.crt --ca-key root_ca.key --no-password --insecure --not-after 2160h --san mail2.corp.test --san 10.10.0.230 --san 10.10.56.103
```

```bash
# 내용 확인 → Subject에 이름·IP 2개, Issuer: Lab Root CA, 유효기간 90일 (시각 끝 Z = UTC)
step certificate inspect mail1.crt --short
step certificate inspect mail2.crt --short

# 루트 CA로 서명됐는지 검증 → OK
step certificate verify mail1.crt --roots root_ca.crt && echo OK
step certificate verify mail2.crt --roots root_ca.crt && echo OK

# 관리망으로 각 서버에 전송 (root_ca.key는 보내지 않음)
scp ~/ca/mail1.crt ~/ca/mail1.key ~/ca/root_ca.crt admin@10.10.56.102:~
scp ~/ca/mail2.crt ~/ca/mail2.key ~/ca/root_ca.crt admin@10.10.56.103:~
```

> 📷 원본 워크북 캡처: 루트 CA·인증서 2장 발급, inspect, verify OK

## 3-7. [mail1·mail2] 인증서 설치

```bash
# [mail1] mail2는 mail1 → mail2로 바꿔 입력
sudo install -m 644 ~/mail1.crt /etc/pki/tls/certs/mail1.crt
sudo install -m 600 ~/mail1.key /etc/pki/tls/private/mail1.key

# 우리 루트 CA 인증서를 서버가 믿게 등록 (5일차 서버 간 TLS에 필요)
sudo cp ~/root_ca.crt /etc/pki/ca-trust/source/anchors/lab-root-ca.crt && sudo update-ca-trust

# 기대 결과: /etc/pki/tls/certs/mail1.crt: OK
openssl verify /etc/pki/tls/certs/mail1.crt

# 홈 폴더 복사본 삭제
rm ~/mail1.crt ~/mail1.key ~/root_ca.crt
```

마지막으로 세 VM을 끄고 스냅샷 ns1-D3완료, mail1-D3완료, mail2-D3완료를 찍는다.

