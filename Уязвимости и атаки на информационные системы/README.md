# Домашнее задание к занятию "`Уязвимости и атаки на информационные системы`" - `Кузьмина Варвара`
Задание 1: Анализ уязвимостей Metasploitable 2

### 1. Развертывание и настройка
В среде VirtualBox были развернуты две виртуальные машины:
1. **Kali Linux** (атакующая машина, IP: `192.168.100.20`).
2. **Metasploitable 2** (целевая машина, IP: `192.168.100.10`).

Обе машины были подключены к внутренней сети (Internal Network) `pentest` для обеспечения изолированного взаимодействия. Связь проверена утилитой `ping` (0% потерь пакетов).

### 2. Сканирование сети (Nmap)
Для исследования целевой машины использовался агрессивный режим сканирования Nmap (согласно лекции):
```bash
nmap -A 192.168.100.10
Результаты сканирования:
(Скриншоты результатов сканирования)

https://xn--%20%20%20%20%20-zlmaddy3fdyzadfhbe0c1cuiufdamwd4fta8abjj2ad4f8e7lka8n/nmap_scan1.png

https://xn--%20%20%20%20%20-zlmaddy3fdyzadfhbe0c1cuiufdamwd4fta8abjj2ad4f8e7lka8n/nmap_scan2.png

https://xn--%20%20%20%20%20-zlmaddy3fdyzadfhbe0c1cuiufdamwd4fta8abjj2ad4f8e7lka8n/nmap_scan3.png

Обнаруженные сетевые службы:

21/tcp — FTP (vsftpd 2.3.4), разрешен анонимный вход

22/tcp — SSH (OpenSSH 4.7p1)

23/tcp — Telnet (Linux telnetd)

25/tcp — SMTP (Postfix smtpd)

53/tcp — DNS (ISC BIND 9.4.2)

80/tcp — HTTP (Apache httpd 2.2.8)

111/tcp — rpcbind

139, 445/tcp — SMB (Samba)

512, 513, 514/tcp — exec, login, shell (r-службы)

1099/tcp — Java RMI

1524/tcp — Bindshell (Metasploitable root shell)

2049/tcp — NFS

2121/tcp — FTP (ProFTPD)

3306/tcp — MySQL (5.0.51a)

5432/tcp — PostgreSQL

5900/tcp — VNC

6000/tcp — X11

6667/tcp — IRC (UnrealIRCd)

8009/tcp — AJP13 (Apache Jserv)

8180/tcp — HTTP (Apache Tomcat)

ОС: Linux 2.6.X (Ubuntu)

3. Обнаруженные уязвимости
По результатам сканирования были найдены версии ПО, для которых существуют публичные эксплойты. Поиск осуществлялся на ресурсе Exploit-DB.

vsftpd 2.3.4 - Backdoor Command Execution

Служба: FTP (порт 21)

CVE: CVE-2011-2523

Ссылка: https://www.exploit-db.com/exploits/49757

UnrealIRCd 3.2.8.1 - Backdoor Command Execution

Служба: IRC (порт 6667)

CVE: CVE-2010-2075

Ссылка: https://www.exploit-db.com/exploits/16922

Samba 3.0.20 < 3.0.25rc3 - 'Username' map script' Command Execution

Служба: SMB (порты 139/445)

CVE: CVE-2007-2447

Ссылка: https://www.exploit-db.com/exploits/16320
