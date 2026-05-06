# Zapret2 — шпаргалка по установке и управлению
 
## Что это
Zapret2 — инструмент обхода DPI (Deep Packet Inspection). Перехватывает исходящие пакеты через nftables/NFQUEUE и модифицирует их так, чтобы DPI-фильтр провайдера не мог распознать заблокированный трафик.
 
Репозиторий: https://github.com/bol-van/zapret2
 
---
 
## Установка (CachyOS / Arch Linux)
 
### 1. Скачать релиз
Скачать `.tar.gz` с [github.com/bol-van/zapret2/releases](https://github.com/bol-van/zapret2/releases)  
(не embedded, не source code — основной архив)
 
Если GitHub заблокирован — скачать через телефон/другую сеть и перенести файл.
 
### 2. Распаковать и установить
 
```bash
tar -xzf zapret2-vX.X.X.tar.gz
cd zapret2-vX.X.X
 
# Установить зависимости
sudo ./install_prereq.sh
 
# Установить бинарники (определяет архитектуру автоматически)
sudo ./install_bin.sh
 
# Основная установка (копирует в /opt/zapret2 и создаёт systemd-сервис)
sudo ./install_easy.sh
```
 
### Ответы на вопросы install_easy.sh
 
| Вопрос | Ответ |
|--------|-------|
| copy to /opt/zapret2? | `Y` |
| firewall type | Enter (nftables) |
| ipv6 | Enter (N) |
| flow offloading | Enter (none) |
| filtering | Enter (none) |
| enable nfqws2? | `Y` |
| LAN interface | выбрать свой сетевой интерфейс (например enp4s0) |
| WAN interface | тот же интерфейс |
| edit options? | `N` (стратегию настроим вручную после blockcheck) |
 
---
 
## Поиск рабочей стратегии
 
### Перед запуском — остановить сервис
```bash
sudo systemctl stop zapret2.service
```
 
### Запустить blockcheck с сохранением в файл
```bash
sudo /opt/zapret2/blockcheck2.sh 2>&1 | tee /tmp/blockcheck_result.txt
```
 
**Ответы на вопросы blockcheck:**
- `select test` → Enter (standard)
- `domain(s)` → `discord.com` или `youtube.com`
- `ip protocol` → Enter (4)
- `check http` → Enter (Y)
- `check https tls 1.2` → Enter (Y)
- `check https tls 1.3` → Enter (N)
- `check http3 QUIC` → Enter (Y)
- `repeat each test` → Enter (1)
- `quick/standard/force` → Enter (standard)
Скрипт работает 30–60+ минут. **Не прерывать.**
 
### Посмотреть найденные стратегии
```bash
grep -B1 'AVAILABLE !!!!!' /tmp/blockcheck_result.txt
```
 
### Как выбрать стратегию
Выбирай **самую короткую** из рабочих — меньше параметров означает меньше нагрузки и меньше шансов что-то сломать. Скрипт идёт от простого к сложному, поэтому стратегии в начале списка предпочтительнее.
 
Примеры от простого к сложному:
```
# Простейшая (предпочтительно)
nfqws2 --lua-desync=syndata
 
# Чуть сложнее
nfqws2 --lua-desync=syndata:blob=0x1603
 
# Сложные комбинации — только если простые не работают
nfqws2 --lua-desync=wssize:wsize=1:scale=6 --payload=tls_client_hello --lua-desync=multidisorder:pos=2
```
 
---
 
## Настройка конфига
 
```bash
sudo nano /opt/zapret2/config
```
 
### Ключевые параметры
 
```bash
# Включить nfqws2 (обязательно!)
NFQWS2_ENABLE=1        # 0 = выключено, 1 = включено
 
# Стратегия обхода DPI
NFQWS2_OPT="--lua-desync=syndata"
 
# Порты (менять не нужно в большинстве случаев)
NFQWS2_PORTS_TCP=80,443
NFQWS2_PORTS_UDP=443
 
# Фильтрация (none = применять ко всему трафику)
MODE_FILTER=none
```
 
### Применить изменения конфига
```bash
sudo systemctl restart zapret2.service
```
 
---
 
## Управление сервисом
 
```bash
# Статус
systemctl status zapret2.service
 
# Запустить
sudo systemctl start zapret2.service
 
# Остановить
sudo systemctl stop zapret2.service
 
# Перезапустить (после изменения конфига)
sudo systemctl restart zapret2.service
 
# Добавить в автозапуск при загрузке
sudo systemctl enable zapret2.service
 
# Убрать из автозапуска
sudo systemctl disable zapret2.service
 
# Посмотреть логи
journalctl -u zapret2.service -f
```
 
---
 
## Типичные проблемы
 
### Сервис запускается и сразу останавливается
Проверь `NFQWS2_ENABLE=1` в конфиге и что прописана стратегия в `NFQWS2_OPT`.
 
### Стратегия не работает
1. Остановить сервис
2. Запустить blockcheck заново
3. Выбрать другую стратегию из результатов
4. Прописать в конфиг и перезапустить сервис
### DNS hijack (провайдер подменяет DNS)
Blockcheck предупреждает: `POSSIBLE DNS HIJACK DETECTED`  
Zapret обходит DPI, но не подмену DNS. Для полного решения нужен зашифрованный DNS — DoH или DoT (например через `systemd-resolved` или `dnscrypt-proxy`).
 
### Что-то сломалось / сайты не открываются
```bash
sudo systemctl stop zapret2.service
```
Трафик пойдёт напрямую без обхода.
 
---
 
## Файлы и пути
 
| Путь | Назначение |
|------|-----------|
| `/opt/zapret2/config` | основной конфиг |
| `/opt/zapret2/blockcheck2.sh` | скрипт поиска стратегий |
| `/opt/zapret2/ipset/zapret-hosts-user-exclude.txt` | домены которые zapret не трогает |
| `/opt/zapret2/ipset/zapret-hosts-user.txt` | домены к которым применять обход |
| `/usr/lib/systemd/system/zapret2.service` | systemd unit файл |
