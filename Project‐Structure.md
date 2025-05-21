# Диаграмма файлов приложения Music Library

## Полная структура проекта

https://unidraw.io/app/board/a55b7a9c4469ea2fc5b6

## Ключевые директории и файлы

### 1. Модуль данных

| Файл             | Назначение                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| `AppDatabase.kt` | **Управление Room БД**:<br>- Создание/обновление таблиц<br>- Кэширование данных о треках и артистах |
| `Track.kt`       | \*\*Модель данных трека:<br>- Поля: title, artist, и др.<br>- Парсинг JSON из API Last.fm           |

### 2. UI компоненты

| Компонент                 | Функционал                                                               |
| ------------------------- | ------------------------------------------------------------------------ |
| `MainActivity.kt`         | **Утилиты для UI**:<br>- Компоненты оформления и элементов интерфейса    |
| `TrackAdapter.kt`         | **Отображение треков**:<br>- Обработка данных композиции для показа в UI |
| `TrackDetailsActivity.kt` |

### 3. Ресурсы (res/)

![image](https://github.com/user-attachments/assets/181b7ab4-d7cf-450e-82ca-364588614675)

## Структура исходного кода (src)

```gherkin
src
├───androidTest
│   └───java
│       └───by
│           └───bsu
│               └───musiclibrary
│                       AppDatabaseTest.kt
│                       TrackAdapterTest.kt
│
├───main
│   │   AndroidManifest.xml
│   │
│   ├───java
│   │   └───by
│   │       └───bsu
│   │           └───musiclibrary
│   │                   AppDatabase.kt
│   │                   ArtistAdapter.kt
│   │                   LastFmApiService.kt
│   │                   LastFmResponses.kt
│   │                   MainActivity.kt
│   │                   MainViewModel.kt
│   │                   NetworkUtils.kt
│   │                   RetrofitClient.kt
│   │                   Track.kt
│   │                   TrackAdapter.kt
│   │                   TrackDao.kt
│   │                   TrackRepository.kt
│   │                   TracksActivity.kt
│   │
│   └───res
│       ├───drawable
│       │       ic_launcher_background.xml
│       │       ic_launcher_foreground.xml
│       │
│       ├───layout
│       │       activity_main.xml
│       │       activity_tracks.xml
│       │       item_artist.xml
│       │       item_track.xml
│       │
│       ├───mipmap-anydpi
│       │       ic_launcher.xml
│       │       ic_launcher_round.xml
│       │
│       ├───mipmap-hdpi
│       │       ic_launcher.webp
│       │       ic_launcher_round.webp
│       │
│       ├───mipmap-mdpi
│       │       ic_launcher.webp
│       │       ic_launcher_round.webp
│       │
│       ├───mipmap-xhdpi
│       │       ic_launcher.webp
│       │       ic_launcher_round.webp
│       │
│       ├───mipmap-xxhdpi
│       │       ic_launcher.webp
│       │       ic_launcher_round.webp
│       │
│       ├───mipmap-xxxhdpi
│       │       ic_launcher.webp
│       │       ic_launcher_round.webp
│       │
│       ├───values
│       │       colors.xml
│       │       strings.xml
│       │       themes.xml
│       │
│       ├───values-night
│       │       themes.xml
│       │
│       └───xml
│               backup_rules.xml
│               data_extraction_rules.xml
│
└───test
    └───java
        └───by
            └───bsu
                └───musiclibrary
                        ExampleUnitTest.kt
                        TrackRepositoryTest.kt


```