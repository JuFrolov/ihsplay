# IHSplay для LG webOS

Цель проекта — запускать игры с домашнего ПК через Steam Remote Play прямо на телевизоре LG. Для первого релиза нужен установочный IPK, который можно поставить через Developer Mode, подключить к Steam по PIN и использовать с геймпадом без отдельной приставки и Sunshine.

**Состояние на 12 декабря 2026 года.** Создан форк. Сборка, установка на LG и игровая сессия ещё не проверены. Изменения в приложении унаследованы от tijavo. [План и очередь задач](docs/ROADMAP.md) · [Сборка и проверка на телевизоре](docs/TESTING.md)

## С чего начать

1. Получить контрольную сборку исходной версии и записать версии инструментов.
2. Проверить подключение к Steam на Windows, звук и управление на одном LG.
3. Повторить проверку после каждого исправления. Первые измерения определят приоритеты оптимизации.

## Устройство проекта

| Где | За что отвечает |
|---|---|
| app/backend/host_manager.c и host_keys.c | Обнаружение ПК, сопряжение и сохранение ключа |
| core | Подмодуль ihslib с протоколом Steam Remote Play |
| app/backend/stream | Сессия, передача ввода, декодирование Opus и вывод видео через SS4S |
| third_party/ss4s | Мультимедийные функции платформы |
| app/ui и app/platform/webos | Интерфейс и интеграция с телевизором |
| tools/webos и deploy/webos | Сборка и метаданные IPK |

## Происхождение и ветки

- origin — [JuFrolov/ihsplay](https://github.com/JuFrolov/ihsplay). main хранит документацию и принятые изменения. dev предназначена для интеграции. Для отдельных задач используем ветки от dev.
- tijavo — [база приложения c4dcbbb](https://github.com/tijavo/ihsplay/commit/c4dcbbb38324cb73db6378561aecc0f77ed563c3). Библиотека [ihslib 5a4ccc7](https://github.com/tijavo/ihslib/commit/5a4ccc7a74d7a2829bef108c9a1b4c0c04a2ae0c) закреплена как подмодуль.
- upstream — [оригинальный IHSplay v0.2.12](https://github.com/mariotaku/ihsplay/tree/v0.2.12). [Лицензия GPL v3](LICENSE).

## Заметки автора исходного форка tijavo


> [!NOTE]
> **About this fork**
>
> The upstream project is no longer maintained, and with a current Steam client it
> could no longer pair: the TV showed "Unknown error" after entering the PIN. I made
> this fork to get IHSplay working again on my LG webOS TV.
>
> What is different from [mariotaku/ihsplay](https://github.com/mariotaku/ihsplay):
>
> - **Pairing works with current Steam.** Steam now pairs devices through a
>   PIN-masked key exchange and rejects the old method. The library (`core`) points
>   to [tijavo/ihslib](https://github.com/tijavo/ihslib), which is based on
>   [cnapolit/ihslib](https://github.com/cnapolit/ihslib), where the new pairing was
>   implemented. IHSplay stores the key negotiated with each host, so you only pair
>   once.
> - **No more frozen picture or missing sound.** A single lost network packet could
>   stall the video or audio stream until a lot of new data arrived, so an idle screen
>   stayed frozen. Stale packets are now dropped after 200 ms.
> - **Magic Remote pointer.** On webOS the remote's pointer stays visible while
>   streaming, and clicks go where the pointer is.
> - **Debug log on webOS.** Create an empty file named `debug` next to the `ihsplay`
>   executable, and the app writes its log to `ihsplay.log` in the same folder. Apps
>   started from the TV menu have no other visible output.
>
> **Streaming the whole desktop from a Linux host on Wayland:** Steam can only capture
> the game or Big Picture window by default. When you switch to another window, the
> picture freezes or the connection closes. Start Steam with `steam -pipewire` and
> confirm the screen share dialog on the host, this way you can stream the entire desktop.
>
> **Disclaimer:** The forks were vibe coded with Claude. 
> I tried to keep the code clean and maintainable, but I know some dont like slop so be aware.

```
    ______  _______       __
   /  _/ / / / ___/____  / /___ ___  __      In-Home
   / // /_/ /\__ \/ __ \/ / __ `/ / / /     Streaming
 _/ // __  /___/ / /_/ / / /_/ / /_/ /     Player
/___/_/ /_//____/ .___/_/\__,_/\__, /     For Steam
               /_/            /____/
```

IHSplay is an SDL2 based Steam Link Client, primarily targeting webOS TV
and Raspberry Pi.

The application will be providing a TV remote / gamepad friendly UI, and
low latency video / audio output, as well as generic mouse / keyboard /
gamepad support.

---

![Home UI](https://user-images.githubusercontent.com/830358/219081008-e5eb646a-76fa-4683-9869-35e3923618ce.png)

![Streaming Overlay](https://user-images.githubusercontent.com/830358/207047480-8cc96496-4fab-4a0e-8d1a-896183c54a6e.png)


Stay tuned!
