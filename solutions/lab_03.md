# Практическая работа № 3


## Подсистема безопасности Linux: пользователи, права, SSH, процессы


## Часть 1. Стенд и подключение по паролю

В конфигурации SSH на первом этапе были установлены параметры:

```text
PermitRootLogin yes
MaxAuthTries 2
LoginGraceTime 30
```
Эффективные значения проверены командой `sudo sshd -T` с фильтрацией. Получены `permitrootlogin yes`, `maxauthtries 2`, `logingracetime 30`. Команда `who` показала root на pts/0 и vboxuser на seat0 и tty2.

[![Virtual-Box-Virtual-Linux-04-12-2026-20-06-46.png](https://i.postimg.cc/B669zZLr/Virtual-Box-Virtual-Linux-04-12-2026-20-06-46.png)](https://postimg.cc/VS3Vr8Fg)

*Рисунок 1 — Параметры SSH, who, ss и проверка переданного файла.*

[![Snimok-ekrana-2026-12-04-193401.png](https://i.postimg.cc/8P8k7WrX/Snimok-ekrana-2026-12-04-193401.png)](https://postimg.cc/G9QnN4Kv)

*Рисунок 2 — Передача файла из Windows в Linux.*

```bash
scp -P 2221 test_from_win_to_lin.txt sae-1@127.0.0.1:/home/sae-1/
```
Передача завершилась на 100%; на ВМ файл прочитан командой `cat`.

## Часть 2. Пользователи и группы

### Скрипт script31

```bash
#!/bin/bash

if [ "$#" -ne 2 ]; then
	echo "Wrong parameters"
	exit 1
fi

if [ "$EUID" -ne 0 ]; then
	echo "Permission denied"
	exit 1
fi

count=$1
num=$2

for ((i=num; i<count+num; i++)); do
	user="u$i"
	password="DerParol$i"
	if id "$user" &>/dev/null; then
		echo "User exists"
	else
		adduser --disabled-password --gecos "" "$user"
		echo "$user:$password" | chpasswd
		echo "User generated"
	fi
done
```

Скрипт принимает количество и начальный номер, проверяет существование учётной записи через id, создаёт отсутствующие записи и назначает учебные пароли через chpasswd.

Созданы u1–u5. Группа project (GID 1007) включает u1 и u2, sec2read (GID 1008) — u4 и u5.

[![id-s.png](https://i.postimg.cc/zX3wGsK1/id-s.png)](https://postimg.cc/kB3RjhTj)

*Рисунок 3 — Результат id u1 u2 u3 u4 u5.*
| Пользователь | UID | GID | Дополнительные группы |
|---|---:|---:|---|
| u1 | 1002 | 1002 | users, project |
| u2 | 1003 | 1003 | users, project |
| u3 | 1004 | 1004 | users |
| u4 | 1005 | 1005 | users, sec2read |
| u5 | 1006 | 1006 | users, sec2read |

[![etc-passwd.png](https://i.postimg.cc/d3wWf4xB/etc-passwd.png)](https://postimg.cc/tZvtZtyZ)

*Рисунок 4 — Записи /etc/passwd.*

[![etc-group.png](https://i.postimg.cc/BbBzZdKh/etc-group.png)](https://postimg.cc/XBXLQ1xF)

*Рисунок 5 — Записи /etc/group.*
Формат passwd: имя, маркер пароля (x), UID, GID, GECOS (описание), домашний каталог, оболочка. Формат group: имя группы, маркер пароля, GID, список дополнительных участников.

## Часть 3. Права на файлы и каталоги

[![ls-ld.png](https://i.postimg.cc/7YTCcwSn/ls-ld.png)](https://postimg.cc/0bP2KgWz)

*Рисунок 6 — Вывод ls -ld и ls -lR /DATA.*

[![stat.png](https://i.postimg.cc/t43sqkSd/stat.png)](https://postimg.cc/JshrKNWt)

*Рисунок 7 — Проверка прав командой stat.*
| Объект | Владелец:группа | Режим | Символьные права |
|---|---|---|---|
| /DATA | root:project | 2775 | drwxrwsr-x |
| /DATA/sec1 | root:project | 3777 | drwxrwsrwt |
| /DATA/sec2 | u1:sec2read | 2750 | drwxr-s--- |
| /DATA/sec3 | root:project | 2755 | drwxr-sr-x |
| /DATA/sec3/nano | root:project | 4777 | -rwsrwxrwx |

- /DATA: группа может создавать и удалять записи, остальные — читать список и проходить каталог. Изменение содержимого файлов зависит от их собственных прав.
- sec1: запись доступна всем, sticky bit ограничивает удаление и переименование чужих записей; SGID обеспечивает наследование группы.
- sec2: u1 имеет полный доступ, u4 и u5 — чтение списка и проход; остальные не имеют доступа. Чтение самих файлов зависит от их режима.
- sec3: доступен для прохода всем. У nano установлен SUID, владелец root. Это опасная конфигурация, особенно при разрешённой всем записи; её нельзя оставлять на рабочей системе. Фактическое сохранение SUID при изменении файла зависит от системы.

## Часть 4. SSH-аутентификация по ключам

[![izmenennyj-konfig-dla-c-4.png](https://i.postimg.cc/sXvSgSZj/izmenennyj-konfig-dla-c-4.png)](https://postimg.cc/1n14W8H2)

*Рисунок 8 — Изменённая конфигурация SSH.*

```text
PermitRootLogin no
LoginGraceTime 30
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no
```

[![scp-i-proverka-izmenenij-c4.png](https://i.postimg.cc/zGQq1g5h/scp-i-proverka-izmenenij-c4.png)](https://postimg.cc/RWwk7qWC)

*Рисунок 9 — Вход по ключу и копирование script31.*

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 2221 sae-1@127.0.0.1
scp -i "$env:USERPROFILE\.ssh\id_ed25519" -P 2221 sae-1@127.0.0.1:~/script31 .
```
Вход по ключу Ed25519 с парольной фразой успешен. 

## Часть 5. su, sudo, процессы и фоновый запуск

### Сравнение su и su -

[![su-c5.png](https://i.postimg.cc/y6TB85Bt/su-c5.png)](https://postimg.cc/Cdd9vcRs)

*Рисунок 10 — Окружение после su.*

[![su-c5.png](https://i.postimg.cc/MKPSyQnh/su-c5.png)](https://postimg.cc/7f2d4bMV)

*Рисунок 11 — Окружение после su -.*
| Параметр | su | su - |
|---|---|---|
| pwd | /home/sae-1 | /root |
| HOME | /root | /root |
| LOGNAME | sae-1 | root |
| USER | sae-1 | root |

Обе команды переключают пользователя, но su - формирует окружение входа root. Членство sae-1 в sudo подтверждено паспортом.

### Ограничение sudo для u1

[![sudoers.png](https://i.postimg.cc/TPmvMNCH/sudoers.png)](https://postimg.cc/068B7ngp)

*Рисунок 12 — Содержимое /etc/sudoers.d/u1.*

[![ghjdthrf-juhfybx-x5.png](https://i.postimg.cc/bw74THpn/ghjdthrf-juhfybx-x5.png)](https://postimg.cc/TKck2by2)

*Рисунок 13 — Проверка ограничений sudo.*
Смена пароля u2 успешна; прямой вызов passwd root и ls /root запрещены.

### Дерево процессов

[![ppid-pid-c5.png](https://i.postimg.cc/90QkMLYR/ppid-pid-c5.png)](https://postimg.cc/JDSxYcgM)

*Рисунок 14 — PID оболочки и дерево родителей.*

```text
systemd(1) → systemd(1328) → gnome-terminal-(2968) → bash(2975) → su(2978) → bash(2982)
```
PID текущей оболочки — 2982, непосредственный родитель — su с PID 2978. pstree(3605) является дочерним процессом оболочки. Это дерево локального терминала GNOME, не SSH-сессии. Теоретически SIGSTOP переводит процесс в состояние T, SIGCONT возобновляет выполнение.


[![script32.png](https://i.postimg.cc/28JtkFq9/script32.png)](https://postimg.cc/Vdqg4tWX)

*Рисунок 15 — Код script32.*

[![skript32-vyvod-c5.png](https://i.postimg.cc/MpV9WkJK/skript32-vyvod-c5.png)](https://postimg.cc/686r0mQD)

*Рисунок 16 — Фоновый запуск и содержимое журнала.*
Команда `./script32 &` запустила задание [1] с PID 3807. `jobs` показала Running, `echo $!` — 3807. Журнал содержит записи с интервалом две секунды и PPID 2982.

[![nohup-c5.png](https://i.postimg.cc/d09ny81r/nohup-c5.png)](https://postimg.cc/gwnv9L32)

*Рисунок 17 — Эксперимент с фоновым запуском и nohup.*
После bg и kill первый процесс завершён. Новый обычный фоновый процесс PID 4237 остался видимым после выхода из su и повторного входа. Затем запущен `nohup ./script32 > /dev/null 2>&1 &` (PID 4322). В журнале оба процесса продолжают запись: PPID 2982 и 4267 соответственно.

## Часть 6. Аудит безопасности в скрипте инвентаризации

Скрипт использует функции usage, check_tool, check_privileges, run_root, write_section, log_run. Данные собираются во временные файлы, затем объединяются в отчёт; trap EXIT удаляет временный каталог. По умолчанию результат записывается в PASSPORT/inventory.txt, журнал — PASSPORT/log/report.log.

### Исходный код script_passport_v3.sh

```bash
#!/bin/bash


REPORT="${1:-PASSPORT/inventory.txt}"
LOG="PASSPORT/log/report.log"
TMP_DIR=""

usage() {
    echo "Использование: $0 [имя_файла_отчёта]"
}

check_tool() {
    command -v "$1" >/dev/null 2>&1 || {
        echo "Не найдена команда: $1" >&2
        return 1
    }
}

check_privileges() {
    if [[ "$EUID" -eq 0 ]]; then
        SUDO=""
    elif id -nG "$USER" | grep -qw sudo && command -v sudo >/dev/null 2>&1; then
        sudo -v || exit 1
        SUDO="sudo"
    else
        echo "Запустите от root или пользователя с sudo." >&2
        exit 1
    fi
}

run_root() {
    if [[ "$EUID" -eq 0 ]]; then
        "$@"
    else
        sudo "$@"
    fi
}

write_section() {
    printf '\n========== %s ==========\n' "$1" >> "$REPORT"
    cat "$2" >> "$REPORT"
}

log_run() {
    echo "$(date '+%F %T') | format=v3 | report=$REPORT" >> "$LOG"
}

if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
    usage
    exit 0
fi
if [[ $# -gt 1 ]]; then
    usage
    exit 1
fi

check_privileges
for tool in date hostname whoami uname grep awk sort ps getent id find; do
    check_tool "$tool" || exit 1
done

mkdir -p "$(dirname "$REPORT")" PASSPORT/log || exit 1
TMP_DIR=$(mktemp -d) || exit 1
trap 'rm -rf "$TMP_DIR"' EXIT

{
    echo "=== SYSTEM ==="
    uname -a
    cat /etc/os-release 2>/dev/null
    echo "=== CPU ==="
    grep -m 1 -E 'model name|Hardware' /proc/cpuinfo 2>/dev/null
    echo "=== MEMORY ==="
    if command -v free >/dev/null 2>&1; then free -h; else echo "free не установлен"; fi
    echo "=== MAINBOARD / BIOS ==="
    if command -v dmidecode >/dev/null 2>&1; then
        run_root dmidecode -t baseboard -t bios 2>/dev/null
    else
        echo "dmidecode не установлен"
    fi
    echo "=== PCI ==="
    if command -v lspci >/dev/null 2>&1; then lspci -nn 2>/dev/null; else echo "lspci не установлен"; fi
} > "$TMP_DIR/system"

{
    echo "Паспорт компьютера"
    echo "Дата: $(date)"
    echo "Имя компьютера: $(hostname)"
    echo "Пользователь: $(whoami)"
} > "$REPORT"
write_section "SYSTEM INFORMATION" "$TMP_DIR/system"

{
    while IFS=: read -r name _ uid _ _ _ _; do
        if [[ "$uid" -eq 0 || "$uid" -ge 1000 ]]; then
            echo "Пользователь: $name | UID: $uid"
            echo "Группы: $(id -nG "$name" 2>/dev/null)"
            run_root chage -l "$name" 2>/dev/null | grep -E 'Last password change|Password expires' || true
            if command -v lastlog >/dev/null 2>&1; then
                run_root lastlog -u "$name" 2>/dev/null | tail -n 1
            fi
            echo
        fi
    done < <(getent passwd)
} > "$TMP_DIR/users"
write_section "ПОЛЬЗОВАТЕЛИ" "$TMP_DIR/users"

{
    if command -v sshd >/dev/null 2>&1; then
        run_root sshd -T 2>/dev/null |
            grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|logingracetime) '
    else
        echo "sshd не найден"
    fi
} > "$TMP_DIR/ssh"
write_section "ПАРАМЕТРЫ SSHD" "$TMP_DIR/ssh"

ps -eo pid,ppid,user,%mem,comm --sort=-%mem | head -n 6 > "$TMP_DIR/top"
write_section "ТОП-5 ПРОЦЕССОВ ПО ПАМЯТИ" "$TMP_DIR/top"

{
    echo "Пользователи с пустым полем пароля в /etc/shadow:"
    run_root awk -F: '$2 == "" {print $1}' /etc/shadow
    echo
    echo "Учётные записи с UID 0, кроме root:"
    getent passwd | awk -F: '$3 == 0 && $1 != "root" {print $1}'
} > "$TMP_DIR/suspicious"
write_section "ПОДОЗРИТЕЛЬНЫЕ УЧЁТНЫЕ ЗАПИСИ" "$TMP_DIR/suspicious"

{
    for dir in /usr/bin /usr/sbin; do
        echo "Каталог: $dir"
        run_root find "$dir" -type f -perm -4000 -print 2>/dev/null
    done
} > "$TMP_DIR/suid"
write_section "ФАЙЛЫ С SUID" "$TMP_DIR/suid"

log_run
echo "Готово. Отчёт: $REPORT"
echo "Журнал: $LOG"
```
### Сгенерированный паспорт компьютера

```text
Паспорт компьютера
Дата: Mon Dec 14 01:54:41 AM MSK 2026
Имя компьютера: Host
Пользователь: sae-1

========== SYSTEM INFORMATION ==========
=== SYSTEM ===
Linux Host 6.12.118+deb13-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.118-1 (2026-11-20) x86_64 GNU/Linux
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.8
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
=== CPU ===
model name	: AMD Ryzen 7 8845HS w/ Radeon 780M Graphics
=== MEMORY ===
               total        used        free      shared  buff/cache   available
Mem:           1.9Gi       1.0Gi       239Mi        10Mi       901Mi       972Mi
Swap:          1.1Gi          0B       1.1Gi
=== MAINBOARD / BIOS ===
dmidecode не установлен
=== PCI ===
00:00.0 Host bridge [0600]: Intel Corporation 440FX - 82441FX PMC [Natoma] [8086:1237] (rev 02)
00:01.0 ISA bridge [0601]: Intel Corporation 82371SB PIIX3 ISA [Natoma/Triton II] [8086:7000]
00:01.1 IDE interface [0101]: Intel Corporation 82371AB/EB/MB PIIX4 IDE [8086:7111] (rev 01)
00:02.0 VGA compatible controller [0300]: VMware SVGA II Adapter [15ad:0405]
00:03.0 Ethernet controller [0200]: Intel Corporation 82540EM Gigabit Ethernet Controller [8086:100e] (rev 02)
00:04.0 System peripheral [0880]: InnoTek Systemberatung GmbH VirtualBox Guest Service [80ee:cafe]
00:05.0 Multimedia audio controller [0401]: Intel Corporation 82801AA AC'97 Audio Controller [8086:2415] (rev 01)
00:06.0 USB controller [0c03]: Apple Inc. KeyLargo/Intrepid USB [106b:003f]
00:07.0 Bridge [0680]: Intel Corporation 82371AB/EB/MB PIIX4 ACPI [8086:7113] (rev 08)
00:0b.0 USB controller [0c03]: Intel Corporation 82801FB/FBM/FR/FW/FRW (ICH6 Family) USB2 EHCI Controller [8086:265c]
00:0d.0 SATA controller [0106]: Intel Corporation 82801HM/HEM (ICH8M/ICH8M-E) SATA Controller [AHCI mode] [8086:2829] (rev 02)

========== ПОЛЬЗОВАТЕЛИ ==========
Пользователь: root | UID: 0
Группы: root
Last password change					: Dec 13, 2026
Password expires					: never

Пользователь: nobody | UID: 65534
Группы: nogroup
Last password change					: Nov 25, 2026
Password expires					: never

Пользователь: vboxuser | UID: 1000
Группы: vboxuser sudo users
Last password change					: Nov 25, 2026
Password expires					: never

Пользователь: sae-1 | UID: 1001
Группы: sae-1 sudo users
Last password change					: Nov 26, 2026
Password expires					: never

Пользователь: u1 | UID: 1002
Группы: u1 users project
Last password change					: Dec 13, 2026
Password expires					: never

Пользователь: u2 | UID: 1003
Группы: u2 users project
Last password change					: Dec 13, 2026
Password expires					: never

Пользователь: u3 | UID: 1004
Группы: u3 users
Last password change					: Dec 04, 2026
Password expires					: never

Пользователь: u4 | UID: 1005
Группы: u4 users sec2read
Last password change					: Dec 04, 2026
Password expires					: never

Пользователь: u5 | UID: 1006
Группы: u5 users sec2read
Last password change					: Dec 04, 2026
Password expires					: never


========== ПАРАМЕТРЫ SSHD ==========
sshd не найден

========== ТОП-5 ПРОЦЕССОВ ПО ПАМЯТИ ==========
    PID    PPID USER     %MEM COMMAND
   1499    1328 vboxuser 15.2 gnome-shell
   1606    1464 vboxuser 10.6 gnome-software
   1961    1499 vboxuser  6.2 mutter-x11-fram
   1932    1328 vboxuser  3.7 gsd-xsettings
   1590    1464 vboxuser  3.5 evolution-alarm

========== ПОДОЗРИТЕЛЬНЫЕ УЧЁТНЫЕ ЗАПИСИ ==========
Пользователи с пустым полем пароля в /etc/shadow:

Учётные записи с UID 0, кроме root:

========== ФАЙЛЫ С SUID ==========
Каталог: /usr/bin
/usr/bin/su
/usr/bin/chfn
/usr/bin/chsh
/usr/bin/umount
/usr/bin/newgrp
/usr/bin/fusermount3
/usr/bin/pkexec
/usr/bin/gpasswd
/usr/bin/ntfs-3g
/usr/bin/sudo
/usr/bin/mount
/usr/bin/passwd
Каталог: /usr/sbin
/usr/sbin/pppd
```
### Анализ результатов и журнала

Паспорт содержит сведения о системе, пользователях, пяти процессах с максимальным потреблением памяти, подозрительных учётных записях и SUID-файлах.

Формат строки журнала по исходному коду: `YYYY-MM-DD HH:MM:SS | format=v3 | report=путь`.

## Ответы на контрольные вопросы

**1. Зачем парольная фраза SSH-ключа?** Она шифрует закрытый ключ на диске и затрудняет его использование при краже файла. Она не передаётся серверу как пароль учётной записи.

**2. Зачем проверять отпечаток сервера?** Он позволяет удостовериться в подлинности сервера. Принятый ключ сохраняется в known_hosts. При изменении ключа клиент предупреждает о возможной подмене; необходимо независимо проверить новый отпечаток.

**3. Одинаковые пароли и shadow.** Обычно сравнение хешей не выявляет одинаковые пароли, поскольку используются разные случайные соли.

**4. Таблица атрибутов.**

| Атрибут | Название | Для файла | Для каталога |
|---|---|---|---|
| r | read | Чтение содержимого | Список имён |
| w | write | Изменение содержимого | Создание, удаление и переименование записей совместно с x |
| x | execute | Запуск | Проход и обращение по имени |
| suid | set user ID | Эффективный UID владельца при запуске | Обычно не действует в Linux |
| sgid | set group ID | Эффективный GID файла при запуске | Наследование группы новыми объектами |
| sticky bit | sticky | Обычно не действует | Ограничение удаления и переименования |

**5. Удаление файла.** Удаляется запись каталога, поэтому нужны w и x на каталог. Sticky bit разрешает удалять запись владельцу файла, владельцу каталога или привилегированному пользователю.

**6. ACL.** Для выдачи прав конкретному пользователю на файл: `setfacl -m u:u1:rwx file.txt`. Для sec2 можно использовать владельца u1 и отдельные ACL для u4/u5:

```bash
setfacl -m u::rwx,u:u4:r-x,u:u5:r-x,g::---,o::--- /DATA/sec2
setfacl -d -m u::rwx,u:u4:r-x,u:u5:r-x,g::---,o::--- /DATA/sec2
```
Для уже существующих обычных файлов следует отдельно обеспечить u4/u5 право r, а u1 — rw; права прохода нужны для всех родительских каталогов. ACL mask ограничивает эффективные права именованных пользователей.

**7. su, su - и sudo.** su меняет пользователя, сохраняя часть окружения; su - создаёт окружение полноценного входа; sudo запускает разрешённую команду от другого пользователя. sudo позволяет не распространять пароль root, ограничивать полномочия и вести журнал.

**8. Обход sudo.** Попытка обхода не зафиксирована. Прямые запрещённые команды отклонены. Шаблоны в sudoers опасны, поскольку могут совпадать с непредусмотренными аргументами; безопаснее строго ограничивать допустимые операции и проверять аргументы.

**9. SIGTERM и SIGKILL.** SIGTERM можно перехватить для корректного завершения; SIGKILL нельзя перехватить или игнорировать.

**10. Фоновые процессы и nohup.** При закрытии SSH-сессии фоновый процесс может получить SIGHUP и завершиться. nohup игнорирует SIGHUP, но не гарантирует сохранение при иных механизмах завершения сессии. После завершения родителя процесс может получить нового родителя (PID 1 или subreaper).
**11. Зомби.** Завершившийся процесс, статус которого ещё не забрал родитель. kill -9 не устраняет зомби, поскольку он уже завершён; необходимо получение статуса родителем или его переподчинение.

**12. sshd -T и grep.** sshd -T показывает эффективные настройки с учётом значений по умолчанию и включаемых файлов; grep показывает текст конкретного файла, включая возможные комментарии. Например, если Port не задан явно, sshd -T обычно покажет port 22.

**13. SUID root.** Программа может выполняться с эффективным UID 0. Ошибка или чрезмерные возможности программы создают риск несанкционированного доступа к системе. Не следует оставлять универсальный редактор с такими полномочиями.

## Вывод

В ходе работы получены практические результаты по созданию учётных записей, настройке групп и прав, SSH-подключению и SCP, ограничению sudo, анализу дерева процессов и фоновому запуску. Подготовлен скрипт инвентаризации v3 и получен паспорт системы.
