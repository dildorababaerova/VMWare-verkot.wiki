# VMWare kehitysympäristönä 
Mahdollistaa ns.puhutaan tietokoneen luomisen projektia varten. VMWare Pro- versiossa on myös mahdollisuus talentaa virtuaalikoneen tila, jolloin on käytettävissä koko tietokonetta koskeva historiatieto (snapshot), joka vastaa ohjelmakoodin versiohallintaa.

## VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest) se liitetään johonkin kolmesta VMWaren vakioverkosta. Oletuksena uusi kone rakennetaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan intranet-osoite. Koulussa on vakioitu siten, että virtuaalikone NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikonet toimivat suoraan kotikoneessa ilman verkkoasetusmuutoksia. Oikea tietokone eli VMWare host käyttää silloin IP-osoiteetta `192.168.196.1` ja virtuaalikone eli VMWare guest saa osoiteensa NAT- verkon DHCP-palvelemelta (Dynamic Host Configuration Protocol).  Jos se on ensimmäinen VM, se saa osoiteekseen `192.168.196.128`. Kun VM liikennöi internetiin, VMWaren NAT palvelin vaihtaaa sen IP-osoitteen oikean tietokoneen todelliseksi IP-osoitteeksi. NAT-palvelin löytyy osoiteesta `192.168.196.2`. Se toimii samalla reittiminä todelliseen lähiverkkoon.

![PerusNatreunoin](https://github.com/dildorababaerova/VMWare-verkot/assets/122268271/444f3d1c-9e6a-419b-968a-67ed7b2cd783)

### DHCP-palvelin (Dynamic Host Configuration Protocol)
DHCP-palvelin (Dynamic Host Configuration Protocol) on palvelu ja protokolla määrätys siitä, miten tietokone saa automattisesti toimivat IP-asetukset. VMWaren DHCP jakaa virtuaalikoneelle osoiteita väliltä 192.168.196.128-192.168.196.250. Verkkopeitteinä on oletuksena `255.255.255.0`. Sen avulla koneet saavat tiedon siitä, mikä osa IP-osoiteesta kuuluu verkko-osaan ja mikä koneosaan. 
`255`, joka on binäärimuodossa `11111111` kertoo, ettää vastaavat osoitueen 8 bittiä (octet) kuuluvat verkko-osaan. ´0´, joka on binäärimuodossa `00000000` puolestaan kertoo, että oktetti kuuluu koneosaan. Esimerkin tapauksessa koneen `192.168.196.128` IP-osoiteesta `192.168.196` kuuluu verkko-osaan eli verkon osoite on `192.168.196.0`. Koneosa osoiteesta on viimeinen octetti `128´. Tietikoneliikenteessä puhutaan okteteista, kun kyseessä on 8 bitin kokonaisuus. Tämä siksi, että eri aikoina tavun (byte) pituus on vaihtellut viidestä kahdeksaan bittiin. Koneelle ei voi koskaan antaa osoitetta, jonka koneosa on `0` tai `255`. IP-osoitetta, jossa kaikki koneosan bitit olisivat `1` -bittejä ei voi myöskään antaa koneelle. NAT-verkossa osoite `192.168.196.255` on varattu sanomien lähettämiseen verkkon kaikille koneille. Osoitetta kutsutaan suunnatuksi levitysosoitteksi (directed broadcast address). IP-osoite `255.255.255.255` on puolestaan yleislevitysosoite (broadcast adress) jolla paketin voi lahetää kaikkien verkkojen kaikille koneille. Jokaisen reittimen ja palomurin tehtävä on suodattaa nämä yleslevitysosoitteella varustetut paketit.
Nykyisin ei ole tarvetta jakaa verkko- ja koneosaa pisteen kohdalta (8 bitin välein), vaan jakaminen voidaan tehdä vapaasti välillä 2-30 bittiä. Tällöin puhutaan ns. CIDR-merkkinästä (Classless Inter Domain Routing) tai luokattomista IP-osoitteista. Maski määritellään verkko osaan kuluvien bittien määrän perusteella, virtuaalikoneemme tapauksessa se olisi `192.168.196.128/24`.

DHCP- palvelin antaa koneelle, joilla ei ole kiinteästi määriteltyjä IP-asetuksia, tarvittavat tiedot lähiverkko- ja internetliikennettä varten. Perustiedot ovat:
* IP-osoite
* siihen liityvä verkkopeite
* lähimmän rettitimen (default gateway, oletusyhdyskäytävä), jonka kautta pääsee omasta lähiverkosta ulos, IP-osoite
* nimipalvelimen, josta saadaan tieto kohdekoneen nimeä vastaavasta IP-osoitteesta, IP-osoite
* muita tietoja, kuten toimialueen (domain) nimen ja asetusten maksimikäyttöajan
DHCP-palvelin antaa asetukset aina määräajaksi käyttöön. Kun ouolet määräajasta on kuulunut, DHCP-asiakas pyytää jatkoaikaa. Jos palvelimen asetuksia ei ole muutettu, se myöntää lisää käyttöaikaa. Jos muutoksia on tehty, asiakas joutuu pyytämään itselleen uudet asetukset.


Esimerkkejä verkkopeiteistä
| IP-osoite |Perinteinen maski | CIDR-maski | Verkko-osa (net) | Kone-osa (host) | Max konemäärä/verkko
|---|---|---|---|---|---|
192.168.196.128 | 255.255.255.0 | 24 | 192.168.196 | 128 |
172.16.184.250 | 255.255.0.0 | 16 | 172.16. | 184.250 |
10.54.27.144 | 255.0.0.0 | 8 | 10 | 54.27.144 | 16 miljoonaa

### Luokkalliset ja luokkattomat osoitteet

Alunperin verkkopeitettä ei tarvittu, vaan IP-osoitteen ensimmisestä oktetista voitiin päätellä verkko- ja koneosien välinen raja. Kyseessä ovat ns. luokkalliset osoitteet (class based addressing scheme).
*A-luokka 1-127  16 miljonnaa konetta / verkko, järjetön määrä yhteen verkkoon
*B-luokka 128-191, 65 tuhatta konetta / verkko, edelleen liian suur määrä koneita yhteen verkkoon
*C-luokka 192-223, 254 konetta / verkko, useimille suuryritykselle liian pieni
*D-luokka 224-239, ryhmälähetysosoitteet (multicast group)
*E-luokka 240 -255, kokeilut ja kehitysprojektit (experimental)
> 😄 Ja ymmärsivät aikoinaan varata oman koneen sisäiseen liikenteeseen viimeisen A-luokan. Windows-koneiden reititystaulussa ohjataan kaikki 127-alkuisiin osoitteisiin liikenteen yhteen **loopback** -osoitteeseen 127.0.0.1 eli vedettiin 16 miljoonaa osoitetta kankkulakaivoon.
Jos verkko- ja kone osan raja on muodostettu muuten kuin 8 bitin välein, kysessä on luokaton osoite. Esimerkiksi voimme yhdistää kaksi peräkkäistä C- luokan osoitesarjaa yhdeksi n. 500 koneen verkoksi muuttamalla maskiä:
Alkuperäiset C-luokat 192.168.2.0/24 ja 192.168.3.0/24 voidaan yhdistää verkoksi 192.168.2.0/23. Desimaalimaskiksi tulisi tässä tapauksessa 255.255.254.0 Verkon osoite olisi nyt 192.168.2.0 ja levitysosoite 192.168.3.255 Joissakin ohjelmistossa ei kuitenkaan voi käyttää osoitteita 192.168.3.0, vaikka ne ovat standardin mukaisesti toimivia osoitteita. 

Toinen tyyppillinen tilanne on minimikokoisen verkon luominen kodin ja operattoriverkon välille. Siinä on 4 osoitetta: verkon osoite, verko levitysosoite sekä osoite ADSL-reitittimelle ja sen vastinparille operatorin päätekeskuksessa. CIDR-maski on `/30` ja desimaalimaski `255.255.255.252`. Todellisuudessa sekä osoite että maski ovat 32-bittisiä binäärilukuja. Maskissa oleva 1-bitti kertoo, että vastaava bitti osoitteesta kuuluu osoitteen verkko-osaan, 0-bitti taas kertoo sen kuluvan koneosaan.

Esim.`/30`, `255.255.255.252` maski on todellisuudessa `11111111111111111111111111111100`. Maskissa ei voi olla nollia ykkösten välissä, eikä viimeinen bitti voi olla 1.
### Yksityiset ja julkiset osoitteet
Yksityisiä (private, intranet) osoitteita ei omista kukaan, vaan kaikki halukkaat voivat käyttää niitä omien sisäisten verkkojensa laitteissa. Tästä syystä niillä ei voi suoraan käydä internet-liikkennettä, vaan ne on vaihdetttava NAT-palvelussa julkisiksi IP-osoitteiksi (public,internet). Julkiset IP-osoiteet on ostettava ja rekisteröitävä niitä käytävälle organisaatiolle. Myös yksityishenkilö voi ostaa itselleen osoitteen. Käytänössä yksityishenkilö käyttä oman operatorinsa julkista IP-osoitetta. Se voi olla muuttumaton (kiinteä, static)tai muutuva (dynaminen), jolloin se saadaan operaattorin DHCP-palvelimelta.

Yksityiset osoitteet:
* A-luokka 10.0.0/8
* B-luokka 172.16.0.0/16- 172.31.0.0/16 (16 kpl à 65 000 konetta)
* C-luokat 192.168.0.0/24 -192.168.255.0/24 (256 kpl à 250 konetta)

### DNS-palvelin
Domain Name Services on koko internetin kattava hajautettu tietokanta, josta löytyvät verkkojen ja koneiden nimet ja niita vastaavat IP-osoiteet. Jokaisella internetiin näkyvällä verkolla pitää ollla DNS-palvelin, joka tuntee tämän verkon koneiden nimet ja IP-osoitteet. DNS-palvilimen ei tarvitse olla fyysisesti samassa verkossa, vaan se voi ostaa palveluna omalta operaattorilta. Yleensä organisaatiot asentavat DNS-palvelimen myös sisäisiin verkoihinsa, joiden ei haluta näkyvän internetiin. Tähän tarkoitukseen luodaan verkkotyypi, joka ei sisältyy internetin hierarkiaan, esim. `.intra` tai `local`.
#### Domain-nimet
Internetissä käytetään ns.hierarkkisia nimiä, jotka nimeävät yleensä koneen, omistavan organisaation ja verkon tyypin. Esim. `ww.raseko.fi` DNS nimessä www koneen nimi, raseko on organisaation nimi ja verkon tyypi on kansallinen (Suomalainen) verkko. Nimi voidaan muodostaa myös pidemmäksi tai lyhyemmäksi, esim. `www.europe.bigcompany.com`, jossa on mukana organisaanioyksikkö (OU) europe tai lyhyemmäksi esim. `www.fi`, jossa on organisaatio (www) ja verkon tyyppi. Koneet rekisteröidään omaan DNS-palvelimeen osoitetietueina (A-record IPv4:ssä AAAA-record IPv6:ssa). A-tietue näyttää seuraavalta `postgres1 IN A 192.168.196.10` tietue sijaitsee tietokannassa vyöhykkeessä (zone) `tivi20oa.intra`. Täällä rakenteella voidaan selvitää koneen `postgres.tivi20oa.intra` IP-osoite.

### NAT-palvelin
NAT-palvelin muuttaa lähiverkon sisällä käytettävät uyksityiset IP-osoiteet julkiseksi IP-osoitteiksi dilloin, kun lähiverkosta liikennöidään internetiin. Monissa organisaatioissa palvelua käytetään myös omien sisäisten lähiverkkojen välillä liikennöitäessä. Palvelua käytetään IPv4 osoitteiden kanssa, koska niitä ei riitä enää kaikille maailmaan internettiin liitetyille koneille. IPv6, jossa osoitteessa on 128 bittiä, ei käytä NAT-palvelua.

![YksityinenJulkinen](https://github.com/dildorababaerova/VMWare-verkot/assets/122268271/38a8ae67-3409-4414-88a5-5226b15669bf)

 
