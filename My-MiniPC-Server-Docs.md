# 홈서버 운영 가이드

> 최종 업데이트: 2024-12-11  
> 서버: winterholic-homeserver  
> OS: Ubuntu 24.04 LTS

---

## 📋 목차

1. [시스템 정보](#시스템-정보)
2. [빠른 참조](#빠른-참조)
3. [서비스 관리](#서비스-관리)
4. [데이터베이스 관리](#데이터베이스-관리)
5. [백업 & 복원](#백업--복원)
6. [모니터링](#모니터링)
7. [네트워크](#네트워크)
8. [문제 해결](#문제-해결)
9. [보안](#보안)
10. [배포](#배포)

---

## 🖥️ 시스템 정보

### 하드웨어
- **CPU**: Intel i5-12500T (6코어 12쓰레드)
- **RAM**: 32GB DDR4 3200MT/s
- **Storage**: 512GB SSD + 1TB HDD

### 네트워크
- **내부 IP**: 192.168.0.3
- **Tailscale IP**: secret
- **포트포워딩**: 없음 (Cloudflare Tunnel 사용)

### 설치된 서비스
- **Nginx**: 리버스 프록시
- **Redis**: 7.x (캐시/세션)
- **MariaDB**: 10.11 (데이터베이스)
- **Tailscale**: VPN
- **Cloudflare Tunnel**: 외부 접속

---

## ⚡ 빠른 참조

### 자주 쓰는 명령어
```bash
# SSH 접속 (Tailscale)
ssh winterholic@100.x.x.x

# 서비스 상태 확인
status

# 로그 확인
log-nginx
log-redis
log-mariadb

# DB 접속
db
db-root

# 백업
db-backup
db-status

# 시스템 모니터링
htop
~/monitor.sh
```

### 별칭 (Aliases)
```bash
# 시스템
alias ll='ls -alh'
alias df='df -h'
alias free='free -h'
alias ports='sudo netstat -tulpn'

# 로그
alias log-nginx='sudo tail -f /var/log/nginx/error.log'
alias log-redis='sudo tail -f /var/log/redis/redis-server.log'
alias log-mariadb='sudo tail -f /var/log/mysql/error.log'
alias log-auth='sudo tail -f /var/log/auth.log'
alias log-sys='sudo journalctl -f'

# 데이터베이스
alias db='mysql -uhomeserver -p homeserver'
alias db-root='sudo mysql -uroot -p'
alias db-backup='~/backups/scripts/mariadb-backup.sh'
alias db-restore='~/backups/scripts/mariadb-restore.sh'
alias db-status='~/backups/scripts/backup-status.sh'

# 서비스
alias status='systemctl status nginx redis-server mariadb'
```

---

## 🔧 서비스 관리

### Nginx
```bash
# 시작/중지/재시작
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx  # 설정만 리로드 (끊김 없음)

# 상태 확인
sudo systemctl status nginx

# 설정 테스트
sudo nginx -t

# 설정 파일 위치
/etc/nginx/nginx.conf
/etc/nginx/sites-available/homeserver
/etc/nginx/sites-enabled/

# 로그
/var/log/nginx/access.log
/var/log/nginx/error.log
```

### Redis
```bash
# 시작/중지/재시작
sudo systemctl start redis-server
sudo systemctl stop redis-server
sudo systemctl restart redis-server

# 상태 확인
sudo systemctl status redis-server

# CLI 접속
redis-cli -a <password>

# 정보 확인
redis-cli -a <password> INFO
redis-cli -a <password> INFO memory
redis-cli -a <password> DBSIZE

# 설정 파일
/etc/redis/redis.conf

# 로그
/var/log/redis/redis-server.log

# 데이터 디렉토리
/var/lib/redis/
```

### MariaDB
```bash
# 시작/중지/재시작
sudo systemctl start mariadb
sudo systemctl stop mariadb
sudo systemctl restart mariadb

# 상태 확인
sudo systemctl status mariadb

# Root 접속
sudo mysql -u root -p

# 애플리케이션 사용자 접속
mysql -u homeserver -p homeserver

# 설정 파일
/etc/mysql/mariadb.conf.d/99-custom.cnf

# 로그
/var/log/mysql/error.log
/var/log/mysql/slow.log

# 데이터 디렉토리
/var/lib/mysql/
```

### Tailscale
```bash
# 상태 확인
tailscale status

# IP 확인
tailscale ip -4

# 연결 끊기
tailscale down

# 연결
tailscale up

# 로그아웃
tailscale logout
```

### Cloudflare Tunnel
```bash
# 상태 확인
sudo systemctl status cloudflared

# 시작/중지/재시작
sudo systemctl start cloudflared
sudo systemctl stop cloudflared
sudo systemctl restart cloudflared

# 로그 확인
sudo journalctl -u cloudflared -f

# 설정 파일
~/.cloudflared/config.yml

# 수동 실행 (테스트용)
cloudflared tunnel run homeserver
```

---

## 💾 데이터베이스 관리

### 데이터베이스 생성
```sql
-- Root로 접속
sudo mysql -u root -p

-- 데이터베이스 생성
CREATE DATABASE myapp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 사용자 생성
CREATE USER 'myapp'@'localhost' IDENTIFIED BY 'strong_password';

-- 권한 부여
GRANT ALL PRIVILEGES ON myapp.* TO 'myapp'@'localhost';
FLUSH PRIVILEGES;

-- 확인
SHOW DATABASES;
EXIT;
```

### 사용자 관리
```sql
-- 사용자 목록
SELECT User, Host FROM mysql.user;

-- 권한 확인
SHOW GRANTS FOR 'homeserver'@'localhost';

-- 비밀번호 변경
ALTER USER 'homeserver'@'localhost' IDENTIFIED BY 'new_password';
FLUSH PRIVILEGES;

-- 사용자 삭제
DROP USER 'username'@'localhost';
```

### 데이터베이스 정보
```sql
-- 데이터베이스 크기
SELECT 
    table_schema AS "Database",
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)"
FROM information_schema.TABLES
GROUP BY table_schema;

-- 테이블 목록
USE homeserver;
SHOW TABLES;

-- 테이블 구조
DESCRIBE table_name;
```

---

## 💿 백업 & 복원

### 자동 백업
```bash
# 백업 스케줄 확인
crontab -l

# 수동 백업 실행
db-backup

# 백업 현황 확인
db-status

# 백업 파일 위치
~/backups/mariadb/daily/    # 7일 보관
~/backups/mariadb/weekly/   # 4주 보관
~/backups/mariadb/monthly/  # 3개월 보관
```

### 수동 백업
```bash
# 전체 데이터베이스
mysqldump -u backup -p \
  --all-databases \
  --single-transaction \
  | gzip > ~/backups/manual_backup_$(date +%Y%m%d).sql.gz

# 특정 데이터베이스
mysqldump -u homeserver -p homeserver \
  | gzip > ~/backups/homeserver_$(date +%Y%m%d).sql.gz
```

### 복원
```bash
# 백업 파일 목록 확인
ls -lht ~/backups/mariadb/daily/ | head -5

# 복원 (스크립트 사용)
db-restore ~/backups/mariadb/daily/backup_20241211_020000.sql.gz

# 수동 복원
gunzip < backup.sql.gz | mysql -u root -p

# 특정 데이터베이스만 복원
gunzip < backup.sql.gz | mysql -u root -p database_name
```

### 백업 검증
```bash
# 압축 파일 무결성 확인
gunzip -t backup.sql.gz

# 백업 내용 확인 (압축 해제 없이)
gunzip -c backup.sql.gz | head -50
```

---

## 📊 모니터링

### 시스템 리소스
```bash
# 전체 현황
htop

# CPU
top
mpstat

# 메모리
free -h
vmstat 1

# 디스크
df -h
du -sh /var/log/*
du -sh ~/backups/*

# 네트워크
nload
iftop
```

### 서비스 모니터링
```bash
# 모든 서비스 상태
status

# 프로세스 확인
ps aux | grep nginx
ps aux | grep redis
ps aux | grep mysql

# 포트 확인
sudo netstat -tulpn | grep LISTEN

# 연결 확인
sudo netstat -an | grep ESTABLISHED
```

### 로그 분석
```bash
# 최근 에러
sudo tail -50 /var/log/nginx/error.log
sudo tail -50 /var/log/redis/redis-server.log
sudo tail -50 /var/log/mysql/error.log

# 실시간 로그
log-nginx
log-redis
log-mariadb

# 여러 로그 동시에
sudo multitail /var/log/nginx/error.log \
               /var/log/redis/redis-server.log \
               /var/log/mysql/error.log

# 시스템 로그
sudo journalctl -f
sudo journalctl -u nginx -f
sudo journalctl --since "1 hour ago"
```

### 모니터링 스크립트
```bash
# 실시간 대시보드
~/monitor.sh

# 헬스체크 로그
cat ~/logs/health-check.log

# 디스크 체크
~/scripts/disk-check.sh
```

---

## 🌐 네트워크

### 내부 접속 (집 안)
```bash
# SSH
ssh winterholic@192.168.0.xxx

# 서비스 접속
http://192.168.0.xxx        # Nginx
http://192.168.0.xxx:19999  # Netdata
```

### 외부 접속 (Tailscale)
```bash
# SSH
ssh winterholic@100.x.x.x

# 서비스 접속
http://100.x.x.x        # Nginx
http://100.x.x.x:19999  # Netdata
```

### 공개 서비스 (Cloudflare Tunnel)
```bash
# API 엔드포인트
https://api.yourdomain.com
https://shop.yourdomain.com
https://blog.yourdomain.com
```

### 방화벽
```bash
# 상태 확인
sudo ufw status verbose

# 규칙 확인
sudo ufw status numbered

# 허용 추가 (필요 시)
sudo ufw allow from 192.168.0.0/24

# 재시작
sudo ufw disable
sudo ufw enable
```

---

## 🚨 문제 해결

### 서비스가 시작 안 됨
```bash
# 1. 상태 확인
sudo systemctl status <service>

# 2. 로그 확인
sudo journalctl -xeu <service>

# 3. 설정 파일 확인
# Nginx:
sudo nginx -t

# MariaDB:
sudo mysqld --help --verbose | head -20

# 4. 포트 충돌 확인
sudo netstat -tulpn | grep <port>

# 5. 권한 확인
ls -la /var/lib/mysql/
ls -la /var/log/mysql/
```

### 디스크 가득 참
```bash
# 용량 확인
df -h

# 큰 파일/디렉토리 찾기
sudo du -sh /* | sort -hr | head -10
sudo du -sh /var/* | sort -hr | head -10

# 로그 정리
sudo journalctl --vacuum-size=500M
~/cleanup-logs.sh

# 오래된 백업 삭제
find ~/backups -name "*.sql.gz" -mtime +30 -delete
```

### 메모리 부족
```bash
# 메모리 확인
free -h

# 프로세스별 메모리
ps aux --sort=-%mem | head -10

# Redis 메모리
redis-cli -a <password> INFO memory

# MariaDB 메모리
mysql -u root -p -e "SHOW VARIABLES LIKE 'innodb_buffer_pool_size';"

# Swap 확인
swapon --show

# 캐시 정리 (신중하게!)
# sudo sync && echo 3 | sudo tee /proc/sys/vm/drop_caches
```

### 접속 안 됨
```bash
# Tailscale 확인
tailscale status
tailscale ping 100.x.x.x

# Cloudflare Tunnel 확인
sudo systemctl status cloudflared
sudo journalctl -u cloudflared -f

# DNS 확인
nslookup api.yourdomain.com

# 방화벽 확인
sudo ufw status

# 서비스 확인
systemctl status nginx redis-server mariadb
```

### 느린 쿼리
```bash
# 슬로우 쿼리 로그 확인
sudo tail -50 /var/log/mysql/slow.log

# 현재 실행 중인 쿼리
mysql -u root -p -e "SHOW FULL PROCESSLIST;"

# 쿼리 분석
mysql -u root -p
EXPLAIN SELECT ...;
```

---

## 🔒 보안

### SSH 키 관리
```bash
# 공개키 위치
~/.ssh/authorized_keys

# 새 키 추가
cat new_key.pub >> ~/.ssh/authorized_keys

# 권한 확인
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### 비밀번호 변경
```bash
# 시스템 사용자
passwd

# MariaDB root
sudo mysql -u root -p
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
FLUSH PRIVILEGES;

# Redis
sudo nano /etc/redis/redis.conf
# requirepass 수정
sudo systemctl restart redis-server
```

### fail2ban 확인
```bash
# 상태
sudo systemctl status fail2ban

# 차단된 IP 확인
sudo fail2ban-client status sshd

# IP 차단 해제
sudo fail2ban-client set sshd unbanip 1.2.3.4
```

### 보안 업데이트
```bash
# 업데이트 확인
sudo apt update
sudo apt list --upgradable

# 보안 업데이트 설치
sudo apt upgrade

# 자동 업데이트 상태
sudo systemctl status unattended-upgrades
```

---

## 🚀 배포

### Git으로 코드 가져오기
```bash
# 프로젝트 클론
cd ~/projects/services
git clone git@github.com:username/project.git

# 업데이트
cd project
git pull
```

### Docker로 실행 (예정)
```bash
# 빌드
docker build -t myapp:latest .

# 실행
docker run -d \
  --name myapp \
  -p 8080:8080 \
  --env-file .env \
  myapp:latest

# 확인
docker ps
docker logs myapp
```

### Nginx에 등록
```bash
# 설정 파일 생성
sudo nano /etc/nginx/sites-available/myapp

# 예시:
server {
    listen 80;
    server_name myapp.yourdomain.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# 활성화
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Cloudflare Tunnel 추가
```bash
# config.yml 수정
nano ~/.cloudflared/config.yml

# ingress에 추가:
  - hostname: myapp.yourdomain.com
    service: http://localhost:8080

# DNS 라우팅
cloudflared tunnel route dns homeserver myapp.yourdomain.com

# 재시작
sudo systemctl restart cloudflared
```

---

## 📝 중요 파일 위치

### 설정 파일
```
Nginx:          /etc/nginx/
Redis:          /etc/redis/redis.conf
MariaDB:        /etc/mysql/mariadb.conf.d/99-custom.cnf
Cloudflare:     ~/.cloudflared/config.yml
SSH:            ~/.ssh/
환경 변수:       ~/.env
```

### 데이터 디렉토리
```
MariaDB:        /var/lib/mysql/
Redis:          /var/lib/redis/
백업:           ~/backups/
프로젝트:       ~/projects/
스크립트:       ~/scripts/
로그:           ~/logs/
```

### 로그 파일
```
Nginx:          /var/log/nginx/
Redis:          /var/log/redis/
MariaDB:        /var/log/mysql/
시스템:         /var/log/auth.log, /var/log/syslog
Cloudflare:     journalctl -u cloudflared
```

---

## 🆘 긴급 연락처

### 문서

- Ubuntu: https://ubuntu.com/server/docs
- Nginx: https://nginx.org/en/docs/
- MariaDB: https://mariadb.com/kb/
- Redis: https://redis.io/docs/
- Cloudflare: https://developers.cloudflare.com/

### 커뮤니티

- Stack Overflow
- Reddit: r/homelab, r/selfhosted
- GitHub Issues

---

## 📚 추가 자료

### 스크립트
```bash
# 백업
~/backups/scripts/mariadb-backup.sh
~/backups/scripts/mariadb-restore.sh
~/backups/scripts/backup-status.sh

# 모니터링
~/scripts/health-check.sh
~/scripts/disk-check.sh
~/monitor.sh
```

### 설정 백업
```bash
# 중요 설정 백업
tar -czf ~/backups/config_backup_$(date +%Y%m%d).tar.gz \
  /etc/nginx/ \
  /etc/redis/ \
  /etc/mysql/mariadb.conf.d/ \
  ~/.cloudflared/ \
  ~/.ssh/ \
  ~/.bashrc \
  ~/.env
```

---

## 🔄 정기 작업

### 매일
- ✅ 자동 백업 (새벽 2시)
- ✅ 헬스체크 (10분마다)

### 매주
- 📅 백업 상태 확인
- 📅 디스크 사용량 확인
- 📅 로그 확인

### 매월
- 📅 보안 업데이트
- 📅 오래된 백업 정리
- 📅 사용하지 않는 파일 정리

---

**마지막 업데이트**: 2024-12-11  
**작성자**: winterholic  
**버전**: 1.0