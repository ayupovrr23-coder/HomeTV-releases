# 📺 HomeTV Releases
Публичный репозиторий релизов и автообновлений HomeTV.

### 📥 Актуальная версия
- **Версия:** `v2.6.85` (код сборки `229`)
- **Размер APK:** `43.00 МБ`
- **Прямая ссылка на скачивание:** [HomeTV.apk](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/HomeTV.apk)
- **Манифест обновлений:** [update.json](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/update.json)

### 📝 Изменения
HomeTV v2.6.85 (229): Честный round-robin по всем API-ключам PoiskKino (случайный старт + per-key cooldown 30 мин при 402/403 и 10 с при 429, TTL пула ключей 6ч, исчерпанный ключ перенесён в конец Firebase), все фильтры каталога (год/страна/жанр/рейтинг) переведены на PoiskKino v1.5/v1.4 с L0/L1/L2 кэшем (ограничение дозагрузки до page+2), добавлен circuit breaker 3 мин для kinopoiskapiunofficial.tech при таймаутах, скрыт бейдж качества в hero-панели каталога (качество остаётся на самой карточке).
