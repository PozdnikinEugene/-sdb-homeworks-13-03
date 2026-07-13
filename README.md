# Домашнее задание к занятию "`Защита сети`" - `Поздникин Е.Н.`


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1

#### Запускаю сканирование nmap 
```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.4p1 Debian 5+deb11u7 (protocol 2.0)
MAC Address: 52:54:00:60:8D:32 (QEMU virtual NIC)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```
По результатам сканирования определяется OS: Linux и только один сервис ssh который работает на 22 порту.

Вижу события в логах suricata которые свидетельствуют о сканировании.
```
root@tareget:/home/eugene# tail -n 100 -f /var/log/suricata/fast.log
07/13/2026-11:52:27.684525  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:37372 -> 192.168.122.188:3306
07/13/2026-11:52:27.688380  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:47966 -> 192.168.122.188:1521
07/13/2026-11:52:27.688730  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:53938 -> 192.168.122.188:1433
07/13/2026-11:52:27.704216  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:59548 -> 192.168.122.188:5432
07/13/2026-11:52:27.707828  [**] [1:2002910:6] ET SCAN Potential VNC Scan 5800-5820 [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.122.221:46882 -> 192.168.122.188:5810
07/13/2026-11:52:46.887712  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:42697 -> 192.168.122.188:3306
07/13/2026-11:52:46.895175  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:42697 -> 192.168.122.188:1521
07/13/2026-11:52:46.895007  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:42697 -> 192.168.122.188:1433
07/13/2026-11:52:46.896725  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:42697 -> 192.168.122.188:5432
07/13/2026-11:53:15.547651  [**] [1:2010937:3] ET SCAN Suspicious inbound to mySQL port 3306 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:40989 -> 192.168.122.188:3306
07/13/2026-11:53:15.552690  [**] [1:2010936:3] ET SCAN Suspicious inbound to Oracle SQL port 1521 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:40989 -> 192.168.122.188:1521
07/13/2026-11:53:15.552007  [**] [1:2010939:3] ET SCAN Suspicious inbound to PostgreSQL port 5432 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:40989 -> 192.168.122.188:5432
07/13/2026-11:53:15.557998  [**] [1:2010935:3] ET SCAN Suspicious inbound to MSSQL port 1433 [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 192.168.122.221:40989 -> 192.168.122.188:1433
```

В логах fail2ban при сканировании нет, очевидно из-за того что попыток аутентифакиции нет.

---

### Задание 2

В логах suricata:
Уже события говорящее о переборе SSH
```
root@tareget:/home/eugene# tail -n 100 -f /var/log/suricata/fast.log

07/13/2026-12:13:33.012344  [**] [1:2001219:20] ET SCAN Potential SSH Scan [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.122.221:45852 -> 192.168.122.188:22
07/13/2026-12:13:33.012344  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.122.221:45852 -> 192.168.122.188:22
07/13/2026-12:13:33.013352  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.122.221:45922 -> 192.168.122.188:22
07/13/2026-12:13:33.016434  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.122.188:22 -> 192.168.122.221:45922
07/13/2026-12:13:33.016401  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.122.188:22 -> 192.168.122.221:45920
07/13/2026-12:13:33.013640  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.122.221:45950 -> 192.168.122.188:22
07/13/2026-12:13:33.016834  [**] [1:2260002:1] SURICATA Applayer Detect protocol only one direction [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {TCP} 192.168.122.188:22 -> 192.168.122.221:45950
07/13/2026-12:13:33.239930  [**] [1:2003068:7] ET SCAN Potential SSH Scan OUTBOUND [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.122.221:45994 -> 192.168.122.188:22
```
В логх fail2ban:
События от sshd от том что найден адрес который ведет негативную активность, а в конце и вовсе попадает в бан.
```
2026-07-13 12:13:42,791 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:32
2026-07-13 12:13:42,793 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,793 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,794 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,794 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,796 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,796 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,796 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,797 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,797 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,797 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,799 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,799 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,799 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:33
2026-07-13 12:13:42,800 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,801 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,801 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,801 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,801 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,802 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,802 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,802 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,803 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,803 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,803 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,804 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,804 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,805 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,805 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,805 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,806 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,806 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:35
2026-07-13 12:13:42,808 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:37
2026-07-13 12:13:42,808 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:37
2026-07-13 12:13:42,808 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:37
2026-07-13 12:13:42,809 fail2ban.filter         [2800]: INFO    [sshd] Found 192.168.122.221 - 2026-07-13 12:13:37
2026-07-13 12:13:43,187 fail2ban.actions        [2800]: NOTICE  [sshd] Ban 192.168.122.221
2026-07-13 12:13:43,281 fail2ban.actions        [2800]: NOTICE  [sshd] 192.168.122.221 already banned
```
#### Отмечу что способ аутентификации в системе по SSH с паролем не является безопасным, и не является хорошей практикой, и следует от него отказаться в пользу метода входа по ключу, а пароль отключить.

Приведу пример.
Начинал проводить работы как обчно на облачной ВМ, и там эта мера уже соблюдена.
После начала атаки получаем ошибку  `[ERROR] target ssh://192.168.1.4:22/ does not support password authentication (method reply 4).`
Атака не удалась.
```
root@my-sql-slave:/home/user1# hydra -L users.txt -P pass.txt 192.168.1.4 ssh
Hydra v9.2 (c) 2021 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).

Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-07-12 18:08:37
[WARNING] Many SSH configurations limit the number of parallel tasks, it is recommended to reduce the tasks: use -t 4
[DATA] max 16 tasks per 1 server, overall 16 tasks, 20 login tries (l:4/p:5), ~2 tries per task
[DATA] attacking ssh://192.168.1.4:22/
[ERROR] target ssh://192.168.1.4:22/ does not support password authentication (method reply 4).
```
---
