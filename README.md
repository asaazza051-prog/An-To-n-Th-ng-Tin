# Dương Công Định — Security Engineer 🔒

[![Profile views](https://komarev.com/ghpvc/?username=asaazza051-prog&color=0e75b6)](https://komarev.com/ghpvc/?username=asaazza051-prog&color=0e75b6)

Chuyên gia An toàn Thông tin (Security Engineer) — chuyên triển khai SIEM/FIM, tích hợp Threat Intelligence và xây dựng pipeline cảnh báo thời gian thực chi phí thấp cho doanh nghiệp nhỏ (SME). Mục tiêu: giải pháp đáng tin cậy, dễ vận hành, ưu tiên mã nguồn mở.

---

## 🔒 Dự án chính: Real-Time SIEM Alerting System for SMEs

Hệ thống giám sát và cảnh báo mã độc tự động thời gian thực cho SME — sử dụng Wazuh để FIM, Splunk để indexing & alerting, một webhook Python xử lý alert, tra cứu VirusTotal và gửi cảnh báo qua Telegram.

Kiến trúc tóm tắt:  
Wazuh Agents (Windows/Linux endpoints)  
↓ (encrypted syslog)  
Wazuh Server → Splunk (indexing + realtime alert via Splunk Universal Forwarder)  
↓ (Webhook POST JSON)  
Python Flask Webhook (webhook.py) → VirusTotal API (hash lookup)  
↓  
Telegram Bot → Admin nhận 2 tin nhắn:  
- Sự kiện thay đổi file (path, hash, host, time)  
- Kết quả VirusTotal (số engine phát hiện + link)

Mã webhook hiện có trong repo: https://github.com/asaazza051-prog/Siem/blob/main/webhook.py

Tính năng chính:
- Realtime File Integrity Monitoring (FIM) bằng Wazuh  
- Tự động kiểm tra hash trên VirusTotal khi phát hiện file mới/thay đổi  
- Cảnh báo Telegram 2 giai đoạn (event + VT result nếu khả nghi)  
- Không dùng Docker — hướng dẫn chạy bằng systemd/Python theo yêu cầu

---

## ⚙️ Công nghệ sử dụng
- Wazuh 4.x — Agent & Server (FIM, log collection)  
- Splunk (Indexer) + Splunk Universal Forwarder (UF) — forward log Wazuh → Splunk  
- Python 3.11 + Flask — webhook xử lý alert (webhook.py)  
- VirusTotal API v3 — Threat intelligence  
- Telegram Bot — kênh cảnh báo realtime  
- systemd + Python (chạy trực tiếp) — phương án triển khai bạn chọn (Phương án 4)

---

## 🔧 Hướng dẫn triển khai chi tiết — CHẠY WEBHOOK BẰNG SYSTEMD (Python)

Phần này hướng dẫn triển khai webhook bằng systemd chạy trực tiếp Python (phương án bạn chọn). Nội dung bao gồm: tạo user, copy mã, venv, requirements, `.env`, unit file systemd, kiểm tra và bảo mật.

### 1) Yêu cầu trước
- Server host webhook (Ubuntu 20.04+/CentOS 7+) có Python 3.11.  
- `webhook.py` đã có trong repo (https://github.com/asaazza051-prog/Siem/blob/main/webhook.py).  
- VirusTotal API key, Telegram Bot token và Telegram Chat ID.  
- Quyền sudo để tạo user/systemd.

---

### 2) File requirements (nếu chưa có)
Tạo `requirements.txt` với nội dung tối thiểu:
```text
Flask>=2.0
requests>=2.28
python-dotenv>=1.0
# Optional:
prometheus_client>=0.16
```

---

### 3) Tạo user & thư mục, clone mã
Thực hiện dưới quyền sudo:
```bash
sudo useradd -r -s /usr/sbin/nologin siem || true
sudo mkdir -p /opt/siem
sudo chown $(whoami):$(whoami) /opt/siem    # tạm thời copy bằng user hiện tại
git clone https://github.com/asaazza051-prog/Siem.git /opt/siem
sudo chown -R siem:siem /opt/siem
```

---

### 4) Tạo virtualenv và cài dependencies
```bash
sudo -u siem -H bash -c 'python3 -m venv /opt/siem/venv'
sudo -u siem -H bash -c '/opt/siem/venv/bin/pip install -U pip'
sudo -u siem -H bash -c '/opt/siem/venv/bin/pip install -r /opt/siem/requirements.txt'
# Nếu không có requirements.txt:
# sudo -u siem -H /opt/siem/venv/bin/pip install flask requests python-dotenv
```

---

### 5) Tạo file `.env` (bắt buộc, KHÔNG commit)
Tạo `/opt/siem/.env` với nội dung (chỉnh giá trị thực tế):
```env
VT_API_KEY=your_virustotal_api_key
TELEGRAM_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
TELEGRAM_CHAT_ID=987654321      # Chat ID (bắt buộc), không phải username
PORT=8080
TG_MIN_INTERVAL=2.0
LOG_LEVEL=INFO
PROM_PORT=9090
MAX_WORKERS=4
```
Lưu ý:
- `TELEGRAM_CHAT_ID` phải là numeric chat id hoặc nhóm; username như "Duong Dinh" không dùng trực tiếp. Nếu bạn chỉ có username, dùng API để lấy chat_id hoặc chat với bot để biết id.
- Đặt file quyền chặt:
```bash
sudo chown siem:siem /opt/siem/.env
sudo chmod 640 /opt/siem/.env
```

---

### 6) Systemd unit (Phương án 4 — chạy trực tiếp bằng Python)

Tạo unit file `/etc/systemd/system/siem-webhook-python.service` với nội dung sau:

```ini
[Unit]
Description=SIEM Webhook (Python) - webhook.py
After=network.target

[Service]
Type=simple
User=siem
Group=siem
WorkingDirectory=/opt/siem
EnvironmentFile=/opt/siem/.env
ExecStart=/opt/siem/venv/bin/python /opt/siem/webhook.py
Restart=on-failure
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

---

### 7) Enable & start service
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now siem-webhook-python.service
sudo systemctl status siem-webhook-python.service
sudo journalctl -u siem-webhook-python.service -f
```

---

### 8) Kiểm tra endpoint & health
- Health:
```bash
curl http://<webhook-host>:8080/health
# Expect JSON with status, hostname, vt, tg
```
- Test POST (từ Splunk server hoặc local):
```bash
curl -v -X POST -H "Content-Type: application/json" -d '{"test":"ok"}' http://<webhook-host>:8080/siem
```
- Kiểm tra logs:
```bash
sudo journalctl -u siem-webhook-python.service -n 200 --no-pager
```

---

## 🔐 Bảo mật & vận hành (Production checklist)
- Không commit `.env` vào repo. Sử dụng Vault/KMS nếu có.  
- Nếu webhook public, đặt reverse-proxy (nginx) và TLS; nếu chỉ Splunk gọi thì bind/internal access + firewall.  
- Rate-limit và cache kết quả VirusTotal (webhook.py có @lru_cache; cân nhắc Redis nếu scale lớn).  
- Giám sát `/health` và tạo alert nếu service down.  
- Xác thực incoming requests: nếu có thể, whitelist IP Splunk hoặc đặt một secret token trong payload và kiểm tra trong `webhook.py`.  
- Theo dõi usage/limit của VirusTotal (free API có quota).

---

## 🧩 Tích hợp với Splunk (tóm tắt nhanh)
1. Cài Splunk Universal Forwarder (UF) trên Wazuh Server.  
2. Trong UF, `inputs.conf` monitor file alerts (ví dụ `/var/ossec/logs/alerts/alerts.json`).  
3. `outputs.conf` forward tới Splunk Indexer (port 9997).  
4. Trên Splunk Indexer, tạo Saved Search (rule.id 550–559) → Alert → Trigger Webhook → URL http://<webhook-host>:8080/siem  
5. Custom payload: gửi `result` JSON hoặc các field cần thiết (ví dụ path, sha256, _raw, _time).

Ví dụ SPL để detect FIM:
```
index="ossec" sourcetype="wazuh:alerts:json" ("rule.id"=550 OR "rule.id"=551 OR "rule.id"=552 OR "rule.id"=553 OR "rule.id"=554 OR "rule.id"=555 OR "rule.id"=556 OR "rule.id"=557 OR "rule.id"=558 OR "rule.id"=559)
```

---

## 🔎 Troubleshooting — Vấn đề thường gặp
- Service không khởi động: `journalctl -u siem-webhook-python.service` — xem lỗi import/permission.  
- Webhook nhận nhưng không gửi Telegram: kiểm tra `.env` token/chat_id, xem logs.  
- VT trả lỗi/404: hash chưa có trên VT hoặc quota; kiểm tra API key và cache.  
- Splunk không gửi tới webhook: kiểm tra kết nối từ Splunk server, thử `curl` trực tiếp từ Splunk server.

---

## 📂 Các file quan trọng
- webhook.py — entrypoint webhook (có trong repo)  
- requirements.txt — dependencies (tạo nếu chưa có)  
- .env — secrets (KHÔNG commit)  
- /etc/systemd/system/siem-webhook-python.service — unit file để deploy (mẫu ở trên)

---

## 📫 Liên hệ
- Tên: Dương Công Định  
- Vai trò: Security Engineer  
- Email: duongdinh242004@gmail.com  
- Telegram: Duong Dinh  (Lưu ý: webhook cần `TELEGRAM_CHAT_ID` numeric)

---

Nếu bạn muốn, mình sẽ:
- Thêm file `siem-webhook-python.service` và `requirements.txt` trực tiếp vào repo (gửi nội dung để bạn paste), hoặc
- Tạo script `install.sh` thực hiện các bước (tự động tạo user, venv, cài dependencies, set permissions) — bạn chỉ cần chạy và nhập `.env` thủ công.

Hãy chọn:
- "Add unit + requirements to repo" hoặc
- "Generate install.sh" hoặc
- "Nothing — tôi deploy thủ công"

Mình sẽ tạo file tương ứng và đính kèm nội dung để bạn copy vào server/repo.  
