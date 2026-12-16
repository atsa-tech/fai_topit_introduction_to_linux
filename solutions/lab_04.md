# Практическая работа № 4

## Подсистема хранения Linux: диски, файловые системы, LVM


## Часть 1. Подключение диска и монтирование

Подключён дополнительный диск `/dev/sdb` объёмом 2 ГиБ. Размер сектора — 512 байт, количество 512-байтовых секторов — 4 194 304. На диске создана таблица GPT и раздел `/dev/sdb1` объёмом 1 ГиБ. На разделе создана ext4, смонтированная в `/mnt/disk1`. Для проверки записан файл `test.txt` с содержимым файла `/etc/hostname`.

[![01.webp](https://i.postimg.cc/HkT3pCfs/01.webp)](https://postimg.cc/2VXnwgkP)

*Рисунок 1 — Определение устройств, монтирование и свободное место.*

## Часть 2. Параметры файловой системы

Корневая файловая система находится на `/dev/sda1`. Получены параметры ext4:

[![02.webp](https://i.postimg.cc/QMyqkKCn/02.webp)](https://postimg.cc/cKfYdHQQ)

*Рисунок 2 — Параметры корневой ext4.*

[![03.webp](https://i.postimg.cc/KjXrCXnd/03.webp)](https://postimg.cc/N94HrzC4)

*Рисунок 3 — Сведения о блоках, inode и свободном месте.*

Размер блока ext4 составляет 4096 байт, то есть восемь секторов по 512 байт. Резерв блоков на дополнительной файловой системе уменьшен с 5% до 1%. При этом количество зарезервированных блоков уменьшилось с 13 107 до 2 621.

[![04.webp](https://i.postimg.cc/Qx3Jb3NZ/04.webp)](https://postimg.cc/Hj6MYF76)

*Рисунок 4 — Изменение доли резервируемых блоков.*

[![05.webp](https://i.postimg.cc/xT3yp4qz/05.webp)](https://postimg.cc/gnrZn4Vz)

*Рисунок 5 — Подтверждение нового значения резерва.*

## Часть 3. Расширение раздела и файловой системы

Исходный раздел занимал 1 ГиБ и начинался с сектора 2048.

[![06.webp](https://i.postimg.cc/HkW0q97q/06.webp)](https://postimg.cc/SJ5z88dd)

*Рисунок 6 — Исходная таблица GPT.*

После размонтирования раздел пересоздан с прежним начальным сектором до конца диска, сигнатура ext4 сохранена. Затем выполнены проверка файловой системы и её расширение.

[![07.webp](https://i.postimg.cc/W4hG3p8Q/07.webp)](https://postimg.cc/67x2bXD0)

*Рисунок 7 — Проверка ext4 и расширение файловой системы.*

[![08.webp](https://i.postimg.cc/C18bGvWz/08.webp)](https://postimg.cc/9RW4VBXh)

*Рисунок 8 — Размер после расширения и проверка содержимого файла.*

Файловая система увеличена до 523 776 блоков по 4096 байт. Раздел занимает практически весь диск, файл `test.txt` сохранился.

## Часть 4. Логические тома LVM

Подключены семь дополнительных дисков по 2 ГиБ. На каждом создан GPT-раздел для LVM, инициализированы физические тома (PV).

[![09.webp](https://i.postimg.cc/3NHmnXhJ/09.webp)](https://postimg.cc/0MczNJrL)

*Рисунок 9 — Дополнительные диски виртуальной машины.*

Команды создания групп и логических томов (имена устройств на этапе первоначальной настройки):

```bash
sudo pvcreate /dev/sd{c,d,e,f,g,h,i}1
sudo vgcreate gr01 /dev/sdc1 /dev/sdd1
sudo vgcreate gr02 /dev/sde1 /dev/sdf1
sudo vgcreate gr03 /dev/sdg1 /dev/sdh1
sudo lvcreate -L 3G -n lv_linear gr01
sudo lvcreate -l 100%FREE -i 2 -I 64 -n lv_stripe gr02
sudo lvcreate --type raid1 -m 1 -L 1G -n lv_mirror gr03
```

На логических томах созданы файловые системы ext4. Размер физического экстента — 4 МиБ, размер полосы чередования — 64 КиБ.

| Группа | Том | Тип | Исходный размер | Монтирование |
|---|---|---|---|---|
| gr01 | lv_linear | linear | 3 ГиБ | /mnt/vol1 |
| gr02 | lv_stripe | striped | 3,99 ГиБ | /mnt/vol2 |
| gr03 | lv_mirror | raid1 | 1 ГиБ | /mnt/vol3 |

[![10.webp](https://i.postimg.cc/nhwm6bx0/10.webp)](https://postimg.cc/3kmWvqdv)

*Рисунок 10 — Физические и логические тома, синхронизация зеркала.*

[![11.webp](https://i.postimg.cc/pdhjvGXP/11.webp)](https://postimg.cc/XZWqcgCP)

*Рисунок 11 — Размер экстента и типы отображения томов.*

[![12.webp](https://i.postimg.cc/Lsc18tnh/12.webp)](https://postimg.cc/QBqt6Wgr)

*Рисунок 12 — Смонтированные файловые системы до расширения.*

Для расширения линейного тома использован дополнительный PV:

```bash
sudo vgextend gr01 /dev/sdi1
sudo lvextend -r -L +1G /dev/gr01/lv_linear
```

Том увеличен до 4 ГиБ без размонтирования, файловая система расширена одновременно.

[![13.webp](https://i.postimg.cc/k4Wt62bh/13.webp)](https://postimg.cc/cg4JP4TQ)

*Рисунок 13 — Состояние LVM и файловых систем после расширения.*

[![14.webp](https://i.postimg.cc/3RjdrzsX/14.webp)](https://postimg.cc/9RMWJgF0)

*Рисунок 14 — Итоговая структура блочных устройств.*

## Часть 5. Автоматическое монтирование

В `/etc/fstab` добавлены записи для трёх логических томов с использованием стабильных имён `/dev/mapper` и опции `nofail`. Она позволяет системе продолжить загрузку при недоступности дополнительного тома.

[![15.webp](https://i.postimg.cc/1RHfkhcg/15.webp)](https://postimg.cc/Z0WbNQQZ)

*Рисунок 15 — Конфигурация fstab и смонтированные тома.*

## Часть 6. Отказоустойчивость и снапшоты

### Сценарий А. Восстановление RAID1

На зеркальном томе создан контрольный файл. До отключения диска зеркало было полностью синхронизировано.

[![16.webp](https://i.postimg.cc/4dGx0BY5/16.webp)](https://postimg.cc/nsdxjKYj)

*Рисунок 16 — Контрольный файл и исходное состояние RAID1.*

После отключения одного диска зеркала и подключения нового диска система загрузилась благодаря `nofail`. Диагностика выявила отсутствующий PV и недоступность зеркального тома при автоматическом монтировании.

[![17.webp](https://i.postimg.cc/qqMMJqXh/17.webp)](https://postimg.cc/Vrpc4Yhm)

*Рисунок 17 — Диагностика отсутствующего физического тома.*

[![18.webp](https://i.postimg.cc/kG1MBCf8/18.webp)](https://postimg.cc/tn6GMK0C)

*Рисунок 18 — Сообщения системного журнала при отказе диска.*

Зеркальный том активирован в деградированном режиме:

```bash
sudo lvchange --activate y --activationmode degraded gr03/lv_mirror
```

Затем файловая система смонтирована только для чтения. Контрольный файл успешно прочитан.

[![19.webp](https://i.postimg.cc/BZMnh54t/19.webp)](https://postimg.cc/WtqVzkDP)

*Рисунок 19 — Доступность данных на оставшемся диске.*

Новый физический том `/dev/sdg1` включён в группу `gr03`. Исправная копия находится на `/dev/sdh1`. Перед восстановлением новый PV полностью свободен.

[![20.webp](https://i.postimg.cc/J404SyzY/20.webp)](https://postimg.cc/w7KpmjJD)

*Рисунок 20 — Состояние группы перед восстановлением.*

[![21.webp](https://i.postimg.cc/9f5m4JY2/21.webp)](https://postimg.cc/TK0MFjsN)

*Рисунок 21 — Замена отсутствующей копии и синхронизация 100%.*

[![](https://i.postimg.cc/XqZczjGj/22.webp)](https://postimg.cc/wRpmtdQZ)

*Рисунок 22 — Удаление записи об отсутствующем PV и итоговая проверка.*

Результат: обе копии зеркала синхронизированы на 100%, группа `gr03` содержит два исправных PV, контрольный файл `RAID1 recovery test` доступен. Избыточность восстановлена без потери контрольных данных.

### Сценарий Б. Снапшот активно изменяемых данных

В первой консоли запущена запись времени каждые три секунды:

```bash
sudo bash -c 'while true; do date >> /mnt/vol1/live.txt; sleep 3; done'
```

Во второй консоли создан снапшот исходного линейного тома размером 1 ГиБ.

[![23.png](https://i.postimg.cc/jj4bDKjc/23.png)](https://postimg.cc/GBtNfWGT)

*Рисунок 23 — Создание снапшота snap1.*

Снапшот смонтирован только для чтения:

```bash
sudo mkdir -p /mnt/snap
sudo mount -o ro,noload /dev/gr01/snap1 /mnt/snap
```

После остановки записи выполнено сравнение файлов.

[![24.webp](https://i.postimg.cc/2SddJX6L/24.webp)](https://postimg.cc/LJXZgDjm)

*Рисунок 24 — Сравнение оригинала и снапшота.*

В исходном файле 139 строк, в снапшоте — 76. Разница составляет 63 строки. Снапшот сохранил состояние файла на момент создания, а исходный том продолжал принимать изменения.

[![25.webp](https://i.postimg.cc/ZRQ63G7k/25.webp)](https://postimg.cc/2b4qNKNT)

*Рисунок 25 — Удаление снапшота и освобождение пространства.*

После удаления снапшота в `gr01` снова доступно около 1,99 ГиБ. Все три основных тома сохранены.

## Часть 7. Скрипт инвентаризации v4

Скрипт версии 3 расширен пятью разделами: диски, разделы, файловые системы, точки монтирования и LVM. Сохранены сбор сведений о системе и безопасности, формирование отчёта и логирование. Добавлены временный каталог, обработчики завершения и очистка временных файлов.

Для сбора используются `lsblk`, `blockdev`, `blkid`, `df`, `findmnt`, `pvs`, `vgs`, `lvs`. По умолчанию результат сохраняется в `PASSPORT/inventory.txt`, а журнал — в `PASSPORT/log/report.log`. Имя отчёта можно передать аргументом.

```bash
chmod +x script_passport_v4.sh
sudo ./script_passport_v4.sh
```

Полученные отчёты содержат девять физических дисков, сведения о разделах GPT и DOS, смонтированных ext4 и трёх группах LVM. В журнале зафиксированы три запуска формата v4. Исходные результаты приложены без изменений.

### Скрипт script_passport_v4

``` bash
#!/bin/bash

export LC_ALL=C

REPORT="${1:-PASSPORT/inventory.txt}"
LOG="PASSPORT/log/report.log"
TMP_DIR=""

die() {
    echo "$*" >&2
    exit 1
}

cleanup() {
    [[ -z "$TMP_DIR" ]] || rm -rf -- "$TMP_DIR"
}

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
    echo "$(date '+%F %T') | format=v4 | report=$REPORT" >> "$LOG"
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
for tool in date hostname whoami uname grep awk sort ps getent id find lsblk blockdev blkid df findmnt; do
    check_tool "$tool" || exit 1
done

mkdir -p "$(dirname "$REPORT")" PASSPORT/log || exit 1
TMP_DIR=$(mktemp -d) || die "Не удалось создать временный каталог"
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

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

{
    if command -v sshd >/dev/null 2>&1; then
        run_root sshd -T 2>/dev/null |
            grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|logingracetime) '
    else
        echo "sshd не найден"
    fi
} > "$TMP_DIR/ssh"

ps -eo pid,ppid,user,%mem,comm --sort=-%mem | head -n 6 > "$TMP_DIR/top"

{
    echo "Пользователи с пустым полем пароля в /etc/shadow:"
    run_root awk -F: '$2 == "" {print $1}' /etc/shadow
    echo
    echo "Учётные записи с UID 0, кроме root:"
    getent passwd | awk -F: '$3 == 0 && $1 != "root" {print $1}'
} > "$TMP_DIR/suspicious"

{
    for dir in /usr/bin /usr/sbin; do
        echo "Каталог: $dir"
        run_root find "$dir" -type f -perm -4000 -print 2>/dev/null
    done
} > "$TMP_DIR/suid"


{
    printf 'DEVICE | SIZE | SECTOR_BYTES | SECTORS_512 | MODEL\n'
    while read -r dev size type model; do
        [[ "$type" == disk ]] || continue
        sector=$(run_root blockdev --getss "$dev" 2>/dev/null)
        sectors=$(run_root blockdev --getsz "$dev" 2>/dev/null)
        printf '%s | %s | %s | %s | %s\n' "$dev" "$size" "${sector:-—}" "${sectors:-—}" "${model:-—}"
    done < <(lsblk -dnp -e7 -o NAME,SIZE,TYPE,MODEL)
} > "$TMP_DIR/disks"

{
    echo 'DEVICE | PARENT | SIZE | PTTYPE | PARTUUID'
    while read -r dev parent size type; do
        case "$type" in
            part)
                pt=$(lsblk -dn -o PTTYPE "/dev/$parent" 2>/dev/null)
                uuid=$(run_root blkid -s PARTUUID -o value "$dev" 2>/dev/null)
                printf '%s | %s | %s | %s | %s\n' "$dev" "$parent" "$size" "${pt:-—}" "${uuid:-—}"
                ;;
            disk)
                if ! lsblk -nr -o TYPE "$dev" | grep -qx part; then
                    printf '%s | — | %s | — | —\n' "$dev" "$size"
                fi
                ;;
        esac
    done < <(lsblk -nrpo NAME,PKNAME,SIZE,TYPE -e7 | awk 'NF==3 {print $1,"—",$2,$3;next} {sub("^/dev/","",$2);print}')
} > "$TMP_DIR/partitions"

{
    echo 'DEVICE | TYPE | UUID | LABEL | SIZE | USED | USE%'
    while read -r dev kind; do
        fs=$(run_root blkid -s TYPE -o value "$dev" 2>/dev/null)
        case "$fs" in LVM2_member|linux_raid_member|crypto_LUKS) fs="";; esac
        uuid=""; label=""; stats=""
        if [[ -n "$fs" ]]; then
            uuid=$(run_root blkid -s UUID -o value "$dev" 2>/dev/null)
            label=$(run_root blkid -s LABEL -o value "$dev" 2>/dev/null)
            target=$(findmnt -rn -S "$dev" -o TARGET | head -n 1)
            if [[ -n "$target" ]]; then
                stats=$(df -h --output=size,used,pcent "$target" 2>/dev/null | awk '$3 ~ /%$/ {print $1 " | " $2 " | " $3}')
            fi
        fi
        printf '%s | %s | %s | %s | %s\n' "$dev" "${fs:-—}" "${uuid:-—}" "${label:-—}" "${stats:-— | — | —}"
    done < <(lsblk -nrpo NAME,TYPE -e7 | sort -u)
} > "$TMP_DIR/filesystems"

{
    findmnt -rn -o SOURCE,TARGET,FSTYPE,OPTIONS | awk '$1 ~ /^\/dev\//'
    echo 'Записи fstab без монтирования:'
    while read -r source target fstype rest; do
        [[ -z "$source" || "$source" == \#* || "$fstype" == swap ]] && continue
        if ! findmnt -rn --mountpoint "$target" --source "$source" >/dev/null 2>&1; then
            printf '%s | %s | %s\n' "$source" "$target" "$fstype"
        fi
    done < /etc/fstab
} > "$TMP_DIR/mounts"

{
    if command -v pvs >/dev/null && command -v vgs >/dev/null && command -v lvs >/dev/null &&
       run_root pvs --noheadings -o pv_name > "$TMP_DIR/pvcheck" 2>/dev/null && grep -q '[^[:space:]]' "$TMP_DIR/pvcheck"; then
        run_root pvs --separator ' | ' -o pv_name,vg_name,pv_size,pv_free
        run_root vgs --separator ' | ' -o vg_name,pv_count,lv_count,vg_size,vg_free
        run_root lvs -a --separator ' | ' -o lv_name,vg_name,lv_size,lv_attr,segtype,devices
    else
        echo 'LVM не используется'
    fi
} > "$TMP_DIR/lvm"

{
    echo "Паспорт компьютера"
    echo "Дата: $(date)"
    echo "Имя компьютера: $(hostname)"
    echo "Пользователь: $(whoami)"
} > "$REPORT"


write_section "SYSTEM INFORMATION" "$TMP_DIR/system"
write_section "ПОЛЬЗОВАТЕЛИ" "$TMP_DIR/users"
write_section "ПАРАМЕТРЫ SSHD" "$TMP_DIR/ssh"
write_section "ТОП-5 ПРОЦЕССОВ ПО ПАМЯТИ" "$TMP_DIR/top"
write_section "ПОДОЗРИТЕЛЬНЫЕ УЧЁТНЫЕ ЗАПИСИ" "$TMP_DIR/suspicious"
write_section "ФАЙЛЫ С SUID" "$TMP_DIR/suid"
write_section "Диски" "$TMP_DIR/disks"
write_section "Разделы" "$TMP_DIR/partitions"
write_section "Файловые системы" "$TMP_DIR/filesystems"
write_section "Точки монтирования" "$TMP_DIR/mounts"
write_section "LVM" "$TMP_DIR/lvm"
log_run
echo "Готово. Отчёт: $REPORT"
echo "Журнал: $LOG"
```

## Ответы на вопросы

### 1. Что такое inode?

Inode — структура метаданных объекта файловой системы. В ext4 она содержит тип и права доступа, UID/GID владельца, размер, временные метки, число жёстких ссылок, флаги и сведения о размещении данных (например, дерево экстентов). Имя файла хранится в записи каталога, а не в inode.

### 2. Чем блок отличается от сектора?

Сектор — единица адресации блочного устройства. Блок — единица размещения данных файловой системы. В работе сектор равен 512 байтам, блок ext4 — 4096 байтам.

### 3. Как увеличен раздел?

Файловая система размонтирована, раздел пересоздан в fdisk с прежним начальным сектором и новым концом. Сигнатура сохранена. Затем e2fsck проверил ext4, а resize2fs расширил её. Сначала увеличивается контейнер, затем расположенная в нём файловая система.

### 4. Почему UUID или имя LVM предпочтительнее /dev/sdX?

Буквы дисков зависят от порядка обнаружения и могут изменяться. UUID и имена LVM устойчивее к таким изменениям. nofail позволяет загрузиться при недоступности дополнительной файловой системы.

### 5. Типы логических томов и отказ диска

Линейный том последовательно размещает экстенты на PV; при потере одного PV часть данных недоступна, целостность ФС не гарантируется. Чередующийся том распределяет полосы данных по дискам, повышая параллелизм; отказ одного диска нарушает доступность тома. RAID1 хранит одинаковые копии и при отказе одного диска может работать на оставшемся.

### 6. Можно ли расширить striped одним диском?

Для сохранения двухполосного чередования нужны свободные экстенты на двух подходящих PV. Если исходные PV заполнены, одного нового PV недостаточно для обычного расширения с прежней схемой. Нужен второй PV или освобождение подходящего пространства. Линейное добавление сегмента изменит схему размещения.

### 7. Почему LVM расширяется без размонтирования?

LVM позволяет увеличить доступное блочное пространство активного тома, а ext4 поддерживает увеличение в смонтированном состоянии. lvextend -r объединяет эти операции. При пересоздании раздела безопаснее размонтировать ФС, поскольку меняется таблица разделов и требуется исключить обращения к устройству.

### 8. Почему снапшоту хватило 1 ГиБ?

Классический LVM-снапшот использует copy-on-write: при изменении исходного блока сохраняется его прежнее содержимое. Не требуется сразу копировать весь исходный том. При заполнении пространства классический снапшот становится недействительным; необходимо контролировать Data%.

### 9. Отличались ли файлы?

Да. В оригинале 139 строк, в снапшоте 76. Последующие 63 строки появились после создания снимка.

### 10. Почему RAID1 не заменяет резервное копирование?

Зеркало защищает от отказа диска, но изменения, удаление файлов и логические повреждения могут распространяться на обе копии. Резервная копия должна быть независимой и позволять восстановить более раннее состояние.

### 11. Как скрипт определяет отсутствие LVM и проверяет права?

Проверяется доступность pvs, vgs, lvs и наличие непустого списка PV. При отсутствии данных предусмотрено сообщение «LVM не используется». Скрипт допускает root или пользователя с доступом к sudo; пользователь без необходимых привилегий получает сообщение и завершение работы. Наличие ветки подтверждается исходным кодом.

### 12. Чем LVM отличается от mdadm?

LVM управляет логическими томами, группами, изменением размеров и снапшотами, а также поддерживает RAID-тома. mdadm управляет программными RAID-массивами Linux. Их можно сочетать: RAID обеспечивает избыточность блочного устройства, LVM поверх него — гибкое распределение пространства.

## Вывод

В ходе работы освоены разметка GPT, ext4, управление резервом блоков, расширение раздела и файловой системы с сохранением данных. Созданы линейный, чередующийся и зеркальный логические тома, настроено их монтирование. На практике подтверждены доступность данных при отказе диска RAID1, восстановление избыточности и сохранение состояния активно изменяемого файла в снапшоте. Скрипт инвентаризации расширен сведениями о дисковой подсистеме; сформированы отчёты и журнал запусков версии v4.
