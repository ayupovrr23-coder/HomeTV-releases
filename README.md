# 📺 HomeTV Releases
Публичный репозиторий релизов и автообновлений HomeTV.

### 📥 Актуальная версия
- **Версия:** `v2.6.90` (код сборки `234`)
- **Размер APK:** `43.01 МБ`
- **Прямая ссылка на скачивание:** [HomeTV.apk](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/HomeTV.apk)
- **Манифест обновлений:** [update.json](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/update.json)

### 📝 Изменения
HomeTV v2.6.90 (234) — Этап 1 (фиксы hero, сортировок и скорости каталога): телефон больше не затирает массив hero.urls от ТВ (пишет backdrop_primary через PATCH), запрещено попадание вертикальных/квадратных fallback-постеров и posterUrlPreview в hero, защита relations от перезаписи неполными данными. Сортировки каталога переведены на col_v3 с защитой L1/L2 и SWR от KP Unofficial asc и Vokino, исправлены быстрые пороги RATING desc (110 мс, топ классики без документалок) и RATING asc (128 мс, реальные 1.1+), двойная сортировка YEAR desc (533 мс, главные хиты 2026 г.), убрана пересортировка Популярных по рейтингу, сброс sortAscending в диалоге фильтров, убран лишний Filmix init из enrich(), SWR включён для всех 4 базовых вкладок, отменяемые запросы PoiskKino и быстрый retry ключей (5 с вместо 60 с).
