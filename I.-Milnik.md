# IS pre organizáciu Gumkáči - Fitness centrum
![logo](https://user-images.githubusercontent.com/36454856/53507045-76ea3f00-3ab7-11e9-98ae-3719440f98c4.jpg)

## Organizačná štruktúra tímu

Náš tím je zložený zo štyroch členov, kde každý jednotlivý člen má vymedzené úlohy, ktoré vykonáva vždy po dohode s teamleaderom a zvyšnými členmi tímu. Všetci členovia tímu svoje návrhy riešení konzultujú s ostatnými členmi, s ktorými sa dospeje k finálnemu riešeniu.

| Meno a priezvisko | Pozícia |  Podiel na 1. miľníku| Podiel na 2. miľníku|  Podiel na 3. miľníku|   
| --- | --- | --- | --- | --- |
| Bc. Marek Jalč | Teamleader | 25 %| - | - |
| Bc. Michal Illés | Člen | 25 %| - | - |
| Bc. Jozef Kilik | Člen | 25 %| - | - |
| Bc. Petra Baxová | Člen | 25 %| - | - |

Komunikácia medzi členmi prebieha prostredníctvom sociálnej siete Facebook, kde bol zriadený skupinový chat, prostredníctvom ktorého sa posielajú správy alebo prijímajú hovory. Tím sa pravidelne stretáva a prostredníctvom brainstormingu sa tvoria nové nápady a riešia problémy.

# 1 Špecifikácia programového systému
## 1.1 Úvod k špecifikácií funkcií IS

Dokument opisuje základnú špecifikáciu informačného systému určeného pre fiktívne fitness centrum **Gumkáči**. V dokumente charakterizujeme význam, prečo je vhodné vytvoriť takýto IS, akým spôsobom bude celý produkt fungovať a aké funkcie v ňom budú implementované. Opis zahŕňa aj charakteristiku používateľov, ktorým má IS slúžiť, a ich špecifické požiadavky.

### 1.1.1 Zámer

Účelom produktu je správa informačného systému fitness centra Gumkáči. Táto organizácia má svojich členov, ktorí pravidelne navštevujú fitness centrum. Každý člen platí za členstvo poplatok.
Fitness centrum poskytuje možnosť mesačného členstva v hodnote 20 € alebo PREMIUM členstva v hodnote 60 €, vďaka ktorému si môže člen prísť kedykoľvek do centra a zarezervovať si rôznych špecialistov - poskytovateľov (tréner, fyzioterapeut, výživový poradca), ktorí mu pomáhajú s jeho plánom cvičenia. Rezervácia poskytovateľov je zahrnutá v členstve PREMIUM, člen s bežným členstvom si za rezerváciu pripláca samostatne. Centrum taktiež ponúka štvrťročné, polročné a ročné predplatenie oboch členstiev. Používateľom tak bude produkt slúžiť na evidenciu poskytovateľov, poskytovaných úkonov, členov fitness centra. Okrem toho bude schopný vytvárať pre manažéra fitness centra rozličné reporty. Všetko bude v prehľadnom, jednoducho ovládateľnom používateľskom rozhraní vo forme webovej aplikácie.

### 1.1.2 Oblasť nasadenia

Produkt bude primárne slúžiť poskytovateľom, recepčným, ktorí pracujú s dátami o členoch fitness centra a poskytovateľoch, a manažérom. Potrebné je zabezpečiť, aby IS bol pre používateľov ľahko ovládateľný. Produkt bude slúžiť na správu dát vo fitness centre Gumkáči, ktorá zahŕňa dáta o zákazníkoch, poskytovateľoch, a o poskytovaných a vykonaných službách a poplatkoch za ne. Ďalej bude produkt schopný vytvárať reporty dôležité pre manažérov, ale aj samotných poskytovateľov. Pri menších úpravách by bolo možné softvér použiť aj v ďalších fitness centrách.

## 1.2 Všeobecný prehľad

### 1.2.1 Prostredie nasadenia produktu, perspektíva

Produkt je určený pre prostredie správy dát fitness centra Gumkáči, a to pre operátorov systému (recepčný), poskytovateľov, avšak po drobných úpravách môže slúžiť aj v iných centrách. Produkt bude prispôsobiteľný potrebám a požiadavkám zákazníka.

### 1.2.2 Funkcie produktu

Produkt bude určený na spravovanie databázy členov centra, poskytovateľov a dostupných služieb. Ďalej bude obsahovať dáta o evidencii jednotlivých poskytnutých služieb konkrétnym poskytovateľom pre konkrétneho člena a produkt bude slúžiť aj na vytváranie reportov pre jednotlivých poskytovateľov, členov, ako aj pre manažérske účely. Mal by mať prehľadné, jednoducho ovládateľné grafické rozhranie (GUI), ktoré musí podporovať vyhľadávanie v databázach. 

Softvér obmedzuje prístup k citlivým informáciám jednotlivých skupín. Údaje o členoch centra a poskytovateľoch môže meniť iba operátor. Údaje o poskytnutej službe môže vkladať len poskytovateľ. Manažér môže v systéme zobraziť report kedykoľvek vrámci týždňa.

### 1.2.3 Charakteristika používateľov produktu
Produkt bude určený primárne pre poskytovateľov a manažérov, čiže pre osoby schopné pracovať s informačnými a databázovými systémami, a pre operátora, ktorý  spravuje informačný systém.
Každý používateľ softvéru dostane na základe svojho postavenia prihlasovacie meno a heslo priradené k jeho používateľskému kontu. Každé používateľské konto bude zaradené do príslušnej používateľskej role, na základe ktorej bude mať sprístupnené určité funkcie softvéru.

## 1.3 Špecifické požiadavky

### 1.3.1 Funkčné požiadavky

### A)	Používateľom je operátor
* Operátor je jediná osoba, ktorá má právomoci na prácu s údajmi o členoch centra, o poskytovateľoch a o službách. Systém mu po prihlásení zobrazuje ponuku Administrácie člena, poskytovateľa a služby, ktoré po výbere umožňujú nasledujúce možnosti:
* a) Administrácia člena
  * Zobraziť člena
  * Pridať člena
  * Upraviť člena
  * Aktualizovať členstvo
* b) Administrácia poskytovateľa
  * Zobraziť poskytovateľa
  * Pridať poskytovateľa
  * Upraviť poskytovateľa
* c) Administrácia služby
  * Zobraziť službu
  * Pridať službu
  * Upraviť službu
* Operátor po kliknutí na konkrétne možnosť vykoná požadovanú akciu, ktorá sa do IS uloží.
* Používateľ musí mať pri vkladaní alebo úprave vyplniť všetky atribúty v správnom formáte, inak ho systém upozorní, aby vyplnil všetky povinné údaje.

### B) Používateľom je poskytovateľ
* Osoba prihlásená ako poskytovateľ bude mať právomoc vkladať do systému záznamy o poskytnutých službách. Vkladať záznam o poskytnutej službe je možné len platným členom centra, ktorých mu automaticky ponúka systém na výber.
* Do systému pri vkladaní poskytnutej služby bude načítaný jeho kód (číslo prihláseného poskytovateľa).
* Poskytovateľ vyberie číslo člena centra z ponuky a rovnako vyberie kód služby.
* Pre údaje o službách si môže v systéme zobraziť zoznam úkonov.
* Poskytovateľ si môže kedykoľvek v priebehu týždňa zobraziť svoj report všetkých poskytnutých služieb za predchádzajúci týždeň (od minulého pondelka 00:00 do minulého piatku 23:59) spolu s počtom konzultácií a so sumou, ktorá mu má byť vyplatená.

### C) Používateľom je manažér
* Osoba prihlásená ako manažér si v systéme môže kedykoľvek v najbližšom pracovnom týždni zobraziť sumárny report. Manažér tento systémom vygenerovaný report dostáva po uplynutí týždňa (v sobotu o 00:00). Tento report obsahuje zoznam s každým poskytovateľom, ktorému má byť za týždeň zaplatené, celkový počet poskytnutých konzultácií jednotlivými poskytovateľmi a celkovú sumu poplatkov, ktoré treba každému z nich za uplynulý týždeň zaplatiť.
* Okrem sumárneho reportu si môže prihlásený manažér kedykoľvek v priebehu týždňa zobraziť nasledujúce reporty:
  * report pre ľubovoľného vybraného poskytovateľa
  * report pre ľubovoľného vybraného člena centra

### 1.3.2 Nefunkčné požiadavky

Podmienkou fungovania softvéru je bezproblémová funkčnosť aj na menej výkonných počítačoch. Na základe tejto požiadavky je softvér vytvorený ako webová aplikácia, kde je potrebné pripojenie na internet a webový prehliadač podľa nasledujúcich požiadaviek:
* Verzia prehliadača:
  * Chrome 69.0.3497 a vyššie
  * Mozilla Firefox v. 63.0 a vyššie
  * Internet Explorer v10 a vyššie
  * Microsoft Edge v42.17134 a vyššie
* Požiadavky na funkčnosť softvéru v prehliadači:
  * HTML 5
  * Java SE 11 alebo vyššie
## 1.4 Use case
## 1.4.1 Use case model
![sin2_usecase_1milnik](https://user-images.githubusercontent.com/36454856/53508372-e82af180-3ab9-11e9-9630-ae25420f55a7.jpg)

## 1.4.2 Use Case scenáre
| Use Case:| Administrácia člena |
| --- | --- | 
| Stručný opis:  | Pridanie/úprava/zobrazenie/aktualizovanie členstva členov v databáze | 
| Aktéri:  | Operátor | 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: | Prihlásenie sa do systému ako Operátor | 
| Hlavný scenár: | 1. Operátor si vyberie z ponuky možnosť „Administrácia člena“ |
| | 2.	Systém zobrazí operátorovi ponuku s možnosťami „Pridať člena“, „Upraviť člena“,  „Zobraziť člena“ a „Aktualizovať členstvo“  |
| | 3.	a) Operátor vyberie možnosť „Pridať člena“|
| |     b) Operátor vyberie možnosť „Upraviť člena“, systém následne zobrazí operátorovi ponuku všetkých členov a ich čísel a operátor si z ponuky vyberie člena, ktorého chce upraviť|
| |     c) Operátor vyberie možnosť „Zobraziť člena“, systém následne zobrazí operátorovi ponuku všetkých členov a ich čísel a operátor si z ponuky vyberie člena, ktorého chce zobraziť |
| |     d) Operátor vyberie možnosť  „Aktualizovať členstvo“ , systém následne zobrazí operátorovi ponuku všetkých neaktívnych členov a ich čísel a operátor si z ponuky vyberie člena, ktorého členstvo chce aktualizovať |
| | 4.	a) Systém zobrazí operátorovi formulár pre pridanie člena s možnosťou výberu typu a dĺžky členstva|
| | b) Systém zobrazí operátorovi formulár s načítanými aktuálnymi údajmi vybraného člena|
| | c) Systém zobrazí operátorovi výpis podrobností vybraného člena|
| | d) Systém zobrazí údaje o členovi a možnosť výberu zmeny typu, dĺžky a platnosti členstva |
| | 5.  a) Operátor vyplní všetky povinné polia vo formulári a potvrdí odoslanie formulára|
| | b) Operátor upraví potrebné údaje o vybranom členovi a potvrdí odoslanie formulára |
| |d) Operátor vyberie typ, dĺžku a platnosť členstva a potvrdí odoslanie formulára |
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí výpis všetkých členov|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí výpis všetkých členov|
|  | d) Systém uloží zmeny do databázy členov a zobrazí výpis všetkých členov |
|Výstupné podmienky: | Zaevidované:|
| | a)	rozšírenie databázy členov o nový záznam|
| | b)	aktualizácia člena v databáze|
| | d)	Aktualizované členstvo v databáze členov|
|Alternatívne scenáre: | V bode 5a:|
|| A)	Ak operátor nezadá všetky povinné polia, systém mu vypíše „Vyplňte všetky povinné polia!“ a vráti ho do bodu 4a.|
|| B)	Ak operátor zadá číslo člena iné ako 9-miestne číslo, systém mu vypíše „Číslo člena nezodpovedá stanovenej dĺžke! Vložte 9 číslic“ a vráti ho do bodu 4a.|
|| C)	Ak číslo člena obsahuje iné znaky ako čísla, systém mu vypíše „Číslo člena nesmie obsahovať iné znaky ako čísla“ a vráti ho do bodu 4a.|
|| D)	Ak meno člena je dlhšie ako 25 znakov, systém mu vypíše „Meno člena nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4a.“|
|| E)	Ak meno člena obsahuje iné znaky ako písmená, systém mu vypíše „Meno člena nemôže obsahovať iné znaky ako písmená!“ a vráti ho do bodu 4a.|
|| F)	Ak ulica člena je dlhšia ako 25 znakov, systém mu vypíše „Ulica člena nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4a.|
|| G)	Ak PSČ člena je dlhšie ako 5 znakov, systém mu vypíše „PSČ nezodpovedá stanovenej dĺžke! Vložte 5 čísel.“ a vráti ho do bodu 4a.|
|| H)	Ak PSČ člena obsahuje iné znaky ako čísla, systém mu vypíše „PSČ člena nesmie obsahovať iné znaky ako čísla.“ a vráti ho do bodu 4a.|
|| I)	Ak mesto člena je dlhšie ako 25 znakov, systém mu vypíše „Mesto člena nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4a.|
| | V bode 5b:|
|| A)	Ak operátor nezadá všetky povinné polia, systém mu vypíše „Vyplňte všetky povinné polia!“ a vráti ho do bodu 4b.|
|| B)	Ak operátor zadá číslo člena iné ako 9-miestne číslo, systém mu vypíše „Číslo člena nezodpovedá stanovenej dĺžke! Vložte 9 číslic“ a vráti ho do bodu 4b.|
|| C)	Ak číslo člena obsahuje iné znaky ako čísla, systém mu vypíše „Číslo člena nesmie obsahovať iné znaky ako čísla“ a vráti ho do bodu 4b.|
|| D)	Ak meno člena je dlhšie ako 25 znakov, systém mu vypíše „Meno člena nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4b.“|
|| E)	Ak meno člena obsahuje iné znaky ako písmená, systém mu vypíše „Meno člena nemôže obsahovať iné znaky ako písmená!“ a vráti ho do bodu 4b.|
|| F)	Ak ulica člena je dlhšia ako 25 znakov, systém mu vypíše „Ulica člena nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4b.|
|| G)	Ak PSČ člena je dlhšie ako 5 znakov, systém mu vypíše „PSČ nezodpovedá stanovenej dĺžke! Vložte 5 čísel.“ a vráti ho do bodu 4b.|
|| H)	Ak PSČ člena obsahuje iné znaky ako čísla, systém mu vypíše „PSČ člena nesmie obsahovať iné znaky ako čísla.“ a vráti ho do bodu 4b.|
|| I)	Ak mesto člena je dlhšie ako 25 znakov, systém mu vypíše „Mesto člena nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4b.|

| Use Case:| Administrácia poskytovateľov |
| --- | --- | 
| Stručný opis:  | Pridanie/úprava/zobrazenie poskytovateľov v databáze | 
| Aktéri:  | Operátor | 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: | Prihlásenie sa do systému ako Operátor | 
| Hlavný scenár: | 1. Operátor si vyberie z ponuky možnosť  „Administrácia poskytovateľa“ |
| | 2.	Systém zobrazí operátorovi ponuku s možnosťami „Pridať poskytovateľa“, „Upraviť poskytovateľa“ a „Zobraziť poskytovateľa“|
| | 3.	a) Operátor vyberie možnosť „Pridať poskytovateľa“|
| |     b) Operátor vyberie možnosť „Upraviť poskytovateľa“, systém následne zobrazí operátorovi ponuku všetkých poskytovateľov a ich čísel a operátor si z ponuky vyberie poskytovateľa, ktorého chce upraviť|
| |     c) Operátor vyberie možnosť „Zobraziť poskytovateľa“, systém následne zobrazí operátorovi ponuku všetkých poskytovateľov a ich čísel a operátor si z ponuky vyberie poskytovateľa, ktorého chce zobraziť |
| | 4.	a) Systém zobrazí operátorovi formulár pre pridanie poskytovateľa|
| | b) Systém zobrazí operátorovi formulár s načítanými aktuálnymi údajmi vybraného poskytovateľa|
| | c) Systém zobrazí operátorovi výpis podrobnosti vybraného poskytovateľa|
| | 5.  a) Operátor vyplní všetky povinné polia vo formulári a potvrdí odoslanie formulára|
| | b) Operátor upraví potrebné údaje o vybranom poskytovateľovi a potvrdí odoslanie formulára |
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí výpis všetkých poskytovateľov|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí výpis všetkých poskytovateľov|
|Výstupné podmienky: | Zaevidované:|
| | a)	Rozšírenie databázy poskytovateľov o nový záznam|
| | b)	Aktualizácia poskytovateľa v databáze|
|Alternatívne scenáre: | V bode 5a:|
|| A)	Ak operátor nezadá všetky povinné polia, systém mu vypíše „Vyplňte všetky povinné polia!“ a vráti ho do bodu 4a.|
|| B)	Ak operátor zadá číslo poskytovateľa iné ako 9-miestne číslo, systém mu vypíše „Číslo poskytovateľa nezodpovedá stanovenej dĺžke! Vložte 9 číslic“ a vráti ho do bodu 4a.|
|| C)	Ak číslo poskytovateľa obsahuje iné znaky ako čísla, systém mu vypíše „Číslo poskytovateľa nesmie obsahovať iné znaky ako čísla“ a vráti ho do bodu 4a.|
|| D)	Ak meno poskytovateľa je dlhšie ako 25 znakov, systém mu vypíše „Meno poskytovateľa nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4a.|
|| E)	Ak meno poskytovateľa obsahuje iné znaky ako písmená, systém mu vypíše „Meno poskytovateľa nemôže obsahovať iné znaky ako písmená!“ a vráti ho do bodu 4a.|
|| F)	Ak ulica poskytovateľa je dlhšia ako 25 znakov, systém mu vypíše „Ulica poskytovateľa nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4a.|
|| G)	Ak PSČ poskytovateľa je dlhšie ako 5 znakov, systém mu vypíše „PSČ nezodpovedá stanovenej dĺžke! Vložte 5 čísel.“ a vráti ho do bodu 4a.||
|| H)	Ak PSČ poskytovateľa obsahuje iné znaky ako čísla, systém mu vypíše „PSČ poskytovateľa nesmie obsahovať iné znaky ako čísla.“ a vráti ho do bodu 4a.|
|| I)	Ak mesto poskytovateľa je dlhšie ako 25 znakov, systém mu vypíše „Mesto poskytovateľa nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4a.|
| | V bode 5b:|
|| A)	Ak operátor nezadá všetky povinné polia, systém mu vypíše „Vyplňte všetky povinné polia!“ a vráti ho do bodu 4b.|
|| B)	Ak operátor zadá číslo poskytovateľa iné ako 9-miestne číslo, systém mu vypíše „Číslo poskytovateľa nezodpovedá stanovenej dĺžke! Vložte 9 číslic“ a vráti ho do bodu 4b.|
|| C)	Ak číslo poskytovateľa obsahuje iné znaky ako čísla, systém mu vypíše „Číslo poskytovateľa nesmie obsahovať iné znaky ako čísla“ a vráti ho do bodu 4b.|
|| D)	Ak meno poskytovateľa je dlhšie ako 25 znakov, systém mu vypíše „Meno poskytovateľa nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4b.|
|| E)	Ak meno poskytovateľa obsahuje iné znaky ako písmená, systém mu vypíše „Meno poskytovateľa nemôže obsahovať iné znaky ako písmená!“ a vráti ho do bodu 4b.|
|| F)	Ak ulica poskytovateľa je dlhšia ako 25 znakov, systém mu vypíše „Ulica poskytovateľa nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4b.|
|| G)	Ak PSČ poskytovateľa je dlhšie ako 5 znakov, systém mu vypíše „PSČ nezodpovedá stanovenej dĺžke! Vložte 5 čísel.“ a vráti ho do bodu 4b.|
|| H)	Ak PSČ poskytovateľa obsahuje iné znaky ako čísla, systém mu vypíše „PSČ poskytovateľa nesmie obsahovať iné znaky ako čísla.“ a vráti ho do bodu 4b.|
|| I)	Ak mesto poskytovateľa je dlhšie ako 25 znakov, systém mu vypíše „Mesto poskytovateľa nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4b.|

| Use Case:| Administrácia služieb |
| --- | --- | 
| Stručný opis:  | Pridanie/úprava/zobrazenie služieb v databáze| 
| Aktéri:  | Operátor | 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: | Prihlásenie sa do systému ako Operátor | 
| Hlavný scenár: | 1. Operátor si vyberie z ponuky možnosť  „Administrácia služby“ |
| | 2.	Systém zobrazí operátorovi ponuku s možnosťami „Pridať službu“, „Upraviť službu“ a „Zobraziť službu“|
| | 3.	a) Operátor vyberie možnosť „Pridať službu“|
| |     b) Operátor vyberie možnosť „Upraviť službu“, systém následne zobrazí operátorovi ponuku všetkých služieb a ich kódov a operátor si z ponuky vyberie službu, ktorú chce upraviť|
| |     c) Operátor vyberie možnosť „Zobraziť službu“, systém následne zobrazí operátorovi ponuku všetkých služieb a ich kódov a operátor si z ponuky vyberie službu, ktorú chce zobraziť |
| | 4.	a) Systém zobrazí operátorovi formulár pre pridanie služby|
| | b) Systém zobrazí operátorovi formulár s načítanými aktuálnymi údajmi vybranej služby|
| | c) Systém zobrazí operátorovi výpis podrobnosti vybranej služby|
| | 5.  a) Operátor vyplní všetky povinné polia vo formulári a potvrdí odoslanie formulára|
| | b) Operátor upraví potrebné údaje o vybranej službe a potvrdí odoslanie formulára |
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí výpis všetkých služieb|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí výpis všetkých služieb|
|Výstupné podmienky:  | Zaevidované:| 
| |a)	Rozšírenie databázy služieb o nový záznam | 
| | b)	Aktualizácia služby v databáze| 
|Alternatívne scenáre:| V bode 5a:| 
| | A)	Ak operátor nezadá všetky povinné polia, systém mu vypíše „Vyplňte všetky povinné polia!“ a vráti ho do bodu 4a.| 
| | B)	Ak operátor zadá kód služby iný ako 6-miestne číslo, systém mu vypíše „Kód služby nezodpovedá stanovenej dĺžke! Vložte 6 číslic.“ a vráti ho do bodu 4a.| 
| |C)	Ak kód služby obsahuje iné znaky ako čísla, systém mu vypíše „Kód služby nesmie obsahovať iné znaky ako čísla.“ a vráti ho do bodu 4a.| 
| | D)	Ak názov služby je dlhší ako 25 znakov, systém mu vypíše „Názov služby nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4a.| 
| | E)	Ak názov služby obsahuje iné znaky ako písmená, systém mu vypíše „Názov služby nemôže obsahovať iné znaky ako písmená!“ a vráti ho do bodu 4a.| 
| | F)	Ak poplatok za službu obsahuje iné znaky ako čísla a desatinnú čiarku, systém mu vypíše „Poplatok za službu nesmie obsahovať iné znaky ako čísla a desatinnú čiarku.“ a vráti ho do bodu 4a.| 
| | G)	Ak poplatok za službu je rovný nule alebo väčší ako 999,99 €, systém mu vypíše „Zadali ste nesprávny poplatok!“ a vráti ho do bodu 4a.| 
|Alternatívne scenáre:| V bode 5b:| 
| | A)	Ak operátor nezadá všetky povinné polia, systém mu vypíše „Vyplňte všetky povinné polia!“ a vráti ho do bodu 4b.| 
| | B)	Ak operátor zadá kód služby iný ako 6-miestne číslo, systém mu vypíše „Kód služby nezodpovedá stanovenej dĺžke! Vložte 6 číslic.“ a vráti ho do bodu 4b.| 
| |C)	Ak kód služby obsahuje iné znaky ako čísla, systém mu vypíše „Kód služby nesmie obsahovať iné znaky ako čísla.“ a vráti ho do bodu 4b.| 
| | D)	Ak názov služby je dlhší ako 25 znakov, systém mu vypíše „Názov služby nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4b.| 
| | E)	Ak názov služby obsahuje iné znaky ako písmená, systém mu vypíše „Názov služby nemôže obsahovať iné znaky ako písmená!“ a vráti ho do bodu 4b.| 
| | F)	Ak poplatok za službu obsahuje iné znaky ako čísla a desatinnú čiarku, systém mu vypíše „Poplatok za službu nesmie obsahovať iné znaky ako čísla a desatinnú čiarku.“ a vráti ho do bodu 4b.| 
| | G)	Ak poplatok za službu je rovný nule alebo väčší ako 999,99 €, systém mu vypíše „Zadali ste nesprávny poplatok!“ a vráti ho do bodu 4b.| 

| Use Case:| Zobraziť zoznam úkonov |
| --- | --- | 
| Stručný opis:  | Systém zobrazí poskytovateľovi zoznam všetkých ponúkaných služieb| 
| Aktéri:  | Poskytovateľ| 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: |Poskytovateľ prihlásený do systému | 
| Hlavný scenár:  | 1.	Prihlásený poskytovateľ si z ponuky vyberie možnosť „Zobraziť zoznam úkonov“| 
|  | 2.	Systém zobrazí všetky aktuálne ponúkané služby| 
| Výstupné podmienky:  | Výpis zoznamu úkonov | 

| Use Case:| Vložiť záznam o poskytnutej službe |
| --- | --- | 
| Stručný opis:  | Poskytovateľ vloží do systému záznam o poskytnutej službe| 
| Aktéri:  | Poskytovateľ| 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: |Poskytovateľ prihlásený do systému | 
| Hlavný scenár:  | 1.	Poskytovateľ si z ponuky vyberie možnosť „Vložiť záznam o poskytnutej službe“| 
|  |2.	Systém zobrazí formulár na vyplnenie údajov o novej poskytnutej službe | 
|  |3.	Poskytovateľ vyplní údaje o poskytnutej službe a potvrdí odoslanie formulára |
|  |4.	Systém vloží nový záznam do databázy|
| Výstupné podmienky:  | Vložený záznam o poskytnutej službe|
| Alternatívne scenáre: | V bode 3:|
|  | A)	Ak poskytovateľ nezadá všetky povinné polia, systém mu vypíše „Vyplňte všetky povinné polia!“ a vráti ho do bodu 2|
|  | B)	ak číslo člena neobsahuje 9 číslic, systém vypíše „Číslo člena nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 2|
|  | C)	ak kód služby neobsahuje 6 číslic, systém vypíše „Kód služby nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 2|
|  | D)	ak poskytovateľ vloží chybný dátum, systém zobrazí upozornenie „Zadajte platný dátum v nasledujúcom formáte: dd.mm.rrrr“ a vráti ho do bodu 2|

| Use Case:| Vytvoriť reporty |
| --- | --- | 
| Stručný opis:  | Vytvorenie týždenných reportov| 
| Aktéri:  | Čas| 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: |Nastal prednastavený čas vytvárania reportov| 
| Hlavný scenár:  | 1.	Systém vygeneruje v sobotu v noci o 00:00 nasledovné reporty za uplynulý pracovný týždeň| 
| | 1.1	REPORT ČLENA| 
| | 1.2	REPORT POSKYTOVATEĽA| 
| | 1.3	SUMÁRNY REPORT (pre manažéra)| 
|Výstupné podmienky:  |Vytvorené reporty sú dostupné podľa používateľských práv.| 

| Use Case:| Uložiť ETP dáta |
| --- | --- | 
| Stručný opis:  | Uloženie platieb| 
| Aktéri:  |Manažér|
| Vedľajší aktéri: | - |
| Vstupné podmienky: |Sumárny report je vygenerovaný| 
| Hlavný scenár:  | 1. Manažér si zobrazí sumárny report a zvolí možnosť „Uložiť ETP dáta“| 
| | 2.	Systém zapíše meno, číslo poskytovateľa a sumu peňazí, ktorá má byť poskytovateľovi prevedená, do externého súboru|
|Výstupné podmienky:  | ETP platby sú uložené do externého súboru| 

| Use Case:| Zobraziť súhrnný report |
| --- | --- | 
| Stručný opis:  | Zobrazenie sumárneho reportu| 
| Aktéri:  | Manažér| 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: |Sumárny report je vygenerovaný| 
| |Manažér je prihlásený v systéme| 
| Hlavný scenár:  | 1.	Po prihlásení do systému manažér zvolí možnosť „Zobraziť sumárny report“| 
| | 2.	Systém mu zobrazí sumárny report za posledný ukončený týždeň| 
|Výstupné podmienky:  |Sumárny report zobrazený manažérovi| 

| Use Case:| Zobraziť report poskytovateľa |
| --- | --- | 
| Stručný opis:  | Zobrazenie reportu vybraného poskytovateľa| 
| Aktéri:  | Poskytovateľ| 
| Vedľajší aktéri: | Manažér | 
| Vstupné podmienky: |Vygenerované reporty za uplynulý týždeň| 
| |Poskytovateľ alebo manažér prihlásený v systéme| 
| Hlavný scenár:  | 1. Po prihlásení do systému si poskytovateľ/manažér zvolí „Vyžiadať report poskytovateľa“ | 
| | 2.	Systém zobrazí poskytovateľovi/manažérovi požadovaný report poskytovateľa| 
|Výstupné podmienky:  |Vyžiadaný report je zobrazený poskytovateľovi/manažérovi| 
|Alternatívne scenáre:| po bode 1:| 
| | A)	Systém pri manažérovi zobrazí ponuku všetkých poskytovateľov a ich čísel.| 
| | B)	Manažér si z ponuky vyberie poskytovateľa, ktorého report si chce zobraziť a scenár sa presunie do bodu 2.| 

| Use Case:| Zobraziť report člena|
| --- | --- | 
| Stručný opis:  | Zobrazenie reportu vybraného člena| 
| Aktéri:  | Manažér| 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: |Vygenerované reporty za uplynulý týždeň| 
| |Manažér prihlásený v systéme| 
| Hlavný scenár:  | 1.	Po prihlásení do systému si manažér vyberie možnosť „Vyžiadať report člena“ | 
| | 2.	Systém manažérovi zobrazí ponuku všetkých členov a ich čísel.| 
| | 3.	Manažér si z ponuky vyberie člena, ktorého report si chce zobraziť|
| | 4.	Systém zobrazí manažérovi požadovaný report člena| 
|Výstupné podmienky:  |Vyžiadaný report je zobrazený členovi resp. manažérovi| 

