# 8일차 (10/23~24) — mon1 모니터링, 자동 재시작과 복구 시간표, Slack 알림

> 팀 작업 문서 (4조 공동 워크북을 글자만 옮긴 것). 내부 IP는 10.10.x.x로 바꿔 적었고, 캡처 그림은 넣지 않았다.

서비스를 kill -9로 강제 종료해도 2초 뒤 스스로 다시 살아나게 하고, 복구에 걸린 시간을 잰다. mon1이 1초마다 서비스 포트를 점검하고, 장애·복구는 Slack으로 알린다. 원칙은 **검사하지 못한 메일은 받지 않는다(451)**이다.

## 8-1. [mon1] blackbox_exporter 설치

Prometheus는 EPEL 패키지를, blackbox_exporter는 GitHub 공식 릴리스를 체크섬을 확인해 쓴다. NAT가 켜져 있어야 한다.

```bash
sudo dnf install -y prometheus tar

# 최신 버전 번호 (우리는 0.29.1)
VER=$(curl -s https://api.github.com/repos/prometheus/blackbox_exporter/releases/latest | grep -oP '"tag_name": "v\K[^"]+'); echo "버전: $VER"

mkdir -p ~/dl && cd ~/dl
curl -sLO https://github.com/prometheus/blackbox_exporter/releases/download/v${VER}/blackbox_exporter- HYPERLINK "https://github.com/prometheus/blackbox_exporter/releases/download/v$%7BVER%7D/blackbox_exporter-$%7BVER%7D.linux-amd64.tar.gz"${VER} HYPERLINK "https://github.com/prometheus/blackbox_exporter/releases/download/v$%7BVER%7D/blackbox_exporter-$%7BVER%7D.linux-amd64.tar.gz".linux-amd64.tar.gz
curl -sLO https://github.com/prometheus/blackbox_exporter/releases/download/v HYPERLINK "https://github.com/prometheus/blackbox_exporter/releases/download/v$%7BVER%7D/sha256sums.txt"${VER} HYPERLINK "https://github.com/prometheus/blackbox_exporter/releases/download/v$%7BVER%7D/sha256sums.txt"/sha256sums.txt
sha256sum -c --ignore-missing sha256sums.txt      # → ...linux-amd64.tar.gz: OK
tar xzf blackbox_exporter-${VER}.linux-amd64.tar.gz
sudo install -m 755 blackbox_exporter-${VER}.linux-amd64/blackbox_exporter /usr/local/bin/
blackbox_exporter --version 2>&1 | head -1
cd ~
```

```bash
# 점검 방법 3가지: TCP 접속 / SMTP 220 인사말 확인 후 QUIT / DNS SOA 조회
sudo useradd -r -s /sbin/nologin blackbox
sudo mkdir -p /etc/blackbox
sudo tee /etc/blackbox/blackbox.yml > /dev/null <<'EOF'
modules:
  tcp_connect:
    prober: tcp
    timeout: 1s
  smtp_banner:
    prober: tcp
    timeout: 1s
    tcp:
      query_response:
        - expect: "^220"
        - send: "QUIT"
  dns_lab:
    prober: dns
    timeout: 1s
    dns:
      query_name: "lab.test"
      query_type: "SOA"
      transport_protocol: "udp"
      preferred_ip_protocol: "ip4"
EOF
```

```bash
# 서비스로 등록 (127.0.0.1에서만 듣기)
sudo tee /etc/systemd/system/blackbox_exporter.service > /dev/null <<'EOF'
[Unit]
Description=Prometheus Blackbox Exporter
After=network-online.target
[Service]
User=blackbox
ExecStart=/usr/local/bin/blackbox_exporter --config.file=/etc/blackbox/blackbox.yml --web.listen-address=127.0.0.1:9115
Restart=always
RestartSec=2
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now blackbox_exporter
systemctl is-active blackbox_exporter
```

## 8-2. [mail1·mail2] mon1 점검 허용과 로그 제외

mon1은 관리망(10.10.56.104)에서 점검한다. 1초마다 접속하므로 maillog에는 점검 기록을 쓰지 않는다. 위조 시연은 브리지 IP(.231)에서 보내므로 시연 기록은 그대로 남는다.

```bash
# internal에서는 mon1의 25·587·993·443만 허용
sudo firewall-cmd --permanent --zone=internal --add-rich-rule='rule family="ipv4" source address="10.10.56.104" port port="25" protocol="tcp" accept'
sudo firewall-cmd --permanent --zone=internal --add-rich-rule='rule family="ipv4" source address="10.10.56.104" port port="587" protocol="tcp" accept'
sudo firewall-cmd --permanent --zone=internal --add-rich-rule='rule family="ipv4" source address="10.10.56.104" port port="993" protocol="tcp" accept'
sudo firewall-cmd --permanent --zone=internal --add-rich-rule='rule family="ipv4" source address="10.10.56.104" port port="443" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --zone=internal --list-rich-rules

# mon1 점검 기록은 rsyslog(maillog)에 쓰지 않음
echo ':msg, contains, "10.10.56.104" stop' | sudo tee /etc/rsyslog.d/00-drop-mon1-probe.conf
sudo systemctl restart rsyslog
systemctl is-active rsyslog
```

```bash
# [mon1] 점검이 되는지 → 전부 probe_success 1
for t in "smtp_banner 10.10.56.102:25" "tcp_connect 10.10.56.102:993" "smtp_banner 10.10.56.103:25" "tcp_connect 10.10.56.103:443" "dns_lab 10.10.56.101:53"; do
  set -- $t; printf "%-12s %-22s " $1 $2
  curl -s "http://127.0.0.1:9115/probe?module= HYPERLINK "http://127.0.0.1:9115/probe?module=$1&target=$2"$1 HYPERLINK "http://127.0.0.1:9115/probe?module=$1&target=$2"& HYPERLINK "http://127.0.0.1:9115/probe?module=$1&target=$2"target= HYPERLINK "http://127.0.0.1:9115/probe?module=$1&target=$2"$2" | grep "^probe_success"
done
```

> 📷 원본 워크북 캡처: D8-01 blackbox_exporter 점검 5곳 probe_success 1

## 8-3. [mon1] Prometheus (1초 간격 점검)

```bash
sudo cp -a /etc/prometheus/prometheus.yml /etc/prometheus/prometheus.yml.orig
sudo tee /etc/prometheus/prometheus.yml > /dev/null <<'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']

  - job_name: dns
    scrape_interval: 1s
    scrape_timeout: 1s
    metrics_path: /probe
    params:
      module: [dns_lab]
    static_configs:
      - targets: ['10.10.56.101:53']
        labels: {server: ns1, service: named}
    relabel_configs: &bb
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9115

  - job_name: smtp25
    scrape_interval: 1s
    scrape_timeout: 1s
    metrics_path: /probe
    params:
      module: [smtp_banner]
    static_configs:
      - targets: ['10.10.56.102:25']
        labels: {server: mail1, service: postfix}
      - targets: ['10.10.56.103:25']
        labels: {server: mail2, service: postfix}
    relabel_configs: *bb

  - job_name: tcp
    scrape_interval: 1s
    scrape_timeout: 1s
    metrics_path: /probe
    params:
      module: [tcp_connect]
    static_configs:
      - targets: ['10.10.56.102:587']
        labels: {server: mail1, service: submission}
      - targets: ['10.10.56.102:993']
        labels: {server: mail1, service: dovecot}
      - targets: ['10.10.56.102:443']
        labels: {server: mail1, service: nginx}
      - targets: ['10.10.56.103:587']
        labels: {server: mail2, service: submission}
      - targets: ['10.10.56.103:993']
        labels: {server: mail2, service: dovecot}
      - targets: ['10.10.56.103:443']
        labels: {server: mail2, service: nginx}
    relabel_configs: *bb
EOF
```

```bash
promtool check config /etc/prometheus/prometheus.yml   # → SUCCESS
sudo systemctl enable --now prometheus
systemctl is-active prometheus

# 웹 화면(9090)은 관리망에만
sudo firewall-cmd --permanent --zone=internal --add-port=9090/tcp
sudo firewall-cmd --reload
```

```bash
# [mon1] prometheus도 죽으면 2초 뒤 자동 재시작 (기본값은 on-failure)
sudo mkdir -p /etc/systemd/system/prometheus.service.d
printf '[Unit]\nStartLimitIntervalSec=0\n\n[Service]\nRestart=always\nRestartSec=2\n' | sudo tee /etc/systemd/system/prometheus.service.d/10-restart.conf > /dev/null
sudo systemctl daemon-reload
systemctl show -p Restart prometheus blackbox_exporter    # → 둘 다 Restart=always
```

호스트 PC 브라우저에서 http://10.10.56.104:9090 → Status → Targets에서 10개가 모두 UP인지 본다. 끊김이 2~3초로 짧아 그래프는 min_over_time(probe_success[5s])에 해상도 1s로 그린다.

> 📷 원본 워크북 캡처: D8-02 Prometheus 점검 대상 10개 UP

## 8-4. [mail1·mail2] 검사기가 멈추면 451

Rspamd가 멈춘 동안 기본값 accept이면 스팸이 검사 없이 들어온다. tempfail로 바꾸면 451로 돌려보내고, 보낸 서버가 다시 보내므로 정상 메일도 사라지지 않는다.

```bash
# Rspamd 전체가 멈춘 때
sudo postconf -e milter_default_action=tempfail
sudo postfix reload
postconf milter_default_action      # → tempfail
```

> 📷 원본 워크북 캡처: D8-04b Rspamd 정지 + tempfail → 451로 거부

```bash
# 바이러스 검사기(clamd)만 멈춘 때: 검사 실패(CLAM_VIRUS_FAIL)도 451로
sudo tee /etc/rspamd/local.d/force_actions.conf > /dev/null <<'EOF'
rules {
  CLAM_FAIL_TEMPFAIL {
    action = "soft reject";
    expression = "CLAM_VIRUS_FAIL";
    message = "Virus scanner unavailable, try again later";
  }
}
EOF

# configtest의 task_timeout 경고 없애기 (가장 긴 검사 9초보다 길게)
echo 'task_timeout = 10s;' | sudo tee -a /etc/rspamd/override.d/options.inc
cat /etc/rspamd/override.d/options.inc

sudo rspamadm configtest      # → syntax OK (경고 없음)
sudo systemctl restart rspamd
```

시험: clamd를 멈춘 채 7일차 EICAR 메일을 보내면 451 4.7.1 Virus scanner unavailable, try again later, clamd를 다시 켜고 보내면 554 5.7.1 clamav: virus found가 나오면 된다.

```bash
# [mail1 → mail2] (mail2에서 clamd를 멈춘 뒤 / 다시 켠 뒤 각각)
swaks --server 10.10.0.230 --helo mail1.lab.test \
      --from user01@lab.test --to user11@corp.test \
      --header "Subject: D8 clamd down tempfail" \
      --attach @/home/admin/eicar.com
```

> 📷 원본 워크북 캡처: clamd 정지 중 EICAR → 451 Virus scanner unavailable

## 8-5. [세 대] 자동 재시작 (Restart=always)

원래 서비스 파일은 그대로 두고 덮어쓰기 파일(drop-in)만 더한다. 여러 번 죽어도 재시작을 포기하지 않고 2초 뒤 다시 켠다.

```bash
# [mail1·mail2] (ns1은 아래 두 곳의 목록을 "named chronyd"로)
for s in postfix dovecot rspamd clamd@scan unbound nginx php-fpm valkey; do
  sudo mkdir -p /etc/systemd/system/$s.service.d
  printf '[Unit]\nStartLimitIntervalSec=0\n\n[Service]\nRestart=always\nRestartSec=2\n' | sudo tee /etc/systemd/system/$s.service.d/10-restart.conf > /dev/null
done
sudo systemctl daemon-reload
for s in postfix dovecot rspamd clamd@scan unbound nginx php-fpm valkey; do
  printf "%-12s " $s; systemctl show -p Restart -p RestartUSec $s | tr '\n' ' '; echo
done
# 기대 결과: 서비스마다 Restart=always RestartUSec=2s
```

> 📷 원본 워크북 캡처: D8-03 Restart=always 일괄 적용

```bash
# [mail1·mail2] unbound 재시작마다 루트 앵커를 인터넷에서 받으려 14초를 기다리는 단계 끄기
# (lab.test·corp.test 앵커는 설정에 있고, 루트 앵커는 unbound가 스스로 갱신)
ls -l /var/lib/unbound/root.key
sudo systemctl mask unbound-anchor.service unbound-anchor.timer
sudo systemctl daemon-reload
```

> 📷 원본 워크북 캡처: unbound-anchor mask 후 unbound 복구 2.3초

## 8-6. [세 대] 복구 시간 재기

주 프로세스를 kill -9로 죽이고, 새 PID가 active가 되고 포트가 다시 응답할 때까지를 0.2초 단위로 잰다. systemctl stop은 일부러 끄는 것이라 다시 켜지지 않으므로 시험에 쓰지 않는다.

```bash
tee ~/recover.sh > /dev/null <<'EOF'
# 사용법: recover <서비스> [확인할 포트]
recover() {
  local s=$1 port=$2 pid t0 t1
  pid=$(systemctl show -p MainPID --value "$s")
  t0=$(date +%s.%N)
  sudo kill -9 "$pid"
  sleep 0.3
  until systemctl is-active -q "$s" && [ "$(systemctl show -p MainPID --value "$s")" != "$pid" ]; do sleep 0.2; done
  if [ -n "$port" ]; then
    until (exec 3<>/dev/tcp/127.0.0.1/$port) 2>/dev/null; do sleep 0.2; done
  fi
  t1=$(date +%s.%N)
  awk -v s="$s" -v p="$pid" -v a="$t0" -v b="$t1" -v port="${port:--}" \
    'BEGIN{printf "%-11s 포트 %-6s 종료 %s → 복구 %s  %.1f초\n", s, port, strftime("%T",a), strftime("%T",b), b-a}'
}
EOF
source ~/recover.sh
type recover | head -1     # → recover is a function
```

```bash
# [mail1·mail2] 서비스마다 10초 간격으로
sudo -v
recover postfix 25;     sleep 10
recover dovecot 993;    sleep 10
recover rspamd 11332;   sleep 10
recover clamd@scan 3310; sleep 10
recover unbound 53;     sleep 10
recover nginx 443;      sleep 10
recover php-fpm;        sleep 10
recover valkey 6379
```

```bash
# [ns1]
sudo -v
recover named 53; sleep 10
recover chronyd
```

| 서비스 (확인 포트) | mail1 | mail2 | ns1 |
|---|---|---|---|
| postfix (25) | 2.5초 | 2.6초 |  |
| dovecot (993) | 2.3초 | 2.2초 |  |
| rspamd (11332) | 2.8초 | 2.5초 |  |
| clamd@scan (3310) | 9.2초 | 9.1초 |  |
| unbound (53) | 2.3초 | 2.3초 |  |
| nginx (443) | 2.4초 | 2.6초 |  |
| php-fpm | 2.3초 | 2.4초 |  |
| valkey (6379) | 2.4초 | 2.6초 |  |
| named (53) |  |  | 2.3초 |
| chronyd |  |  | 2.4초 |

우리 팀 측정값이다. clamd는 서명 약 360만 개를 다시 읽어 9초가 걸린다. 재는 동안 mon1 Prometheus 그래프에서도 같은 시각에 1 → 0 → 1이 보여야 한다.

> 📷 원본 워크북 캡처: D8-05 서비스별 복구 시간 측정 화면 (unbound는 개선 전 15~16초)

> 📷 원본 워크북 캡처: D8-08 mon1이 밖에서 본 끊김과 복구

## 8-7. [ns1·mail1·mail2] journal을 디스크에 저장

기본 journal은 메모리에만 있어 VM을 끄면 사라진다. 폴더만 만들어서는 바뀌지 않으므로 설정 파일까지 넣는다.

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\n' | sudo tee /etc/systemd/journald.conf.d/10-persistent.conf
sudo systemctl restart systemd-journald
sudo journalctl --flush

# 기대 결과: /var/log/journal/<machine-id> 폴더가 생김 (서버마다 id가 다름)
ls /var/log/journal/
journalctl --disk-usage
```

## 8-8. [ns1·mail1·mail2] Slack 알림 (svc-watch)

각 서버의 svc-watch가 1초마다 서비스 상태를 보고, 멈추면 빨간 동그라미, 다시 살아나면 초록 동그라미와 걸린 시간을 Slack 채널로 보낸다. 먼저 Slack에서 Incoming Webhook 앱을 만들어 웹훅 주소를 받아 둔다.

```bash
# 웹훅 주소 저장 (read -s로 입력 → 화면·기록에 안 남음, root만 읽기)
sudo mkdir -p /etc/svc-watch && sudo chmod 700 /etc/svc-watch
read -s -p "URL: " U; echo
echo ${#U}        # 길이 확인 (우리 팀은 81)
echo "$U" | sudo tee /etc/svc-watch/webhook > /dev/null; unset U
sudo chmod 600 /etc/svc-watch/webhook

# 연결 시험 → ok 가 나오고 Slack 채널에 메시지가 올라옴
sudo sh -c 'curl -s -X POST -H "Content-type: application/json" --data "{\"text\":\"[$(hostname -s)] 새 웹훅 시험\"}" "$(cat /etc/svc-watch/webhook)"'; echo
```

```bash
# 감시 스크립트 (세 대 동일)
sudo tee /usr/local/bin/svc-watch.sh > /dev/null <<'EOF'
#!/bin/bash
# 사용법: svc-watch.sh 서비스1 서비스2 ...
HOOK_FILE=/etc/svc-watch/webhook
HOST=$(hostname -s)
declare -A state since
send() {
  local msg="$1"
  logger -t svc-watch "$msg"
  [ -r "$HOOK_FILE" ] || return
  curl -s -m 5 -X POST -H 'Content-type: application/json' \
       --data "{\"text\":\"$msg\"}" "$(cat "$HOOK_FILE")" > /dev/null \
    || logger -t svc-watch "Slack 전송 실패 (NAT 꺼짐?)"
}
for s in "$@"; do state[$s]=$(systemctl is-active "$s"); done
send "[$HOST] svc-watch 시작: $*"
while sleep 1; do
  for s in "$@"; do
    cur=$(systemctl is-active "$s")
    prev=${state[$s]}
    if [ "$prev" = active ] && [ "$cur" != active ]; then
      since[$s]=$(date +%s)
      send ":red_circle: [$HOST] $s 중단 $(date +%T)"
    elif [ "$prev" != active ] && [ "$cur" = active ]; then
      d=$(( $(date +%s) - ${since[$s]:-$(date +%s)} ))
      send ":large_green_circle: [$HOST] $s 복구 $(date +%T) (${d}초)"
    fi
    state[$s]=$cur
  done
done
EOF
sudo chmod 755 /usr/local/bin/svc-watch.sh
```

서비스 파일은 감시 대상만 다르다. 감시 대상을 After=에 적어 서버를 끌 때 svc-watch가 가장 먼저 꺼지게 한다(종료 과정의 중단 알림 방지).

```bash
# [mail1·mail2]
sudo tee /etc/systemd/system/svc-watch.service > /dev/null <<'EOF'
[Unit]
Description=Service watcher (Slack alert)
Wants=network-online.target
After=network-online.target postfix.service dovecot.service rspamd.service clamd@scan.service unbound.service nginx.service php-fpm.service valkey.service

[Service]
ExecStart=/usr/local/bin/svc-watch.sh postfix dovecot rspamd clamd@scan unbound nginx php-fpm valkey
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now svc-watch
systemctl is-active svc-watch
```

```bash
# [ns1]
sudo tee /etc/systemd/system/svc-watch.service > /dev/null <<'EOF'
[Unit]
Description=Service watcher (Slack alert)
Wants=network-online.target
After=network-online.target named.service chronyd.service

[Service]
ExecStart=/usr/local/bin/svc-watch.sh named chronyd
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now svc-watch
systemctl is-active svc-watch
```

```bash
# 시험: 강제 종료 → Slack에 "중단" 후 "복구 (2초)"
source ~/recover.sh
recover postfix 25      # ns1은 recover named 53
```

> 📷 원본 워크북 캡처: Slack #dns-mail-alert: 연결 시험, 중단·복구 알림

