# SpotifyLibertyDB

Централизованная база проверенных сопоставлений **Spotify Track ID → источник оригинального аудио** для расширения [SpotifyLiberty](https://github.com/wemkk1/SpotifyLiberty).

## Статистика последней сборки (`2026-12-11T18:54:44.093Z`)

| Показатель | Количество |
|---|---|
| Исходных записей (YM Liberty DB) | 1508 |
| Подтверждённых сопоставлений (исходных треков) | 1420 |
| Активных проверенных Spotify Track ID в `list.json` | 1599 |
| Неоднозначных кандидатов (`unmatched.json`) | 70 |
| Не найдено в каталоге Spotify (`unmatched.json`) | 18 |
| Ошибок обработки | 0 |

## Файлы репозитория

- **`list.json`** — версионированный индекс активных проверенных замен (`schemaVersion: 1`), ключом выступает проверенный 22-символьный `spotifyTrackId`. Если одной оригинальной записи соответствует несколько проверенных релизов в Spotify (например, сингл и альбом), каждый `spotifyTrackId` представлен отдельным ключом для однозначного поиска за O(1).
- **`unmatched.json`** — неоднозначные совпадения (с кандидатами и причинами для ручного подтверждения), ненайденные треки и ошибки.

## Формат записи в `list.json`

```json
{
  "schemaVersion": 1,
  "dbName": "SpotifyLibertyDB",
  "generatedAt": "2026-12-11T19:00:00.000Z",
  "tracks": {
    "5p2uCis4ErCQcVJbSXYnw9": {
      "spotifyTrackId": "5p2uCis4ErCQcVJbSXYnw9",
      "spotifyUri": "spotify:track:5p2uCis4ErCQcVJbSXYnw9",
      "yandexTrackId": "48591491",
      "title": "ЧП",
      "artists": ["Баста", "GUF"],
      "album": "Баста / Гуф",
      "version": "Оригинал",
      "durationMs": 315173,
      "audioUrl": "https://huggingface.co/datasets/naloz/YMliberty/resolve/main/tracks/48591491.mp3",
      "origin": "ym-liberty-db",
      "verification": {
        "status": "verified",
        "score": 1,
        "checkedAt": "...",
        "reason": "Проверено (100%): точное название; исполнители совпадают; Δt=0с"
      }
    }
  }
}
```

## Происхождение данных и лицензия

- Репозиторий содержит только метаданные и ссылки на источники аудио (сами аудиофайлы в репозитории не хранятся).
- Исходный каталог ссылок и Yandex Track ID: [gagayhhad-tech/ym-liberty-db](https://github.com/gagayhhad-tech/ym-liberty-db) (референс-клиент: [gagayhhad-tech/YandexMusicLiberty](https://github.com/gagayhhad-tech/YandexMusicLiberty), MIT License).
- Сопоставление со Spotify выполнено по фактическим метаданным (название, исполнители с учётом транслитерации, различия версий original/remix/live/remaster/clean/explicit, длительность и повторная проверка существования ID в каталоге Spotify).

## Порядок обновления

1. Обновите метаданные новых записей из `ym-liberty-db/list.json`.
2. Выполните пакетную проверку Spotify Track ID (с сохранением прогресса и проверкой версий).
3. Перегенерируйте `list.json` и `unmatched.json`, убедитесь в отсутствии секретов и опубликуйте коммит в ветку `main`.
