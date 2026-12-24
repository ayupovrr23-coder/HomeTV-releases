# 📺 HomeTV Releases
Публичный репозиторий релизов и автообновлений HomeTV.

### 📥 Актуальная версия
- **Версия:** `v2.6.89` (код сборки `233`)
- **Размер APK:** `43.01 МБ`
- **Прямая ссылка на скачивание:** [HomeTV.apk](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/HomeTV.apk)
- **Манифест обновлений:** [update.json](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/update.json)

### 📝 Изменения
HomeTV v2.6.89 (233): Общий Firebase L2-кэш для обложек, PNG-логотипов и бэкдропов на всех устройствах: добавлен бакет shared_cache/hero (urls, logo_url, poster_url, duration_min, genres, certification) с неразрушающим Firebase PATCH и локальным слиянием ключей; автозапись работает и на ТВ, и на смартфоне (без перезаписи TV-relations). Также в shared_cache/catalog теперь сохраняются backdropUrl и logoUrl из PoiskKino с мгновенным прогревом RAM при чтении L1/L2.
