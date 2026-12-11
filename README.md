# SpotifyLibertyDB

Централизованная база проверенных сопоставлений **Spotify Track ID → оригинальное аудио + синхронизированный текст** для расширения **SpotifyLiberty** (Spicetify).

## Формат данных (schemaVersion: 2)

- Рабочий индекс `list.json` использует **только проверенные 22-символьные Spotify Track ID** (без полей `yandexTrackId`).
- Каждая запись содержит `spotifyTrackId`, `spotifyUri`, `title`, `artists`, `album`, `durationMs`, `audioUrl`, массив вариантов качества `sources[]`, опциональный синхронизированный текст `lyrics` (`.lrc`), происхождение `origin` и метаданные проверки `verification`.
- Неоднозначные и ненайденные записи вынесены в отдельный файл `unmatched.json`.

## Прямая ссылка для SpotifyLiberty

```
https://raw.githubusercontent.com/wemkk1/SpotifyLibertyDB/main/list.json
```

## Статистика базы

- **Активных проверенных Spotify Track ID:** 3611
  - из `ym-liberty-db`: 1599
  - добавлено уникальных из `FkCensorData` / `FckCensorData` (без дублей): +2012
- **Записей с привязанным синхронизированным текстом (.lrc):** 1732
- **Неоднозначных (в `unmatched.json`):** 140
- **Ненайденных в Spotify (в `unmatched.json`):** 115

## Источники и атрибуция

Исходные каталоги аудиоссылок и текстов:
- [gagayhhad-tech/ym-liberty-db](https://github.com/gagayhhad-tech/ym-liberty-db) (MIT License)
- [fcensor-data/FkCensorData](https://github.com/fcensor-data/FkCensorData) (база проекта [S4YN3X/F_ckCensor](https://github.com/S4YN3X/F_ckCensor), MIT License)
- [Hazzz895/FckCensorData](https://github.com/Hazzz895/FckCensorData) (база проекта [Hazzz895/FckCensor](https://github.com/Hazzz895/FckCensor), MIT License)
