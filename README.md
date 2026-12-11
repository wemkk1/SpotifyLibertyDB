# SpotifyLibertyDB

Централизованная база проверенных сопоставлений **Spotify Track ID → источник оригинального аудио** (`schemaVersion: 2`, без сторонних YM/Yandex ID в рабочей базе) для расширения [SpotifyLiberty](https://github.com/wemkk1/SpotifyLiberty).

## Статистика (`2026-12-11T20:13:19.943Z`)

| Показатель | Количество |
|---|---|
| Исходных записей при конвертации | 1508 |
| Подтверждённых сопоставлений (исходных треков) | 1420 |
| Активных проверенных Spotify Track ID в `list.json` | 1599 |
| Неоднозначных кандидатов (`unmatched.json`) | 70 |
| Не найдено в каталоге Spotify (`unmatched.json`) | 18 |
| Ошибок обработки | 0 |

## Формат `list.json` (`schemaVersion: 2`)

- Основной индекс — `tracks["<spotifyTrackId>"]`.
- Поле `sources` содержит массив доступных вариантов качества (`format`, `bitrateKbps`, `sampleRateHz`, `qualityTier`, `confirmed`). Параметры битрейта и частоты указываются только при фактической проверке заголовков; для непроверенных файлов `confirmed: false`.
- Необязательное поле `lyrics` поддерживает `{ url, format: "lrc" | "json" | "text", offsetMs }` для текстов, синхронизированных с оригинальной записью.
- Промежуточные ID исходных каталогов используются только на этапе конвертации (`scripts/convert-ym-db.mjs`) и не хранятся в рабочей базе.

## Атрибуция и лицензия

- Репозиторий содержит только метаданные и ссылки на источники аудио.
- Атрибуция исходного каталога: [gagayhhad-tech/ym-liberty-db](https://github.com/gagayhhad-tech/ym-liberty-db) / [gagayhhad-tech/YandexMusicLiberty](https://github.com/gagayhhad-tech/YandexMusicLiberty) (MIT License).
