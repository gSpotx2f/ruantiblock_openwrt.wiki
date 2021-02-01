Дополнительный модуль-парсер, написан на Python3. Более экономно расходует оперативную память и, в целом, работает стабильнее чем Lua. Не использует внешних утилит для преобразования текста (iconv, idn). Предпочтителен в ситуации нехватки оперативной памяти - скорость работы почти такая же как у lua-модуля, но системных ресурсов потребляет меньше, в условиях большого объёма данных...

**1. Установка зависимостей:**

    opkg update
    opkg install python3 python3-setuptools python3-openssl

**2. Скачивание файлов и установка прав доступа:**

    wget --no-check-certificate -O /tmp/ruantiblock-mod-py_0.9.0-1_all.ipk https://raw.githubusercontent.com/gSpotx2f/ruantiblock_openwrt/master/packages/19.07/ruantiblock-mod-py_0.9.0-1_all.ipk
    opkg install /tmp/ruantiblock-mod-py_0.9.0-1_all.ipk
    rm /tmp/ruantiblock-mod-py_0.9.0-1_all.ipk

**3. Включение модуля:**

    uci set ruantiblock.config.bllist_module="/usr/bin/ruab_parser.py"
    uci commit ruantiblock

**4. Вывод статуса:**

В выводе статуса можно увидеть используемый модуль (`BLLIST_MODULE: /usr/bin/ruab_parser.py`):

    /usr/bin/ruantiblock status

**5. Обновление для проверки:**

    /usr/bin/ruantiblock update
