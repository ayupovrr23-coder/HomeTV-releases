# 📺 HomeTV Releases
Публичный репозиторий релизов и автообновлений HomeTV.

### 📥 Актуальная версия
- **Версия:** `v2.6.88` (код сборки `232`)
- **Размер APK:** `43.01 МБ`
- **Прямая ссылка на скачивание:** [HomeTV.apk](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/HomeTV.apk)
- **Манифест обновлений:** [update.json](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/update.json)

### 📝 Изменения
HomeTV v2.6.88 (232): Ускорение обложек на смартфоне (2 ГБ ТВ не затронут): 1) параллельный старт Fanart.tv textless-постера в onCreate() по initialImdbId/kpId без ожидания resolve(); 2) сохранение постеров каталога на смартфонах в нативном 600x900 и мгновенное переиспользование в loadBackdrop без повторного скачивания /orig; 3) плавный crossfade (TransitionDrawable 260 мс) вместо мигания через чёрный экран; 4) общий L2-кэш в Firebase shared_cache/fanart_vposter/kp_<id>.json для мгновенной подгрузки textless-URL на других устройствах.
