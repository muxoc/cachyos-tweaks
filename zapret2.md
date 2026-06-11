# Zapret2 — шпаргалка
 
Инструмент обхода DPI провайдера. Перехватывает исходящие пакеты через nftables/NFQUEUE и модифицирует их так, чтобы DPI не распознал заблокированный трафик.
 
Репозиторий: https://github.com/bol-van/zapret2
 
---
 
## Установка с нуля
 
Скачать основной `.tar.gz` с [github.com/bol-van/zapret2/releases](https://github.com/bol-van/zapret2/releases) — не embedded, не source code.  
Если GitHub заблокирован — скачать через телефон и перенести файл.
 
```bash
tar -xzf zapret2-vX.X.X.tar.gz
cd zapret2-vX.X.X
sudo ./install_prereq.sh
sudo ./install_easy.sh
```
 
**Ответы на вопросы install_easy.sh:**
 
| Вопрос | Ответ |
|--------|-------|
| copy to /opt/zapret2? | `Y` |
| firewall type | Enter (nftables) |
| ipv6 | Enter (N) |
| flow offloading | Enter (none) |
| filtering | Enter (none) |
| enable nfqws2? | `Y` |
| LAN / WAN interface | свой интерфейс (например `enp4s0`) |
| edit options? | `N` — стратегию настроим после blockcheck |
 
---
 
## Поиск рабочей стратегии
 
```bash
# Остановить сервис перед запуском
sudo systemctl stop zapret2
 
# Запустить blockcheck с сохранением результатов
sudo /opt/zapret2/blockcheck2.sh 2>&1 | tee ~/blockcheck_results.txt
```
 
**Ответы на вопросы blockcheck:**
 
| Вопрос | Ответ |
|--------|-------|
| select test | Enter (standard) |
| domain(s) | `youtube.com` или нужный сайт |
| ip protocol | Enter (4) |
| check http | `n` |
| check https tls 1.2 | Enter (Y) |
| check https tls 1.3 | Enter (N) — попробовать если tls 1.2 ничего не дал |
| check http3 QUIC | Enter (Y) |
| repeat each test | Enter (1) |
| quick/standard/force | Enter (standard) |
 
Скрипт работает 30–90 минут. Не прерывать.
 
**Отфильтровать рабочие стратегии:**
 
```bash
grep -B1 'AVAILABLE' ~/blockcheck_results.txt | grep -v 'UNAVAILABLE' | grep 'nfqws2'
```
 
Выбирать **самую короткую** из рабочих — чем меньше параметров, тем лучше.
 
---
 
## Применение стратегии
 
```bash
sudo nano /opt/zapret2/config
```
 
Найти строку `NFQWS2_OPT` и вписать выбранную стратегию:
 
```bash
NFQWS2_OPT="--payload=tls_client_hello --lua-desync=multidisorder:pos=midsld"
```
 
Сохранить и перезапустить:
 
```bash
sudo systemctl restart zapret2
```
 
---
 
## Управление сервисом
 
```bash
sudo systemctl start zapret2       # запустить
sudo systemctl stop zapret2        # остановить
sudo systemctl restart zapret2     # перезапустить (после изменения конфига)
sudo systemctl status zapret2      # статус и текущие параметры
journalctl -u zapret2 -f           # логи в реальном времени
```
 
---
 
## Типичные проблемы
 
**Стратегия перестала работать** — провайдер обновил DPI. Запустить blockcheck заново, выбрать новую стратегию, прописать в конфиг.
 
**Сервис запускается и падает** — проверить `NFQWS2_ENABLE=1` в конфиге и что `NFQWS2_OPT` не пустой.
 
**Сайты не открываются, что-то сломалось** — просто остановить сервис, трафик пойдёт напрямую:
```bash
sudo systemctl stop zapret2
```
 
**DNS hijack** — blockcheck предупреждает `POSSIBLE DNS HIJACK DETECTED`. Zapret обходит DPI, но не подмену DNS. Для таких сайтов нужен DoH/DoT (например через `dnscrypt-proxy`).
 
---
 
## Файлы
 
| Путь | Назначение |
|------|-----------|
| `/opt/zapret2/config` | основной конфиг |
| `/opt/zapret2/blockcheck2.sh` | скрипт поиска стратегий |
| `/opt/zapret2/ipset/zapret-hosts-user.txt` | свои домены для обхода |
| `/opt/zapret2/ipset/zapret-hosts-user-exclude.txt` | домены которые zapret не трогает |
| `~/blockcheck_results.txt` | результаты последнего blockcheck |
