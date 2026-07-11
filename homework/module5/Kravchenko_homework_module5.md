# HW5-Kravchenko-ossf

## Домашнє завдання №5

### 1. Мережева діагностика

```bash
# 1) IP-адреси та інтерфейси
ip a

# 2) Перевірка доступності публічного вузла
ping -c 4 8.8.8.8

# 3) Перевірка listening-портів
ss -tulpn
```

**Короткий коментар:** За `ip a` визначено локальну IP-адресу активного інтерфейсу. `ping` до `8.8.8.8` показав доступність інтернету, а `ss -tulpn` відобразив приклад сервісу, що слухає порт (наприклад, `sshd` на `:22`).

### 2. SSH-доступ з ключами та config

```bash
# 1) Генерація ключа (тільки якщо ще немає)
[ -f ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""

# 2) Копіювання ключа на сервер
ssh-copy-id trainee@192.168.1.50

# 3) Оновлення ~/.ssh/config
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cat >> ~/.ssh/config << 'EOF'
Host myserver
    HostName 192.168.1.50
    User trainee
    IdentityFile ~/.ssh/id_ed25519
EOF
chmod 600 ~/.ssh/config

# 4) Підключення короткою командою
ssh myserver
```

**Короткий коментар:** У `~/.ssh/config` додано Host `myserver` для швидкого підключення. Після додавання публічного ключа вхід виконується без запиту пароля.

### 3. Копіювання файлів між машинами

```bash
# 1) Локальний тестовий файл
echo "test" > test.txt

# 2) Передача файлу через scp
scp test.txt myserver:/home/trainee/test.txt

# 3) Створення директорії на сервері
ssh myserver "mkdir -p /home/trainee/sync_dir"

# 4) Синхронізація локальної папки через rsync
mkdir -p ./sync_local
cp test.txt ./sync_local/
rsync -av ./sync_local/ myserver:/home/trainee/sync_dir/

# 5) Перевірка через sftp
sftp myserver << 'EOF'
ls -la /home/trainee
ls -la /home/trainee/sync_dir
bye
EOF
```

**Короткий коментар:** Файли передано у `/home/trainee` та `/home/trainee/sync_dir` на сервері. Для перевірки наявності файлів використано команду `ls -la` в сесії `sftp`.
