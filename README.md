# Работа с загрузчиком
    
Цель: научиться попадать в систему без пароля, устанавливать систему с LVM и переименовывать в VG

## Содержание

- [Подготовка](#подготовка)
- [Редактирование параметров GRUB](#редактирование-параметров-grub)
- [Вход в систему без пароля](#вход-в-систему-без-пароля)
- [Переименовывание VG](#переименовывание-vg)

## Подготовка

   Запускаем ВМ с установленной Ubuntu и подключаемся к терминалу средствами гипервизора

## Редактирование параметров GRUB

   Так как изначально меню загрузчика скрыто, чтобы попасть в него при загрузке, нужно отредактировать файл `/etc/default/grub`

   bash:
   ```
   nano /etc/default/grub
   ```
   В текстовом редакторе видим следующее

   ```
   GRUB_DEFAULT=0
   GRUB_TIMEOUT_STYLE=hidden
   GRUB_TIMEOUT=0
   GRUB_DISTRIBUTOR=`( . /etc/os-release; echo ${NAME:-Ubuntu} ) 2>/dev/null || echo Ubuntu`
   GRUB_CMDLINE_LINUX_DEFAULT=""
   GRUB_CMDLINE_LINUX=""
   ```
   Для включения меню GRUB нужно закомментировать строку `GRUB_TIMEOUT_STYLE=hidden`, которая делает его скрытым и изменить время его отображения `GRUB_TIMEOUT`:

   ```
   #GRUB_TIMEOUT_STYLE=hidden
   GRUB_TIMEOUT=10
   ```
   Сохраняем файл и обновляем конфигурацию командой `update-grub`

   ```
   Sourcing file `/etc/default/grub'
   Generating grub configuration file ...
   Found linux image: /boot/vmlinuz-6.8.0-155-generic
   Found initrd image: /boot/initrd.img-6.8.0-155-generic
   Warning: os-prober will not be executed to detect other bootable partitions.
   Systems on them will not be added to the GRUB boot configuration.
   Check GRUB_DISABLE_OS_PROBER documentation entry.
   Adding boot menu entry for UEFI Firmware Settings ...
   done
   ```
   
   Теперь при загрузке будет отображаться меню загрузчика
   
   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/01.png)

## Вход в систему без пароля

Попробуем разные способы попасть в систему без пароля:

1. Через меню recovery.

   В главном меню загрузчика GRUB выбираем `Advanced options for Ubuntu` и далее выбираем пункт меню, помеченный `recovery mode`

   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/02.png)

   Система продолжит загрузку, после чего откроется `Recovery menu`

   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/03.png)

   Здесь активируем пункт `Enable networking` - это перемонтирует файловую систему из режима **read only** в режим **read/write**. После этого выбираем `Drop to root shell prompt` и получаем доступ к коммандной строке под рутом (появится приглашение `Press Enter for maintenance`:

   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/05.png)

   Если ранее руту был задан пароль, то на этом шаге потребуется его ввести.

2. Через редактирование параметров загрузки

   После запуска системы в появившемся меню загрузчика GRUB выбираем нашу ОС и нажимаем `e` на клавиатуре

   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/01.png)

   Здесь ищем строку, которая начинается с `linux` и дописываем в конце `init=/bin/bash`

   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/07.png)

   После чего жмем `ctrl-x`

   Система загрузится и мы попадем в консоль под рутом. В этот момент рутовая ФС находится в режиме **read only**. Вывод команды `mount`:

   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/09.png)

   Перемонтируем ФС командой `mount -o remount,rw /`

   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/10.png)

   Убедимся, что все прошло успешко - команда `mount`:

   ![img.png](https://github.com/leaf013/OHW-1-7/blob/main/12.png)

   Теперь с системой можно полноценно работать.

## Переименовывание VG

   На системе, установленной с LVM, попробуем переименовать Volume Group. Для начала ознакомимся какие VG есть в системе:

   bash:
   ```
   vgs
   ```

   ```
   VG        #PV #LV #SN Attr   VSize  VFree
   ubuntu-vg   1   1   0 wz--n- <6.25g    0
   ```

   Чтобы переименовать VG используется команда `vgrename`

   bash:
   ```
   vgrename ubuntu-vg ubuntu24-vg
   ```
   Результат:
   ```
   Volume group "ubuntu-vg" successfully renamed to "ubuntu24-vg"
   ```
   Теперь необходимо поправить конфиг GRUB:

   bash:
   ```
   nano /boot/grub/grub.cfg
   ```

   В nano поиском через `ctrl-w` ищем все места, где указано старое имя vg и меняем на новое.
   >При поиске следует учитывать, что в файле конфига в имени группы один дефис меняется на два (ubuntu--vg вместо ubuntu-vg)

   Сохраняемся и перезагружаем систему. Смотрим результат командой `vgs`:

   ```
     VG          #PV #LV #SN Attr   VSize  VFree
   ubuntu24-vg   1   1   0 wz--n- <6.25g    0
   ```

   Мы успешно мереименовали Volume Group.


## Структура проекта
* `README.md` — документация проекта.
* `grub.log` — скрипт исполнения команд по редактированию GRUB
* `vg.log` — скрипт исполнения команд по изменению имени VG
