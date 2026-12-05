# 2026-12-05 — повторный конфликт Podkop и ZeroBlock

Повторение инцидента от 2026-11-27 (см. 2026-11-27-podkop-zeroblock-conflict.md).

## Диагностика
- RouteRich 24.10.4; ZeroBlock running.
- Instagram и YouTube недоступны. DNS Fake-IP работает; списки community-awg10-meta и community-awg10-youtube содержат соответствующие домены.
- AWG10 UP, MTU 1280; ping через awg10 до 1.1.1.1: 0% потерь, среднее 55.420 мс.
- Podkop not running, процессов и ссылок автозагрузки нет. Порт 1602 не слушается, sing-box слушает 2154.
- inet PodkopTable снова присутствует: маркировка Fake-IP 198.18.0.0/15 в 0x105, TPROXY на 127.0.0.1:1602. Счётчик TCP маркировки 241724. Правила policy routing Podkop и ZeroBlock имеют priority 105.
- Поиск источника восстановления в /etc/nftables.d, /etc/hotplug.d, /etc/config/firewall, /etc/rc.local, /etc/crontabs не дал совпадений.

## Восстановление
Резервная копия: `/root/backup-podkop-20261205-224522` (конфигурация ZeroBlock, nftables, отдельная таблица PodkopTable, IP rules/routes).
После резервного копирования выполнено `nft delete table inet PodkopTable`. Остались inet fw4 и inet zeroblock. ZeroBlock running. Конфигурация ZeroBlock не менялась, перезапуска не было.

Пользователь подтвердил восстановление YouTube и Instagram.

## Маршрутизация
Приоритет доменных правил sing-box: Theforceful → Opera → AWG10 → direct-out (после специальных исключений). YouTube и Instagram назначены AWG10/WARP через community-awg10-youtube и community-awg10-meta. WhatsApp также назначен AWG10. Theforceful: AI, Notion, Miro, Strava, GitHub, SourceForge по действующим спискам. Opera: CDN/geoblock. Фактический outbound отдельных клиентских соединений отдельно не измерялся; более ранние правила и исключения могут влиять на выбор.

## Открытые задачи
- Найти источник повторного создания PodkopTable; проверить зависимости перед удалением пакета, остаточное правило fwmark 0x105 и таблицу маршрутизации podkop. Перед изменениями создавать резервные копии. Проверить устойчивость исправления после штатных reload/reboot.
- bolshoibelarus.by: DNS реальный IP 93.125.24.56, маршрут без маркировки через WAN, HEAD отправлен, HTTP-ответ не получен за 15 секунд. После удаления Podkop повторный тест не подтверждён; отдельная задача.
- Не переносить YouTube/Instagram на Theforceful без новой диагностики. Доменные списки в рамках данного исправления не изменялись.
