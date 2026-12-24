# 📺 HomeTV Releases
Публичный репозиторий релизов и автообновлений HomeTV.

### 📥 Актуальная версия
- **Версия:** `v2.6.91` (код сборки `235`)
- **Размер APK:** `43.04 МБ`
- **Прямая ссылка на скачивание:** [HomeTV.apk](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/HomeTV.apk)
- **Манифест обновлений:** [update.json](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/update.json)

### 📝 Изменения
HomeTV v2.6.91 (235) — Этап 2 (умные рекомендации по оценкам 1–10): добавлен RecommendationTasteEngine с весами для оценок 1–10, time-decay, защитой популярных жанров и round-robin по всем сидам. Подключён сверхлёгкий батч PoiskKinoProvider.fetchTasteMetaBatch (25 фильмов за ~245 мс / 7,4 КБ), персональные рекомендации перенесены из shared_cache в /profiles/user/recommendations.json (гости строго локально, коллизии кириллицы устранены через SHA-256). Исправлена Полка 3 (реальные kpId/year/isSerial вместо year=0, isSerial=false), добавлены taste_hash, автообновление при возврате с экрана фильма после оценки, скрытие recent из рекомендаций и ускорение жанровых фильтров PoiskKino через votes.kp.
