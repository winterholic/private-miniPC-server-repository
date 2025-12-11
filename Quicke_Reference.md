# 홈서버 빠른 참조 카드

## 🔐 접속
```bash
# 내부
ssh winterholic@192.168.0.xxx

# 외부 (Tailscale)
ssh winterholic@100.x.x.x
```

## 📊 모니터링
```bash
htop                    # CPU/메모리
df -h                   # 디스크
sudo ufw status         # 방화벽
status                  # 서비스 상태
```

## 💾 데이터베이스
```bash
db                      # MySQL 접속
db-root                 # Root 접속
db-backup               # 백업
db-status               # 백업 상태
```

## 📝 로그
```bash
log-nginx               # Nginx
log-redis               # Redis
log-mariadb             # MariaDB
log-auth                # SSH 로그
```

## 🔧 서비스
```bash
sudo systemctl restart nginx
sudo systemctl restart redis-server
sudo systemctl restart mariadb
sudo systemctl restart cloudflared
```

## 🚨 긴급
```bash
# 디스크 가득참
sudo journalctl --vacuum-size=500M
~/cleanup-logs.sh

# 서비스 다운
sudo systemctl status 
sudo journalctl -xeu 
```