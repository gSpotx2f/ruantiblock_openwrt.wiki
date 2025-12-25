Дополнительный модуль-парсер, написан на Python3. Более экономно расходует оперативную память и, в целом, работает стабильнее чем Lua. Не использует внешних утилит для преобразования текста (iconv, idn). Предпочтителен в ситуации нехватки оперативной памяти - скорость работы ниже чем у lua-модуля, но системных ресурсов потребляет меньше, в условиях большого объёма данных.

**1. Установка зависимостей:**

_OpenWrt >= 25.12:_

    apk update
    apk add python3 python3-setuptools python3-openssl

_OpenWrt <= 24.10:_

    opkg update
    opkg install python3 python3-setuptools python3-openssl

**2. Скачивание файлов и установка:**

_OpenWrt >= 25.12:_

    wget --no-check-certificate -O /tmp/ruantiblock-mod-py-2.1.10-r1.apk https://raw.githubusercontent.com/gSpotx2f/packages-openwrt/master/25.12/ruantiblock-mod-py-2.1.10-r1.apk
    apk --allow-untrusted add /tmp/ruantiblock-mod-py-2.1.10-r1.apk
    rm /tmp/ruantiblock-mod-py-2.1.10-r1.apk

_OpenWrt <= 24.10:_

    wget --no-check-certificate -O /tmp/ruantiblock-mod-py_2.1.10-r1_all.ipk https://raw.githubusercontent.com/gSpotx2f/packages-openwrt/master/24.10/ruantiblock-mod-py_2.1.10-r1_all.ipk
    opkg install /tmp/ruantiblock-mod-py_2.1.10-r1_all.ipk
    rm /tmp/ruantiblock-mod-py_2.1.10-r1_all.ipk

**3. Включение модуля:**

    uci set ruantiblock.config.bllist_module="/usr/libexec/ruantiblock/ruab_parser.py"
    uci commit ruantiblock

**4. Вывод статуса:**

В выводе статуса можно увидеть используемый модуль (`BLLIST_MODULE: /usr/libexec/ruantiblock/ruab_parser.py`):

    /usr/bin/ruantiblock status

**5. Обновление для проверки:**

    /usr/bin/ruantiblock update
