Стандартный модуль-парсер, написан на Lua. Необходим для получения и обработки блэклиста из источников: `zapret-info`, `rublacklist`, `antifilter`.
Зависимости: lua, luasocket, luasec, luabitop. Дополнительно, для преобразования кириллических доменов в punycode: iconv, idn-lua (https://raw.githubusercontent.com/haste/lua-idn/master/idn.lua) или idn (если не доступен idn-lua).

**1. Установка зависимостей:**

_OpenWrt >= 25.12:_

    apk update
    apk add lua luasocket luasec luabitop iconv idn

_OpenWrt <= 24.10:_

    opkg update
    opkg install lua luasocket luasec luabitop iconv idn

**2. Скачивание файлов и установка:**

_OpenWrt >= 25.12:_

    wget --no-check-certificate -O /tmp/ruantiblock-mod-lua-2.1.10-r1.apk https://raw.githubusercontent.com/gSpotx2f/packages-openwrt/master/25.12/ruantiblock-mod-lua-2.1.10-r1.apk
    apk --allow-untrusted add /tmp/ruantiblock-mod-lua-2.1.10-r1.apk
    rm /tmp/ruantiblock-mod-lua-2.1.10-r1.apk

_OpenWrt <= 24.10:_

    wget --no-check-certificate -O /tmp/ruantiblock-mod-lua_2.1.10-r1_all.ipk https://raw.githubusercontent.com/gSpotx2f/packages-openwrt/master/24.10/ruantiblock-mod-lua_2.1.10-r1_all.ipk
    opkg install /tmp/ruantiblock-mod-lua_2.1.10-r1_all.ipk
    rm /tmp/ruantiblock-mod-lua_2.1.10-r1_all.ipk

**3. Включение модуля:**

    uci set ruantiblock.config.bllist_module="/usr/libexec/ruantiblock/ruab_parser.lua"
    uci commit ruantiblock

**4. Вывод статуса:**

В выводе статуса можно увидеть используемый модуль (`BLLIST_MODULE: /usr/libexec/ruantiblock/ruab_parser.lua`):

    /usr/bin/ruantiblock status

**5. Обновление для проверки:**

    /usr/bin/ruantiblock update
