# CachyOS Bluetooth Fix: Realtek + Apple Magic Trackpad 2
**Обновлено: 2026-04-16 | Ядро: 6.19.x | BlueZ: 5.86**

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

## Симптомы которые были

- Трекпад подключается и через несколько секунд отваливается
- Помогает только физический реплаг USB донгла
- В dmesg: `Bluetooth: hci0: Opcode 0x0c03 failed: -110`
- Трекпад переподключается циклично: `.0009 → .000A → .000B`
- Редкие отвалы во время работы после долгого простоя

---

## Корневые причины (найдено диагностикой)

### Причина 1 — Мёртвые параметры в btrtl.conf
Параметры `enable_autosuspend` и `enable_wbs` были **удалены из модуля btrtl** в ядре 6.x, но продолжали лежать в конфиге. Ядро молча их игнорировало (`unknown parameter ignored`), autosuspend оставался включённым.

### Причина 2 — WirePlumber триггерил HCI Reset
WirePlumber при старте циклически перезапускал A2DP endpoints → bluetoothd слал `HCI_Reset` (opcode `0x0c03`) → RTL8761BU не успевал ответить за timeout → btusb делал USB reset → прошивка перезагружалась → трекпад отваливался.

Усугублялось параметром `FastConnectable = true` в main.conf — он заставлял bluetoothd слать дополнительные HCI команды при инициализации.

### Причина 3 — Autosuspend на USB хабах
Хабы `214b:7260` (два уровня) имели `autosuspend = 0` и `control = auto`. Уходя в suspend, они роняли донгл несмотря на то что сам донгл был защищён.

### Причина 4 — HID autosuspend трекпада
`/sys/bus/hid/devices/0005:004C:0265.XXXX/power/control = auto` — трекпад уходил в HID suspend, из которого RTL8761BU не умел его корректно будить.

---

## Решение

### Файл 1: `/etc/modprobe.d/btrtl.conf`
```
# btrtl параметры enable_autosuspend и enable_wbs удалены из ядра 6.x
# Управление autosuspend только через btusb и udev
options btusb enable_autosuspend=0
```

### Файл 2: `/etc/bluetooth/main.conf` (секция [General])
```ini
[General]
ControllerMode = dual
Privacy = device
JustWorksRepairing = always
DiscoverableTimeout = 0
AlwaysPairable = true
```
> ⚠️ `FastConnectable = true` удалён — вызывал лишние HCI команды при инициализации  
> ⚠️ `Class = 0x000100` удалён — вызывал `Failed to set default system config for hci0`

### Файл 3: `/etc/udev/rules.d/50-bluetooth-realtek.rules`
```
# Realtek Bluetooth донгл - отключить autosuspend
ACTION=="add", SUBSYSTEM=="usb", DRIVER=="usb", ATTRS{idVendor}=="0bda", ATTRS{idProduct}=="a728", ATTR{power/control}="on", ATTR{power/autosuspend}="-1"

# USB хабы 214b:7260 - не давать им засыпать (роняют донгл вместе с собой)
ACTION=="add", SUBSYSTEM=="usb", ATTRS{idVendor}=="214b", ATTRS{idProduct}=="7260", ATTR{power/control}="on", ATTR{power/autosuspend}="-1"
```

### Файл 4: `/etc/udev/rules.d/51-bluetooth-hid-apple.rules`
```
# Apple Magic Trackpad 2 - отключить HID autosuspend
# HID_ID формат: BUS:VENDOR:PRODUCT (все в hex, 8 знаков)
ACTION=="add", SUBSYSTEM=="hid", ENV{HID_ID}=="0005:0000004C:00000265", ATTR{power/control}="on"
```

---

## Применение изменений

```bash
# Перезагрузить udev
sudo udevadm control --reload-rules
sudo udevadm trigger

# Перезапустить bluetooth
sudo systemctl restart bluetooth

# Перезагрузка обязательна для применения modprobe конфига
sudo reboot
```

---

## Проверка после перезагрузки

```bash
# 1. Мёртвых параметров нет
sudo dmesg | grep "unknown parameter"
# Должно быть пусто

# 2. Нет циклов reset
sudo dmesg | grep -iE "0x0c03|Opcode"
# Должно быть пусто

# 3. Трекпад подключился один раз
sudo dmesg | grep magicmouse
# Должна быть одна строка с .0009

# 4. Все уровни USB защищены
for dev in 3-12 3-12.1 3-12.1.4; do
  echo "=== $dev ==="
  cat /sys/bus/usb/devices/$dev/power/control
  cat /sys/bus/usb/devices/$dev/power/autosuspend
done
# Всё должно быть: on / -1

# 5. HID защищён
find /sys/bus/hid/devices/ -name "*004C*" -exec sh -c \
  'echo "=== {} ==="; cat {}/power/control' \;
# Должно быть: on
```

---

## Диагностика при новом отвале

```bash
# Сначала — что произошло
sudo dmesg | grep -iE "magicmouse|0x0c03|USB disconnect" | tail -20

# Время отвала — ищем виновника
sudo journalctl -b 0 | grep -v Endpoint | grep -iE \
  "(bluetooth|usb disconnect|suspend|hci)" | tail -40

# Состояние конфигов не слетело ли
cat /etc/modprobe.d/btrtl.conf
cat /etc/udev/rules.d/50-bluetooth-realtek.rules
cat /etc/udev/rules.d/51-bluetooth-hid-apple.rules
```

---

## Известные побочные проблемы

- `Failed to set default system config for hci0` — появляется в journalctl, безвредно, это BlueZ не может применить устаревший формат конфига. На работу не влияет.
- `Touch jump detected and discarded` от kwin/libinput после переподключения — норма, исчезает через секунду.
- WirePlumber при старте пишет `could not set nice-level` и `Failed to get percentage from UPower` — не связано с Bluetooth, безвредно.

---

## Если проблема вернулась после обновления ядра

1. Проверить что параметры btrtl.conf не появились снова как "unknown parameter" — значит их вернули в ядро и надо раскомментировать
2. Проверить autosuspend на всех уровнях (команда из раздела "Проверка")
3. Запустить `btmon` при воспроизведении: `sudo btmon 2>&1 | tee /tmp/btmon.log`
