# 📺 HomeTV Releases
Публичный репозиторий релизов и автообновлений HomeTV.

### 📥 Актуальная версия
- **Версия:** `v2.6.87` (код сборки `231`)
- **Размер APK:** `43.01 МБ`
- **Прямая ссылка на скачивание:** [HomeTV.apk](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/HomeTV.apk)
- **Манифест обновлений:** [update.json](https://raw.githubusercontent.com/ayupovrr23-coder/HomeTV-releases/main/update.json)

### 📝 Изменения
HomeTV v2.6.87 (231): Оптимизации скорости: 1) ленивый резерв балансеров в StreamsProvider (сначала Lift; Alloha/Kodik/Lumex/HDRezka/VoidBoost только при пустом Lift или forceRefresh, плюс исправлен проброс CancellationException при BACK); 2) stale-while-revalidate для 1-й страницы каталога (мгновенный показ кэша до 72 ч с тихим обновлением в фоне без срыва фокуса на ТВ); 3) параллельный PoiskKino /v1.4/season с fetchMovieDetail для сериалов и пропуск TCP-проверки SMB-роутера на сотовой сети.
