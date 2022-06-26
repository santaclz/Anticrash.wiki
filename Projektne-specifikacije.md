## Namen
Namen tega projekta je pridobivanje znanja na področju umetne inteligence z razvojem sistem za avtonomno vožnjo avtomobila v simuliranem okolju Carla, z možnostjo kasnejšega premika na fizičen model (majhen avto na električen pogon).

## Skupine uporabnikov
Projekt je namenjen za vse, ki se zanimajo za uporabo oz. nadgradnjo delov oz. celotnega projekta. Ker je trenutno projekt v nekončanem stanju, ni primeren za kakršnokoli uporabo izven testiranja. Skupine uporabnikov bi naj bile seznanjene z delovanjem simulatorja Carla, pojmi ter delovanjem umetne inteligence, programskim jezikom Python, obdelavo 2D signalov ter spletnim programiranjem (client-server).

## Problemi
Glavni problemi avtonomne vožnje v simuliranem okolju:
* Vzpostavitev simuliranega okolja
* Komuniciranje z simulatorjem
* Interpretiranje in obdelava pridobjenih podatkov, da lahko tvorimo "odogovor"
* Pokritje čim več področij avtonomne vožnje (pas, ovire, hitrost, prometna pravila, itd...)
* Testiranje rešitve pod raznimi pogoji
* Odločanje glede na pridobljenih informacijah
* Verificiranje kvalitete informacij
* Robni primeri
* Upoštevanje večje slike (lokacija, vreme, čas, itd..)

## Zajem projekta
Projekt zajema kontroliranje avtomobila, uporabo simulatorja (vzpostavitev streržnika, povezovanje na strežnik ter pridobivanje, manipuliranje in pošiljanje podatkov med strežnikom in odjemalcem).

## Opis rešitve
Projekt trenutno rešuje naslednje probleme:
* Vzpostavitve okolja (Carla)
* Kominiciranje z simulatorjem (preko Vozlišča)
* Interpretacija ter obdelava pridobljenih podatkov za tvorjenje odgovora
* Zaznavanje cestišča (vozni deli, prepoznavanje črt na cesti ter ločenje med voznimi pasovi)
* Zaznavanje semaforjev ter njihovega stanja (barva luči)
* Zaznavanje vozil ter merjenje razdalje do vozila pred nami
* Izbira "glavnega" semaforja izmed večih
* Sprejemanje odločanja o zaviranju / pospeševanju glede na stanje barve glavnega semaforja
* Prepoznavanje stanja na cestišču (potreba po obračanju levo / desno za ohranjanje stanja v pasu)
* Merjenje razdalje vozila, katero je pred nami

Naštete rešitve smo reševali z:
* Pomočjo uporabe python API-ja simulatorja Carla
* Uporaba raznih podatkovnih tipov za manipuliranje z podatki (npr. numpy, pandas)
* Uporaba naučenih nevronskih mrež za razpoznavanje cestišča ter objektov z slike
* Uporaba tehnik obdelave signalov za manipuliranje s podatki ter izločevanje potrebnih informacij s podatkov
* Tvorjenjem logike glede na parametre, ki jih določajo pridobljeni podatki

## Funkcionalne ter sistemske zahteve
Projekt zahteva naslednjo programsko opremo za delovanje:
* Nameščen simulator Carla
* Nameščen programski jezik Python z vsemi potrebnimi moduli
* Nameščen Pytorch

Zahtevana strojna oprema:
* Računalnik, ki je sposoben zagona vseh potrebnih stvari naenkrat
* Po možnosti operacijski sistem Linux (ves razvoj in testiranje je bilo izvedeno izključno v Linux)