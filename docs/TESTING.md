# Контрольная сборка и проверка на LG

Статус — инструкция по унаследованному [workflow](../.github/workflows/build-test.yml). Локальный запуск пока не подтверждён.

## Сборка

В Linux или Ubuntu под WSL использовать Git, CMake, CPack, ARM webOS NDK из openlgtv/buildroot-nc4 и ares-package из webosbrew/ares-cli-rs. Для проверки пакета нужен webosbrew-ipk-verify из webosbrew/dev-toolbox-cli. Сохранить версии скачанных архивов. Ниже предполагается, что SDK распакован в /tmp, как в CI, и инструменты доступны в PATH.

~~~bash
set -e
git clone https://github.com/JuFrolov/ihsplay.git ihsplay-baseline
cd ihsplay-baseline
git switch --detach c4dcbbb38324cb73db6378561aecc0f77ed563c3
git submodule update --init --recursive
git submodule status --recursive
SDK=/tmp/arm-webos-linux-gnueabi_sdk-buildroot
"$SDK/relocate-sdk.sh"
export TOOLCHAIN_FILE="$SDK/usr/share/buildroot/toolchainfile.cmake"
./tools/webos/easy_build.sh -DCMAKE_BUILD_TYPE=Release
ls build/*.ipk
sha256sum build/*.ipk
webosbrew-ipk-verify -f markdown -d build/*.ipk
~~~

Для текущей разработки использовать dev вместо фиксированной ревизии в отдельном чистом клоне. Скрипт easy_build.sh отключает BUILD_TESTS. Успешная упаковка не подтверждает прохождение тестов.

## Перед установкой

В cmake/PackageWebOS.cmake задан org.mariotaku.ihsplay. Если оригинал уже установлен, для параллельного теста подготовить отдельный ID и проверить пути хранения данных. Для чистого телевизора использовать Developer Mode и webOS Dev Manager. На ПК включить Steam Remote Play. Записать модель телевизора, версию webOS и прошивки, версию Steam, GPU, тип сети, модель геймпада и SHA сборки.

## Проверки

| Шаг | Ожидаемый результат |
|---|---|
| Открыть приложение с включённым Steam | ПК появляется в списке |
| Отменить сопряжение и повторить с правильным PIN | Отмена возвращает в список, повтор проходит без ошибки |
| Закрыть и заново открыть приложение | Тот же ПК подключается без повторного PIN |
| Оставить Big Picture в покое на 2 минуты, затем начать игру | Изображение обновляется, звук слышен |
| Играть 30 минут, проверить стики, триггеры и кнопки | Нет зависаний и повторного ввода, звук синхронен |
| Отключить и подключить геймпад, открыть меню пультом | Управление возвращается, курсор и клики совпадают |
| Прервать сеть на клиенте и восстановить | Есть понятный выход из сессии и возможность подключиться снова |
| Трижды завершить трансляцию и начать снова | Нет зависших сессий или дублированных контроллеров |

В отчёте по каждому шагу указать «прошёл», «сбой» или «не проверен», фактический результат и способ повторить ошибку. Не публиковать PIN, ключи сопряжения, адреса домашней сети и необработанные логи.
