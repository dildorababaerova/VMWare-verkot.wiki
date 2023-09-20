# VMWare kehitysympäristönä 
Mahdollistaa ns.puhtaan tietokoneen luomisen projektia varten. VMWare Poro- versiossa on myös mahdollisuus talentaa virtuaalikoneen tila, jolloin on käytettävissä kok tietokonetta koskeva historiatieto (snapshot), joka vastaa ohjelmakoodin versiohallintaa.

## VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest) se liitetään johonkin kolmesta VNWaren vakioverkosta. OLetuksena uusi kone rakennetaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan intranet-osoite. Koulussa on vakioit siten, että virtuaalikone NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muutaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikonnet toimivat suoraan kotikoneessa ilman verkkoasetusmuutoksia. Oikea tietokone eli VMWare host käyttää silloin IP-osoiteetta `192.168.196.1` ja virtuaalikone eli VMWare guest saa osoiteensa NAT- verkon DHCP-palvelemelta (Dynamic Host Configuration Protocol).  Jos se on ensimmäinen VM, se saa osoiteekseen `192.168.196.128`. Kun VM liikennöi internetiin, VMWaren NAT palvelin vaihtaaa sen IP-osoitteen oikean tietokoneen todelliseksi IP-osoitteeksi. NAT-palvelin löytyy osoiteesta `192.168.196.2`. Se toimii samalla reittiminä todelliseen lähiverkkoon.

![PerusNatreunoin](https://github.com/dildorababaerova/VMWare-verkot/assets/122268271/444f3d1c-9e6a-419b-968a-67ed7b2cd783)
