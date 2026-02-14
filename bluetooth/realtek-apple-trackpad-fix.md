CachyOS Bluetooth Fix: Realtek + Apple Magic Trackpad 2
Проблема

Симптомы: Долгое подключение Magic Trackpad 2 (30+ секунд), множественные переподключения, иногда устройство не находится
Железо: Realtek Bluetooth 5.4 Radio (USB ID: 0bda:a728)
ОС: CachyOS (Arch-based)
Устройство: Apple Magic Trackpad 2 (Bluetooth HID v3.11)

Диагностика (для ИИ-ассистента)
Проверка текущего состояния:
bash# 1. Определить Bluetooth-адаптер
lsusb | grep -i bluetooth
lspci | grep -i bluetooth

# 2. Проверить логи на ошибки
sudo dmesg | grep -i bluetooth | grep -E "(timeout|reset|fail)"

# 3. Проверить статус службы
systemctl status bluetooth

# 4. Посмотреть конфигурацию
cat /etc/bluetooth/main.conf | grep -v '^#' | grep -v '^[[:space:]]*$'
cat /etc/modprobe.d/btrtl.conf 2>/dev/null
cat /etc/udev/rules.d/50-bluetooth-realtek.rules 2>/dev/null

# 5. Проверить autosuspend
find /sys/bus/usb/devices/ -name "3-*" -exec cat {}/power/autosuspend \; 2>/dev/null
Типичные признаки проблемы:

Логи содержат: command tx timeout, Resetting usb device, Failed to set mode: Busy
Адаптер переключается: hci0 → hci1 → hci2 → hci3
Трекпад переподключается: .0009 → .000A → .000B → .000C

Решение
1. Оптимизация BlueZ для Apple-устройств
Файл: /etc/bluetooth/main.conf
bashsudo nano /etc/bluetooth/main.conf
Добавить в секцию [General]:
ini[General]
ControllerMode = dual
FastConnectable = true
Privacy = device
JustWorksRepairing = always
Class = 0x000100
DiscoverableTimeout = 0
AlwaysPairable = true
2. Отключение autosuspend для Realtek (модуль ядра)
Файл: /etc/modprobe.d/btrtl.conf
bashecho 'options btrtl enable_autosuspend=N enable_wbs=N' | sudo tee /etc/modprobe.d/btrtl.conf
echo 'options btusb enable_autosuspend=0 reset=0' | sudo tee -a /etc/modprobe.d/btrtl.conf
Пояснение параметров:

enable_autosuspend=N — запрещает USB suspend для Bluetooth
enable_wbs=N — отключает Wide Band Speech (конфликтует с HID-устройствами Apple)
reset=0 — запрещает аварийные сбросы адаптера

3. Udev-правило для отключения USB autosuspend
Файл: /etc/udev/rules.d/50-bluetooth-realtek.rules
bashecho 'ACTION=="add", SUBSYSTEM=="usb", DRIVER=="usb", ATTRS{idVendor}=="0bda", ATTRS{idProduct}=="a728", ATTR{power/control}="on", ATTR{power/autosuspend}="-1"' | sudo tee /etc/udev/rules.d/50-bluetooth-realtek.rules
Важно: DRIVER=="usb" гарантирует применение только к самому устройству, а не к интерфейсам.
4. Применение изменений
bash# Перезагрузить udev
sudo udevadm control --reload-rules
sudo udevadm trigger

# Перезапустить Bluetooth
sudo systemctl restart bluetooth

# Перезагрузка для применения параметров модуля ядра
sudo reboot
Проверка после применения
bash# 1. Логи должны быть чистыми (без timeout/reset)
sudo journalctl -b 0 | grep -E "(bluetooth|magicmouse)" | grep -v "Endpoint"

# 2. Autosuspend отключён
find /sys/bus/usb/devices/ -name "3-*" -exec cat {}/power/autosuspend \; 2>/dev/null
# Должно вывести: -1

# 3. Нет udev-ошибок
sudo journalctl -b 0 | grep "could not chase"
# Должно быть пусто

# 4. Трекпад подключён корректно
bluetoothctl info 18:7E:B9:68:12:5E | grep -E "(Connected|Trusted|Bonded)"
# Всё должно быть: yes
Ожидаемый результат

Подключение трекпада: 10-15 секунд после включения ПК
Одно подключение без переподключений
Нет ошибок в логах
Стабильная работа без отваливаний

Альтернативное решение
Если проблемы сохраняются — замена Realtek-адаптера на Intel AX200/AX210 (~1500₽). Intel Bluetooth имеет значительно лучшую поддержку в Linux и совместимость с Apple-устройствами.
Метаданные

Дата создания: 2026-02-13
Тестировалось на: CachyOS (kernel 6.x), BlueZ 5.85
Адаптер: Realtek RTL8761BU (USB ID: 0bda:a728)
Устройство: Apple Magic Trackpad 2
Статус: ✅ Решено (подключение 15 сек, без переподключений)
