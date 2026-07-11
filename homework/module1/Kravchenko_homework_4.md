# Домашнє завдання №4. Пакети, сервіси та журнали

## Завдання 1. Менеджери пакетів

```bash
# 1) Оновлення списку пакетів
sudo apt update

# 2) Встановлення утиліти tree
sudo apt install -y tree

# 3) Перевірка встановлення та версії
dpkg -l | grep '^ii' | grep tree
tree --version

# 4) Видалення пакета
sudo apt remove -y tree
```

## Завдання 2. Керування сервісами через systemctl

```bash
# 1) Перевірка статусу сервісу (використано cron)
systemctl status cron

# 2) Зупинка та перевірка, що не активний
sudo systemctl stop cron
systemctl is-active cron

# 3) Повторний запуск
sudo systemctl start cron
systemctl is-active cron

# 4) Додавання в автозавантаження
sudo systemctl enable cron
systemctl is-enabled cron
```

## Завдання 3. Робота з логами

```bash
# 1) Останні 10 рядків syslog
cd /var/log
tail -n 10 syslog

# 2) Перегляд тільки помилок (priority err)
journalctl -p err -b

# 3) Запис про запуск/зупинку сервісу cron
journalctl -u cron --since "1 hour ago" | grep -Ei "Started|Stopped|start|stop"
```

## Завдання 4. Створення власного сервісу

```bash
# 1) Створення bash-скрипта у домашньому каталозі
cat > /home/trainee/myscript.sh << 'EOF'
#!/usr/bin/env bash
while true; do
  date >> /home/trainee/myscript.log
  sleep 1
done
EOF

chmod +x /home/trainee/myscript.sh

# 2) Створення unit-файла сервісу
sudo tee /etc/systemd/system/myscript.service > /dev/null << 'EOF'
[Unit]
Description=My simple date writer service
After=network.target

[Service]
Type=simple
User=trainee
ExecStart=/home/trainee/myscript.sh
Restart=always
RestartSec=1

[Install]
WantedBy=multi-user.target
EOF

# 3) Перезавантаження systemd та запуск сервісу
sudo systemctl daemon-reload
sudo systemctl enable --now myscript.service

# 4) Перевірка статусу і наявності записів у файлі
systemctl status myscript.service
tail -n 10 /home/trainee/myscript.log
```
