# Исследовательская Bluetooth-демка NaBTools

Это основной пример, который принимает BLE-наблюдения и показывает их через
NaWServer и WebSocket/CBOR. Собственные исходники демки собраны здесь:

| Каталог | Содержимое |
|---|---|
| `main/` | Композиция прошивки, HTTP assets и WS endpoint |
| `web/` | HTML, CSS, JavaScript, значки и их лицензии |
| `tools/pack_research.py` | Упаковка вебки в generated C++ header |
| `tools/preview_research.mjs` | Локальный preview с синтетическими данными |
| `tests/web/` | DOM, WS/CBOR и совместимость с native fixtures |
| `display/research_lcd7/` | Необязательный LVGL экран для Waveshare S3 800×480 |
| `tests/lcd7/` | Проверка и отрисовка экранного UI настоящим LVGL на компьютере |
| `platformio.ini`, `CMakeLists.txt`, `prepare.py` | Сборка примера |

Демка использует библиотечные `include/NaBTools`, `src`, `backends/espidf`.
Переиспользуемые WS/CBOR команды, поток, снимки и журнал находятся в
`integrations/research` в корне библиотеки. Это зависимости демки, а не ещё
одна вебка; они не копируются сюда вторым экземпляром.

Из корня NaBTools:

```powershell
pio run -d examples/research -e c6
pio run -d examples/research -e c6_idf61
pio run -d examples/research -e s3
pio run -d examples/research -e s3_lcd7
npm test
npm run preview
```

Профили `c6`, `s3` и `s3_lcd7` используют ESP-IDF 5.5.6, `c6_idf61` использует ESP-IDF 6.1.0.
[Подготовка SDK и инструментов](../../docs/readme_development_environment_ru.md).

Preview доступен на `http://127.0.0.1:5279/` и показывает **синтетические данные**.
Для тестов нужны fixtures от native CMake/CTest сборки в `local/native-build`.
Упаковка вебки автоматически запускается перед сборкой PlatformIO; вручную:

```powershell
python examples/research/tools/pack_research.py
```

## Wi-Fi и разметка

ESP-IDF Component Manager получает [NaWFstore](https://github.com/NaBrIks/NaWFstore)
по Git-ревизии из [main/idf_component.yml](main/idf_component.yml). Сетевой
пример использует [историческую ревизию NaWServer с HTTPD](../../docs/readme_nawserver_ru.md).
Для отдельной копии NaWServer задайте её каталог переменной `NABTOOLS_NAWSERVER_DIR`
перед конфигурацией. Lock-файл Component Manager находится в каталоге сборки
выбранного профиля.

NaWFstore читает общий `nvs/nawfstore` (слоты `cfg0`/`cfg1`, формат `NWF1`).
Профили перебираются по приоритету. Лимит добавления — 5, ранее сохранённые
списки до 8 поддерживаются. Research задаёт собственную стартовую политику
с включённой станцией без ограничения времени. HTTP и WS становятся доступны
после получения IP. При отсутствии Wi-Fi продолжают работать BLE, serial и LCD7.

Для платы без сохранённой конфигурации можно создать локальный
`main/wifi_secret.hpp` по шаблону `main/wifi_secret.example.hpp`. Профиль из
него записывается только при отсутствии сохранённой конфигурации. Сохранённый
пустой список остаётся пустым. Для уже настроенной платы заголовок не нужен.

`s3_lcd7` использует [таблицу OTA для LCD7 16 МиБ](partitions.s3_lcd7.csv)
с NVS по адресу `0x9000` размером `0x6000` и разделом `project` по адресу
`0xc00000` размером `0x400000`. Research не монтирует раздел `project`.
Перед загрузкой приложения на плату с общей разметкой сверяйте установленную
таблицу и целевой OTA-слот. `c6`, `c6_idf61` и `s3` используют прежнюю
[factory-таблицу](partitions.csv) с NVS размером `0x5000`.

При обновлении ранее собранного LCD7 сохраните старый локальный
`.pio/sdkconfig.s3_lcd7` отдельно и дайте PlatformIO создать его заново.
Новый конфиг берёт ограничения буферов Wi-Fi из `sdkconfig.s3_lcd7.defaults`.
Generated assets, локальные ключи, прошивки и журналы остаются вне Git.

Экран S3: [компоновка, границы и сборка](display/research_lcd7/README.md).
На ESP-IDF 5.5.6 NaWServer HTTPD WebSocket требует включённого
`CONFIG_HTTPD_WS_POST_HANDSHAKE_CB_SUPPORT`; это учтено в defaults примера.
