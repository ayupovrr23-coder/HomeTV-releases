# 📺 HomeTV Releases
Публичный репозиторий релизов и автообновлений HomeTV.

### 📥 Актуальная версия
- **Версия:** `v2.6.92` (код сборки `236`)
- **Размер APK:** `43.04 МБ`
- **Прямая ссылка на скачивание:** [HomeTV.apk](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/HomeTV.apk)
- **Манифест обновлений:** [update.json](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/update.json)

### 📝 Изменения
HomeTV v2.6.92 (236) — Этап 3 (единая схема Firebase shared_cache/v2): добавлен SharedCacheV2 с плоским JSON (v=2, updated_at, запрет вечного ts=0), раздельными PATCH-узлами media/kp_id/{meta, images, ratings, seasons, ep_ratings}, разделением backdrops (ТВ) и backdrop_primary (смартфон), разделением m/s и TTL 90 д в id_map, TTL 30 д в v2/staff, добавлением ratingMpaa и limit=50 сезонов. Запись новых MD5 в legacy kp_raw/ остановлена (чтение сохранено для совместимости), добавлен read-only скрипт scripts/audit_legacy_firebase_cache.py.
