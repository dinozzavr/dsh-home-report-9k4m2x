# T11 — Юг Подмосковья до 40 км от МКАД: дома с участком до 6 млн ₽

Выпуск 1 (19.12.2026). Статический сайт: `index.html` + папка `img/` (43 фото по 7 объектам).
Внешних библиотек и CDN нет — открывается как локальный файл и на любом статическом хостинге.

## Локальный просмотр

Открыть `index.html` в браузере (двойной клик) или:

```
python -m http.server 8765 --directory D:\DSH_house\site
```

и перейти на http://127.0.0.1:8765/

## Публикация на GitHub Pages

1. Создайте **публичный** репозиторий на GitHub (предлагаемое имя: `dsh-house-report`).
2. В папке `D:\DSH_house\site`:

```
git remote add origin https://github.com/<ваш-логин>/<имя-репозитория>.git
git push -u origin main
```

3. В репозитории: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save**.
4. Через 1–2 минуты отчёт будет доступен: `https://<ваш-логин>.github.io/<имя-репозитория>/`.

Проверка без VPN: откройте ссылку с телефона/компьютера получателя; если GitHub Pages недоступен,
папку `site/` можно целиком положить на российский статический хостинг (Yandex Cloud Object Storage,
Timeweb, Selectel и т. п.) — сайт полностью статический и относительных ссылок не имеет.

## Обновление отчёта

- Данные: `D:\DSH_house\data\offer_details.json`, `offer_infrastructure.json`, `listings_yandex.json`.
- Фото: `D:\DSH_house\scripts\fetch_photos.py`.
- Генератор страницы: `D:\DSH_house\scripts\build_report.py` (пишет этот `index.html`).
- Сырые страницы Яндекса и OSM: `D:\DSH_house\data\raw\`.

Цены — предложения продавцов с Яндекс.Недвижимости на 19.12.2026, не сделки. Инфраструктура — OSM/Overpass
по прямой. Прогноз — сценарная гипотеза. Не инвестиционная рекомендация.
