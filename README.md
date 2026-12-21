# IP-Доктор: проверка IP, утечки WebRTC и анонимности

**Открыть онлайн: [staxbern.github.io/ip-doctor](https://staxbern.github.io/ip-doctor/)**

Бесплатная проверка: показывает публичный IP, страну, город, провайдера и ASN, запускает WebRTC-тест на утечку публичного IP и собирает параметры браузера (часовой пояс, языки, экран, платформа). Работает в браузере, без бэкенда и регистрации.

> **Реклама.** Хотите скрыть IP? Попробуйте **[Trust VPN](https://t.me/trust_vpn_robot?start=seo)**: 40+ серверов в 9 странах, VLESS Reality и Hysteria2, **3 дня бесплатно**.

## Что умеет

- геоданные и провайдер через публичный API geojs.io (резерв: ipify + country.is);
- WebRTC-тест: собирает ICE-кандидатов, сравнивает публичные адреса с IP из HTTP-запроса и предупреждает об утечке;
- локальные адреса 192.168.x.x и .local корректно считаются безопасными;
- отчёт копируется одной кнопкой;
- кнопка «Проверить ещё раз» для сравнения до и после включения VPN.

## Гайды

- [Утечка IP через WebRTC: как проверить и закрыть](https://staxbern.github.io/ip-doctor/kak-proverit-utechku-ip-cherez-webrtc.html)
- [Что знает о тебе браузер](https://staxbern.github.io/ip-doctor/chto-znayet-o-tebe-brauzer.html)
- [Как проверить, что VPN работает](https://staxbern.github.io/ip-doctor/kak-proverit-chto-vpn-rabotaet.html)
- [Все гайды](https://staxbern.github.io/ip-doctor/guides.html)

## Другие проекты

- [Все проекты](https://staxbern.github.io/tools/): хаб всех инструментов.

- [WG-Мастер](https://staxbern.github.io/wg-master/): генератор конфигов AmneziaWG и WireGuard.
- [Reality-Мастер](https://staxbern.github.io/reality-master/): генератор конфигов VLESS Reality.
- [Hysteria2-Мастер](https://staxbern.github.io/hysteria2-master/): генератор конфигов Hysteria2.
- [DPI-Тест](https://staxbern.github.io/dpi-test/): проверка доступности популярных сервисов.
- [mt-proxy.world](https://mt-proxy.world/): бесплатные MTProto-прокси для Telegram.
- [Trust VPN](https://t.me/trust_vpn_robot?start=seo): готовый VPN без настройки.
- [VPN-Панель](https://staxbern.github.io/vpn-panel/): веб-управление AmneziaWG / WireGuard сервером.
- [Trust VPN Гид](https://staxbern.github.io/trust-vpn-guide/): статьи о белых списках.

## Сборка

```bash
cp src/app.html dist/index.html
python3 sitegen/build.py
```

## Лицензия

MIT.
