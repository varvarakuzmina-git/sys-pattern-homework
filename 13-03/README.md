# Домашнее задание к занятию "Защита сети" - Кузьмина Варвара


## Задание 1: Разведка системы и анализ логов Suricata и Fail2ban


### 1. Подготовка стенда
В VirtualBox развернуты три машины в изолированной сети `pentest`:
*   **Kali Linux** (атакующая, IP: `10.10.10.75`).
*   **Debian-Target** (защищаемая, IP: `10.10.10.1`, установлены Suricata и Fail2ban).

На Debian запущен SSH-сервер (порт 22) для возможности проведения брутфорс-атаки.

### 2. Сканирование Nmap и реакция Suricata
Были выполнены команды `sudo nmap -sA`, `-sT`, `-sS`, `-sV` по адресу `10.10.10.1`. 

**Результат:**
*   Nmap во всех режимах показал, что все 1000 портов закрыты (`closed`/`reset`).
*   Логи Suricata (`/var/log/suricata/fast.log`) остались **пустыми** после сканирования. Это объясняется тем, что в стандартном наборе правил (Emerging Threats Open) нет сигнатур на простое TCP-сканирование. Suricata игнорирует разведку, чтобы не засорять логи.

### 3. Брутфорс-атака Hydra и реакция систем защиты
Для проверки реакции систем на явную атаку была выполнена попытка подбора пароля к SSH:
hydra -L users.txt -P pass.txt 10.10.10.1 ssh

![Атака Hydra](hydra_attack.png)

**Реакция Suricata (`fast.log`):**
В логе появились многочисленные предупреждения:
`SURICATA STREAM excessive retransmissions` и `Generic Protocol Command Decode`.
Suricata зафиксировала аномалию в трафике, характерную для автоматизированного перебора.

![Лог Suricata](suricata_alert.png)

**Реакция Fail2ban (`fail2ban.log`):**
Fail2ban отслеживает лог `/var/log/auth.log`. Обнаружив множество неудачных попыток входа с IP `10.10.10.75`, он вынес решение о блокировке:
`NOTICE [sshd] Ban 10.10.10.75`.
IP-адрес атакующей машины был заблокирован на 600 секунд (по умолчанию).

![Лог Fail2ban](fail2ban_ban.png)

### Вывод
Suricata (IDS) успешно фиксирует аномальную сетевую активность, но для нее требуются соответствующие правила (сигнатуры). Fail2ban (IPS) в свою очередь эффективно реагирует на попытки брутфорса, автоматически блокируя источник атаки.


## Задание 2: Атака на подбор пароля SSH и настройка Fail2ban


### 1. Настройка Fail2ban
Для включения защиты SSH был создан файл `/etc/fail2ban/jail.local` со следующей конфигурацией:
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = %(sshd_log)s
maxretry = 6

После перезапуска службы (`sudo systemctl restart fail2ban`) статус подтвердил, что тюрьма `sshd` активна (Jail list: sshd).

### 2. Проведение атаки Hydra
На машине Kali были созданы файлы `users.txt` (логины: root, admin, user, vkuzmina) и `pass.txt` (пароли: 123456, password, qwerty, admin, root, 12345678). 

Была выполнена команда:
hydra -L users.txt -P pass.txt 10.10.10.1 ssh

![Атака Hydra](hydra_attack_task2.png)
*(Пароль не был подобран, но атака была выполнена: 24 попытки входа).*

### 3. Реакция систем защиты

**События в логе Suricata (`/var/log/suricata/fast.log`):**
Suricata зафиксировала аномалию в трафике. Помимо общих предупреждений о ретрансмиссиях (`SURICATA STREAM excessive retransmissions`), появились специфичные события, указывающие на попытку взаимодействия с SSH-сервером:
`SURICATA AppLayer Detect protocol only one direction`
`SURICATA SSH invalid banner`

![Лог Suricata](suricata_alert_task2.png)

**События в логе Fail2ban (`/var/log/fail2ban.log`):**
Fail2ban отследил множество неудачных попыток входа с IP `10.10.10.75` и применил блокировку:
`NOTICE [sshd] Ban 10.10.10.75`
IP-адрес атакующей машины был заблокирован на 600 секунд (согласно настройке bantime).

![Лог Fail2ban](fail2ban_ban_task2.png)

### Вывод
Настройка Fail2ban через `jail.local` успешно активировала защиту SSH. Атака Hydra была обнаружена как Suricata (на уровне сетевых аномалий), так и Fail2ban (на уровне системных логов), который автоматически заблокировал источник атаки.

