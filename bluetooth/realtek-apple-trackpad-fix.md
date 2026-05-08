# CachyOS Bluetooth Fix: Realtek + Apple Magic Trackpad 2
**Обновлено: 2026-05-09 | Ядро: 7.0.3-1-cachyos | BlueZ: 5.86**

---

## Железо

| Компонент | Значение |
|-----------|----------|
| Адаптер | Realtek RTL8761BU |
| USB ID | `0bda:a728` |
| USB путь | `3-12.1.4` (через хаб `214b:7260`) |
| Устройство | Apple Magic Trackpad 2 (BT HID v3.11) |
| BT адрес трекпада | `18:7E:B9:68:12:5E` |
| HID_ID | `0005:0000004C:00000265` |
| ОС | CachyOS (Arch-based), ядро linux-cachyos |

---

## Симптомы

- После загрузки трекпад подключается и через ~22 секунды отваливается, цикл повторяется
- Помогает только физический реплаг USB донгла
- Трекпад переподключается циклично: `.0007 → .0008 → .0009 → ...`
- Для первого подключения трекпад нужно разбудить нажатием (нормальное поведение
  BR/EDR HID на Linux — в отличие от macOS/Windows, BlueZ не умеет будить
  BR/EDR устройства без физического взаимодействия)

---

## Корневые причины

### Причина 1 — BlueZ battery plugin: бесконечный polling батареи (главная)
BlueZ 5.86 battery plugin в бесконечной петле запрашивает Report ID 0x90
(батарея) через HID Control канал (`GET_REPORT 0x41 0x90`). Трекпад отвечает,
но BlueZ не принимает ответ как валидный и сразу шлёт запрос снова. Каждый
запрос вырывает трекпад из Sniff-режима. Через ~22 секунды трекпад исчерпывает
терпение и рвёт соединение. UPower показывает батарею как 0%/unknown/epoch —
следствие того же бага.

Диагностика через btmon: сотни повторений `41 90` → `a1 90 00 50` → `41 90`
в секунду, перемежающихся с `Mode Change: Sniff` и `Exit Sniff Mode`.

### Причина 2 — Autosuspend на USB донгле и хабах
USB хабы `214b:7260` уходили в suspend вместе с донглом.

### Причина 3 — HID autosuspend трекпада
Трекпад уходил в HID suspend, из которого RTL8761BU не мог его корректно
разбудить.

### Причина 4 — FastConnectable в main.conf
`FastConnectable = true` вызывал лишние HCI команды при инициализации,
дестабилизируя соединение.

---

## Решение

### Файл 1: `/etc/systemd/system/bluetooth.service.d/noplugin-battery.conf`
```ini
[Service]
ExecStart=
ExecStart=/usr/lib/bluetooth/bluetoothd --noplugin=battery
```
Отключает battery plugin bluetoothd — устраняет polling loop и циклические
отвалы трекпада. Побочный эффект: UPower не видит заряд трекпада (он и так
показывал 0%/unknown из-за того же бага, потери нет).

### Файл 2: `/etc/modprobe.d/btrtl.conf`
options btusb enable_autosuspend=0

### Файл 3: `/etc/bluetooth/main.conf` (секция [General])
```ini
[General]
ControllerMode = dual
Privacy = device
JustWorksRepairing = always
DiscoverableTimeout = 0
AlwaysPairable = true
```
`FastConnectable` и `Class` — удалены (вызывали проблемы при инициализации).

### Файл 4: `/etc/udev/rules.d/50-bluetooth-realtek.rules`
Realtek Bluetooth донгл — отключить autosuspend
ACTION=="add", SUBSYSTEM=="usb", DRIVER=="usb", 
ATTRS{idVendor}=="0bda", ATTRS{idProduct}=="a728", 
ATTR{power/control}="on", ATTR{power/autosuspend}="-1"
USB хабы 214b:7260 — не давать засыпать
ACTION=="add", SUBSYSTEM=="usb", 
ATTRS{idVendor}=="214b", ATTRS{idProduct}=="7260", 
ATTR{power/control}="on", ATTR{power/autosuspend}="-1"

### Файл 5: `/etc/udev/rules.d/51-bluetooth-hid-apple.rules`
Apple Magic Trackpad 2 — отключить HID autosuspend
ACTION=="add", SUBSYSTEM=="hid", 
ENV{HID_ID}=="0005:0000004C:00000265", 
ATTR{power/control}="on"

---

## Применение изменений

```bash
sudo systemctl daemon-reload
sudo udevadm control --reload-rules
sudo udevadm trigger
sudo systemctl restart bluetooth
sudo reboot
```

---

## Проверка после перезагрузки

```bash
# 1. Один раз подключился — нет цикла
sudo dmesg | grep magicmouse
# Должна быть одна строка с .0007

# 2. battery plugin отключён
systemctl cat bluetooth | grep ExecStart
# Строки: пустая + с --noplugin=battery

# 3. USB autosuspend защищён
for dev in 3-12 3-12.1 3-12.1.4; do
  echo "=== $dev ==="
  cat /sys/bus/usb/devices/$dev/power/control
  cat /sys/bus/usb/devices/$dev/power/autosuspend
done
# Всё: on / -1

# 4. HID защищён
find /sys/bus/hid/devices/ -name "*004C*" -exec sh -c \
  'echo "=== {} ==="; cat {}/power/control' \;
# on
```

---

## Диагностика при новом отвале

```bash
# Смотрим что происходит на BT уровне
sudo btmon 2>&1 | tee /tmp/btmon.log
# Подключаем трекпад, ждём 2-3 цикла, Ctrl+C

# Ищем в логе повторяющиеся GET_REPORT запросы
grep "41 90\|ACL Data TX" /tmp/btmon.log | head -20
# Если видим бесконечные 41 90 — снова проблема battery plugin

# Смотрим disconnect reason
grep -A3 "Disconnect Complete" /tmp/btmon.log
```

---

## Известные особенности

- `Failed to set default system config for hci0` в journalctl — безвредно
- `Touch jump detected` от kwin после переподключения — норма, исчезает через
  секунду
- Заряд трекпада не отображается в системе (UPower) — следствие отключения
  battery plugin, на работу не влияет
- После загрузки трекпад нужно разбудить нажатием — штатное поведение
  BR/EDR HID на Linux

---

## Если проблема вернулась после обновления BlueZ

1. Проверить btmon на наличие `41 90` polling loop
2. Если loop исчез — battery plugin починили, можно убрать `--noplugin=battery`
   и вернуть мониторинг батареи
3. Если loop есть — `--noplugin=battery` всё ещё нужен
