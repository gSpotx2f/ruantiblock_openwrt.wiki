**1.  Установка https-dns-proxy:**

    opkg update
    opkg install https-dns-proxy

В процессе установки будет автоматически настроен dnsmasq, поэтому дополнительных манипуляций не требуется. По умолчанию, используются два провайдера: Google и Cloudflare, т.е. работают 2 экземпляра https-dns-proxy. Второй можно отключить удалив соответствующую секцию в `/etc/config/https-dns-proxy`. LuCI приложение (luci-app-https-dns-proxy) имеет пресеты для нескольких дополнительных провайдеров, установка:

    opkg install luci-app-https-dns-proxy


**2.  Отключение провайдерских DNS:**

    uci set network.WAN.peerdns='0'
    #Если используется PPPoE:
    uci set network.PPPoE.peerdns='0'
    uci commit network


**3.  Перехват DNS-трафика клиентов:**

Дополнительно, можно добавить правило файервола для перехвата из локальной сети трафика клиентов, которые используют сторонние DNS-серверы (различные мобильные приложения и пр.).

    uci add firewall redirect
    uci set firewall.@redirect[-1].src="lan"
    uci set firewall.@redirect[-1].src_dport="53"
    uci set firewall.@redirect[-1].target="DNAT"
    uci set firewall.@redirect[-1].dest_ip="`uci get network.lan.ipaddr|sed 's-/.*$--'`"
    uci set firewall.@redirect[-1].dest="lan"
    uci set firewall.@redirect[-1].name="dnsproxy-dns-leaks"
    uci commit firewall


**4.  Перезагрузка роутера.**

После перезагрузки можно проверить работоспособность https-dns-proxy здесь: https://dnsleaktest.com.


Раздел https-dns-proxy в руководстве OpenWrt: https://openwrt.org/docs/guide-user/services/dns/doh_dnsmasq_https-dns-proxy.
