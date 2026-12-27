# 9일차 (10/24) — Grafana 대시보드, NAT 끄기 점검, 설정 백업

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

mon1에 Grafana를 올려 1초 점검 결과를 한 화면에 보여 주고, 인터넷(NAT)을 끈 상태에서도 메일·DNS·자동 복구가 동작하는지 확인한다. 끝으로 서버별 설정을 호스트 PC로 백업한다.

## 9-1. [네 대] 시작 점검

```bash
# [mail1·mail2]
sudo -v
systemctl is-active postfix dovecot rspamd valkey unbound nginx php-fpm clamd@scan svc-watch
postconf milter_default_action        # → tempfail

# [mon1]
systemctl is-active prometheus blackbox_exporter
chronyc sources | tail -1             # → ^* 10.10.56.101
```

## 9-2. [mon1] Grafana 설치

관리망(10.10.56.104:3000)에서만 열고, 가입·사용 통계·업데이트 확인을 끈다.

```bash
sudo dnf install -y grafana grafana-selinux

sudo cp -a /etc/sysconfig/grafana-server /etc/sysconfig/grafana-server.orig
sudo tee -a /etc/sysconfig/grafana-server > /dev/null <<'EOF'

# ===== D9 프로젝트 설정 =====
GF_SERVER_HTTP_ADDR=10.10.56.104
GF_USERS_ALLOW_SIGN_UP=false
GF_ANALYTICS_REPORTING_ENABLED=false
GF_ANALYTICS_CHECK_FOR_UPDATES=false
GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES=false
EOF
```

```bash
# 자동 재시작 + 시작 + 관리망에만 열기
sudo mkdir -p /etc/systemd/system/grafana-server.service.d
printf '[Unit]\nStartLimitIntervalSec=0\n\n[Service]\nRestart=always\nRestartSec=2\n' | sudo tee /etc/systemd/system/grafana-server.service.d/10-restart.conf > /dev/null
sudo systemctl daemon-reload
sudo systemctl enable --now grafana-server
sudo firewall-cmd --permanent --zone=internal --add-port=3000/tcp
sudo firewall-cmd --reload

systemctl is-active grafana-server
sudo ss -ltnp | grep 3000          # → 10.10.56.104:3000

# SELinux: Grafana가 Prometheus(9090)에 접속하는 권한만 켜기 (기본 off)
sudo setsebool -P grafana_can_tcp_connect_prometheus_port on
getsebool grafana_can_tcp_connect_prometheus_port   # → on
```

> 📷 원본 워크북 캡처: D9-01 grafana-server active, 10.10.56.104:3000에서만 대기

호스트 PC 브라우저에서 설정한다.

http://10.10.56.104:3000 에 admin/admin으로 로그인하고 비밀번호를 바로 바꾼다(사용자 공용 비밀번호와 다르게).

Connections → Data sources → Prometheus(기본 항목) → URL http://127.0.0.1:9090, Scrape interval 1s → Save & test. localhost로 적으면 IPv6(::1)로 해석돼 연결되지 않는다.

Dashboards → New → Import → 맨 끝 부록의 JSON 파일을 올리거나 내용을 붙여넣고 Load → prometheus 항목에서 2번의 데이터 소스를 고르고 Import. 5초마다 새로고침한다.

> 📷 원본 워크북 캡처: D9-02 Prometheus 데이터 소스: URL 127.0.0.1:9090, Scrape interval 1s

| 패널 | 수식 | 보여 주는 것 |
|---|---|---|
| 현재 상태 | probe_success | UP(초록) / DOWN(빨강) |
| 타임라인 | min_over_time(probe_success[5s]) | 끊긴 구간을 빨간 칸으로 |
| 최근 1시간 끊김 횟수 | ceil(changes(probe_success[1h]) / 2) | 서비스별 끊긴 횟수 |
| 점검 응답 시간 | probe_duration_seconds * 1000 | 응답 시간(ms) |

```bash
# [mail1] 장애 표시 확인: 강제 종료 → 대시보드 빨간 칸 1개, Slack 중단·복구
sudo -v              # 먼저 해 두어야 비밀번호 입력 시간이 측정에 섞이지 않음
source ~/recover.sh
recover dovecot 993
```

## 9-3. [네 대] NAT 끄기 점검

발표장처럼 외부망이 없는 환경을 대비한다. 네 대 모두 NAT를 끈다.

```bash
sudo nmcli con down enp0s3
ip route | grep default || echo "기본 경로 없음 (NAT 꺼짐)"
```

```bash
# [mail1] 끊긴 상태에서 메일·DNS·자동 복구
sudo -v
ping -c1 -W2 8.8.8.8 > /dev/null 2>&1 && echo "인터넷 됨(이상)" || echo "인터넷 안 됨(정상)"
dig @127.0.0.1 lab.test TXT +short
swaks --server 10.10.0.230 --helo mail1.lab.test --from user01@lab.test --to user11@corp.test --header "Subject: D9 NAT off test" --body "offline" | grep -E "^<-  250 2.0.0|^<\*\*"
source ~/recover.sh
recover nginx 443
sleep 3; journalctl -t svc-watch --since "-30s" --no-pager | tail -3
```

> 📷 원본 워크북 캡처: D9-06 NAT 끈 상태 점검

기대 결과: 인터넷 안 됨(정상) / "v=spf1 mx -all" / 250 2.0.0 Ok: queued / nginx 약 2.4초 복구 / svc-watch는 Slack 전송 실패 (NAT 꺼짐?)와 함께 복구 기록을 journal에 남김.

```bash
# [네 대] NAT 다시 켜기 → default via 10.0.2.2 dev enp0s3
sudo nmcli con up enp0s3
ip route | grep default
```

## 9-4. [네 대] 설정 백업

Slack 웹훅 파일은 빼고 묶는다. Roundcube des_key 같은 비밀 값이 들어 있으므로 backup 폴더는 Git이나 공유 드라이브에 올리지 않는다.

```bash
# [mail1·mail2]
H=$(hostname -s)
sudo tar czf /tmp/$H-config-D9.tgz --ignore-failed-read $(ls -d /etc/postfix/main.cf /etc/postfix/master.cf /etc/postfix/sender_login /etc/dovecot/local.conf /etc/dovecot/sieve /etc/rspamd/local.d /etc/rspamd/override.d /etc/unbound/conf.d /etc/clamd.d/scan.conf /etc/nginx/conf.d/roundcube.conf /etc/roundcubemail/config.inc.php /etc/rsyslog.d/00-drop-mon1-probe.conf /etc/hosts /etc/chrony.conf /etc/systemd/system/*.service.d /etc/systemd/system/svc-watch.service /usr/local/bin/svc-watch.sh /etc/systemd/journald.conf.d 2>/dev/null)
sudo chown admin: /tmp/$H-config-D9.tgz; ls -lh /tmp/$H-config-D9.tgz
```

```bash
# [ns1]
H=$(hostname -s)
sudo tar czf /tmp/$H-config-D9.tgz --ignore-failed-read $(ls -d /etc/named.conf /var/named/dynamic/*.zone /var/named/10.10.0.rev /etc/chrony.conf /etc/systemd/system/*.service.d /etc/systemd/system/svc-watch.service /usr/local/bin/svc-watch.sh /etc/systemd/journald.conf.d 2>/dev/null)
sudo chown admin: /tmp/$H-config-D9.tgz; ls -lh /tmp/$H-config-D9.tgz

# [mon1]
H=$(hostname -s)
sudo tar czf /tmp/$H-config-D9.tgz --ignore-failed-read $(ls -d /etc/prometheus/prometheus.yml /etc/blackbox /etc/systemd/system/blackbox_exporter.service /etc/sysconfig/grafana-server /etc/systemd/system/*.service.d /etc/hosts /etc/chrony.conf 2>/dev/null)
sudo chown admin: /tmp/$H-config-D9.tgz; ls -lh /tmp/$H-config-D9.tgz
```

```bash
# [호스트 PC] 처음 접속하는 서버도 호스트 키 질문 없이 받기
scp -o StrictHostKeyChecking=accept-new admin@10.10.56.101:/tmp/ns1-config-D9.tgz D:\Rocky10.1\backup\
scp -o StrictHostKeyChecking=accept-new admin@10.10.56.102:/tmp/mail1-config-D9.tgz D:\Rocky10.1\backup\
scp -o StrictHostKeyChecking=accept-new admin@10.10.56.103:/tmp/mail2-config-D9.tgz D:\Rocky10.1\backup\
scp -o StrictHostKeyChecking=accept-new admin@10.10.56.104:/tmp/mon1-config-D9.tgz D:\Rocky10.1\backup\
```

> 📷 원본 워크북 캡처: D9-07 호스트 backup 폴더

```bash
# [네 대] 받은 뒤 삭제
rm -f /tmp/*-config-D9.tgz
```

종료 순서는 mon1 → mail2 → mail1 → ns1이고, 스냅샷은 *-D9완료-꺼짐이다.

> 📷 원본 워크북 캡처: D9-08 네 대 꺼진 상태 스냅샷

