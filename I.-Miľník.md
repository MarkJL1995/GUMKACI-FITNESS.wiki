# IS pre organizáciu Gumkáči - Fitness
![gumkaci](https://user-images.githubusercontent.com/36454856/46700298-c1f4da00-cc1c-11e8-9e2d-bb1538f9f619.jpg)


## Organizačná štruktúra tímu

Náš tím je zložený zo štyroch členov, kde každý jednotlivý člen má vymedzené úlohy, ktoré vykonáva vždy po dohode s teamleaderom a zvyšnými členmi tímu. Všetci členovia tímu svoje návrhy riešení konzultujú s ostatnými členmi, s ktorými sa dospeje k finálnemu riešeniu.

| Meno a priezvisko | Pozícia | Úlohy | Podiel na 1. miľníku| Podiel na 2. miľníku|  Podiel na 3. miľníku|   
| --- | --- | --- | --- | --- | --- |
| Bc. Marek Jalč | Teamleader | Prideľuje úlohy členom tímu, konzultuje a pomáha pri návrhu riešení pridelených úloh. Podieľa sa na tvorbe samotného softvéru a konzultuje návrhy tvorby diagramov a modelov. | 25 %| 25 %| 25 % |
| Bc. Jozef Kilik | Člen | Podieľa sa na tvorbe samotného softvéru, implementuje navrhnuté riešenia, vylaďuje chyby v systéme. | 25 %| 25 %| 25 % |
| Bc. Michal Illés | Člen | Konzultuje a podieľa sa na tvorbe jednotlivých diagramov a grafických modelov. Konzultuje požiadavky a návrhy funkcií IS s programátormi a podieľa sa na administrácií projektu. | 25 %| 25 %| 25 % |
| Bc. Petra Baxová | Člen | Je tvorcom grafických modelov, pomáha pri návrhu funkcií a podieľa sa na administrácií projektu. | 25 %| 25 %| 25 % |

Komunikácia medzi členmi prebieha prostredníctvom sociálnej siete Facebook, kde bol zriadený skupinový chat, prostredníctvom ktorého sa posielajú správy alebo prijímajú hovory. Tím sa pravidelne stretáva a prostredníctvom brainstormingu sa tvoria nové nápady a riešia problémy.

# 1 Špecifikácia programového systému
## 1.1 Úvod k špecifikácií funkcií IS

Dokument opisuje základnú špecifikáciu informačného systému určeného pre  fiktívnu organizáciu Anonymní Čokoholici. V dokumente charakterizujeme význam, prečo je vhodné vytvoriť takýto IS, akým spôsobom bude celý produkt fungovať a aké funkcie v ňom budú implementované. Opis zahŕňa aj charakteristiku používateľov, ktorým má IS slúžiť, a ich špecifické požiadavky.

### 1.1.1 Zámer

Účelom produktu je správa inf. systému organizácie Anonymní čokoholici. Táto organizácia má svojich členov – pacientov, ktorí trpia závislosťou na čokoláde. Každý člen AČ platí za členstvo mesačný poplatok a vďaka členstvu môže navštevovať rôznych zdravotníkov (poskytovateľov), ktorí mu pomáhajú s jeho závislosťou. Používateľom tak bude produkt slúžiť na evidenciu zdravotných pracovníkov, poskytovaných úkonov, členov AČ. Okrem toho bude schopný vytvárať pre manažérov organizácie AČ rozličné reporty. Všetko bude v prehľadnom, jednoducho ovládateľnom používateľskom rozhraní vo forme webovej aplikácie.

### 1.1.2 Oblasť nasadenia

Produkt bude primárne slúžiť poskytovateľom zdravotnej starostlivosti, operátorom, ktorí pracujú s dátami o členoch AČ a poskytovateľoch, a manažérom. Potrebné je zabezpečiť, aby IS bol pre používateľov ľahko ovládateľný, keďže niektorí používatelia systému môžu mať problémy pri práci s dátami v zložitejších systémoch. Produkt bude slúžiť na správu dát v organizácií Anonymní Čokoholici, ktorá zahŕňa dáta o pacientoch, poskytovateľoch zdravotnej starostlivosti, a o poskytovaných a vykonaných službách a poplatkoch za ne. Ďalej bude produkt schopný vytvárať reporty dôležité pre manažérov, ale aj samotných poskytovateľov. Elektronická správa dát ušetrí priestor, ktorý by zabrala neskladná a nepraktická papierová kartotéka, ako aj čas pri telefonickom prihlasovaní. Pri menších úpravách by bolo možné softvér použiť aj v ďalších špecializovaných lekárskych ambulanciach zameraných na vykonávanie určitej skupiny zákrokov.

## 1.2 Všeobecný prehľad

### 1.2.1 Prostredie nasadenia produktu, perspektíva

Produkt je určený pre prostredie správy dát organizácie Anonymných Čokoholikov, a to pre operátorov systému, poskytovateľov zdravotnej starostlivosti a manažérov, avšak po drobných úpravách môže slúžiť aj v iných organizáciách, najmä lekárskych ambulanciách či ako manažérsky softvér. Produkt bude prispôsobiteľný potrebám a požiadavkám zákazníka.

### 1.2.2 Funkcie produktu

Produkt bude určený na spravovanie databázy členov AČ, poskytovateľov odbornej starostlivosti a dostupných služieb. Ďalej bude obsahovať dáta o evidencii jednotlivých poskytnutých služieb konkrétnym poskytovateľom pre konkrétneho pacienta a produkt bude slúžiť aj na vytváranie reportov pre jednotlivých poskytovateľov starostlivosti, pacientov, ako aj pre manažérske účely. Mal by mať prehľadné, jednoducho ovládateľné grafické rozhranie (GUI), ktoré musí podporovať vyhľadávanie v databázach. 

Softvér obmedzuje prístup k citlivým informáciám jednotlivých skupín. Údaje o členoch AČ a poskytovateľoch môže meniť iba operátor. Údaje o poskytnutej službe môže vkladať len poskytovateľ. Manažér môže v systéme zobraziť report kedykoľvek vrámci týždňa.

### 1.2.3 Charakteristika používateľov produktu
Produkt bude určený primárne pre poskytovateľov a manažérov, čiže pre osoby schopné pracovať s informačnými a databázovými systémami, a pre operátora, ktorý  spravuje informačný systém AČ.
Každý používateľ softvéru dostane na základe svojho postavenia prihlasovacie meno a heslo priradené k jeho používateľskému kontu. Každé používateľské konto bude zaradené do príslušnej používateľskej role, na základe ktorej bude mať sprístupnené určité funkcie softvéru.

## 1.3 Špecifické požiadavky

### 1.3.1 Funkčné požiadavky

### A)	Používateľom je operátor
* Operátor je jediná osoba, ktorá má právomoci na prácu s údajmi o členoch AČ, o poskytovateľoch a o službách. Systém mu po prihlásení zobrazuje na obrazovke tlačidlá s názvami Administrácia člena, Administrácia poskytovateľa a Administrácia služby, ktoré po kliknutí umožňujú nasledujúce možnosti:
* a) Administrácia člena
  * Zobraziť člena
  * Pridať člena
  * Upraviť člena
* b) Administrácia poskytovateľa
  * Zobraziť poskytovateľa
  * Pridať poskytovateľa
  * Upraviť poskytovateľa
* c) Administrácia služby
  * Zobraziť službu
  * Pridať službu
  * Upraviť službu
* Operátor po kliknutí na konkrétne tlačidlo vykoná požadovanú akciu, ktorá sa do IS uloží.
* Používateľ musí mať pri vkladaní alebo úprave vyplnené všetky atribúty a v správnom formáte, inak ho systém upozorní, aby vyplnil všetky povinné údaje.

### B) Používateľom je poskytovateľ

* Osoba prihlásená ako poskytovateľ zdravotnej starostlivosti bude mať právomoc vkladať do systému záznamy o poskytnutých službách. Vkladať záznam o posk.službe je možné len validovaným členom AČ, ktorých mu automaticky ponúka systém na výber.
* Do systému pri vkladaní poskytnutej služby bude načítaný jeho kód(číslo prihláseného poskytovateľa).
* Poskytovateľ vyberie číslo člena AČ z ponuky a rovnako vyberie kód služby.
* Pre údaje o službách si môže v systéme zobraziť zoznam úkonov.
* Poskytovateľ si môže kedykoľvek v priebehu týždňa zobraziť svoj report všetkých poskytnutých služieb za predchádzajúci týždeň (od minulého pondelka 00:00 do minulého piatku 23:59) spolu s počtom konzultácií a so sumou, ktorá mu má byť vyplatená.

### C) Používateľom je manažér
* Osoba prihlásená ako manažér si v systéme môže kedykoľvek v najbližšom pracovnom týždni zobraziť sumárny report. Manažér tento systémom vygenerovaný report dostáva po uplynutí týždňa (v sobotu o 00:00). Tento report obsahuje zoznam s každým poskytovateľom, ktorému má byť za týždeň zaplatené, celkový počet poskytnutých konzultácií jednotlivými poskytovateľmi a celkovú sumu poplatkov, ktoré treba každému z nich za uplynulý týždeň zaplatiť.
* Okrem sumárneho reportu si môže prihlásený manažér kedykoľvek v priebehu týždňa zobraziť nasledujúce reporty:
  * report pre ľubovoľného vybraného poskytovateľa
  * report pre ľubovoľného vybraného člena AČ

### D)	Používateľom je ACME
* Osoba prihlásená ako ACME môže v systéme aktualizovať členstvo AČ.

### E)	Používateľom je člen
* Osoba prihlásená ako člen si môže v systéme kedykoľvek v priebehu týždňa zobraziť svoj report všetkých služieb, ktoré mu boli poskytnuté za predchádzajúci týždeň (od minulého pondelka 00:00 do minulého piatku 23:59).

### 1.3.2 Nefunkčné požiadavky

Podmienkou pre správnu činnosť softvéru je, aby bez problémov fungoval aj na menej výkonných počítačoch. Na základe tejto požiadavky je softvér vytvorený ako webová aplikácia, kde je potrebné iba pripojenie na internet a webový prehliadač podľa nasledujúcich požiadaviek:
* Verzia prehliadača:
  * Chrome 56.0.2924 a vyššie
  * Mozilla Firefox v. 50.0 a vyššie
  * Internet explorer v10 a vyššie
  * Microsoft Edge v38.14393 a vyššie
* Požiadavky na funkčnosť softvéru v prehliadači:
  * HTML 5 
  * Java SE 8 alebo vyššie

## 1.4 Use case
## 1.4.1 Use case model
![usecase_3milnik_final](https://user-images.githubusercontent.com/36454856/49530299-4039c980-f8b8-11e8-9ff0-2ee5e406fa0e.jpg)

## 1.4.2 Use Case scenáre
| Use Case:| Administrácia AČ |
| --- | --- | 
| Stručný opis:  | Vytvorenie/úprava/zobrazenie AČ v databáze | 
| Aktéri:  | Operátor | 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: | Prihlásenie sa do systému ako Operátor | 
| Hlavný scenár: | 1. Operátor klikne v menu na tlačidlo s názvom „Administrácia člena“ |
| | 2.	Systém zobrazí operátorovi ďalšie menu s výberom tlačidiel „Zobraziť člena“, „Pridať člena“ a „Upraviť člena“|
| | 3.	a) Operátor klikne na možnosť „Pridať člena“|
| |     b) Operátor klikne na možnosť „Upraviť člena“, systém následne zobrazí operátorovi rozbaľovaciu ponuku všetkých členov a ich čísel, a operátor si z ponuky vyberie člena, ktorého chce upraviť|
| |     c) Operátor klikne na možnosť „Zobraziť člena“|
| | 4.	a) Systém zobrazí operátorovi formulár pre pridanie člena|
| | b) Systém zobrazí operátorovi formulár s načítanými aktuálnymi údajmi vybraného člena|
| | c) Systém zobrazí operátorovi celú tabuľku AČ|
| | 5.  a) Operátor vyplní všetky povinné polia vo formulári a potvrdí tlačidlom „Potvrdiť“|
| | b) Operátor upraví potrebné údaje o vybranom členovi a potvrdí tlačidlom „Potvrdiť“|
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí tabuľku AČ|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí tabuľku AČ|
|Výstupné podmienky: | Zaevidované:|
| | a)	rozšírenie databázy členov o nový záznam|
| | b)	aktualizácia člena v databáze|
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

| Use Case:| Administrácia poskytovateľov |
| --- | --- | 
| Stručný opis:  | Vytvorenie/úprava poskytovateľov v databáze | 
| Aktéri:  | Operátor | 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: | Prihlásenie sa do systému ako Operátor | 
| Hlavný scenár: | 1. Operátor klikne v menu na tlačidlo s názvom „Administrácia poskytovateľa“ |
| | 2.	Systém zobrazí operátorovi ďalšie menu s výberom tlačidiel „Zobraziť poskytovateľa“, „Pridať poskytovateľa“ a „Upraviť poskytovateľa“|
| | 3.	a) Operátor klikne na možnosť „Pridať poskytovateľa“|
| |     b) Operátor klikne na možnosť „Upraviť poskytovateľa“, systém následne zobrazí operátorovi rozbaľovaciu ponuku všetkých poskytovateľov a ich čísel, a operátor si z ponuky vyberie poskytovateľa, ktorého chce upraviť|
| |     c) Operátor klikne na možnosť „Zobraziť poskytovateľa“|
| | 4.	a) Systém zobrazí operátorovi formulár pre pridanie poskytovateľa|
| | b) Systém zobrazí operátorovi formulár s načítanými aktuálnymi údajmi vybraného poskytovateľa|
| | c) Systém zobrazí operátorovi celú tabuľku poskytovateľov|
| | 5.  a) Operátor vyplní všetky povinné polia vo formulári a potvrdí tlačidlom „Potvrdiť“|
| | b) Operátor upraví potrebné údaje o vybranom poskytovateľovi potvrdí tlačidlom „Potvrdiť“|
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí tabuľku Poskytovatel|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí tabuľku Poskytovatel|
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
|| G)	Ak PSČ poskytovateľa je dlhšie ako 5 znakov, systém mu vypíše „PSČ nezodpovedá stanovenej dĺžke! Vložte 5 čísel.“|
|| H)	Ak PSČ poskytovateľa obsahuje iné znaky ako čísla, systém mu vypíše „PSČ poskytovateľa nesmie obsahovať iné znaky ako čísla.“ a vráti ho do bodu 4a.|
|| I)	Ak mesto poskytovateľa je dlhšie ako 25 znakov, systém mu vypíše „Mesto poskytovateľa nezodpovedá stanovenej dĺžke!“ a vráti ho do bodu 4a.|

| Use Case:| Administrácia služieb |
| --- | --- | 
| Stručný opis:  | Vytvorenie/úprava služieb v databáze| 
| Aktéri:  | Operátor | 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: | Prihlásenie sa do systému ako Operátor | 
| Hlavný scenár: | 1.	Operátor po prihlásení klikne v menu na tlačidlo s názvom „Administrácia služby“|
| | 2.	Systém zobrazí operátorovi ďalšie menu s výberom tlačidiel „Zobraziť službu“, „Pridať službu“ a „Upraviť službu“|
| | 3. a) Operátor klikne na možnosť „Pridať službu“|
| |     b) Operátor klikne na možnosť „Upraviť službu“, systém následne zobrazí operátorovi rozbaľovaciu ponuku všetkých služieb a ich kódov, a operátor si z ponuky vyberie službu, ktorú chce upraviť|
| |     c) Operátor klikne na možnosť „Zobraziť službu“|
| | 4.	a) Systém zobrazí operátorovi formulár pre pridanie služby|
| | b) Systém zobrazí operátorovi formulár s načítanými aktuálnymi údajmi vybranej služby|
| | c) Systém zobrazí operátorovi celú tabuľku Sluzby|
| | 5.  a) Operátor vyplní všetky povinné polia vo formulári a potvrdí tlačidlom „Potvrdiť“|
| | b) Operátor upraví potrebné údaje o vybranej službe a potvrdí tlačidlom „Potvrdiť“|
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí tabuľku služieb|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí tabuľku služieb|	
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

| Use Case:| Aktualizovať členstvo AČ  |
| --- | --- | 
| Stručný opis:  | Aktualizácia členstva AČ v organizácií podľa zaplateného poplatku| 
| Aktéri:  | ACME| 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: | Prihlásenie v systéme ako ACME | 
| Hlavný scenár:  | 1.	Systém zobrazí prihlásenému ACME zamestnancovi možnosť „Aktualizovať členstvo AČ“| 
|  | 2.	ACME zamestnanec zvolí danú možnosť| 
|  | 3. Systém mu zobrazí rozbaľovaciu ponuku všetkých neaktívnych členov.| 
|  | 4.	ACME vyberie člena, ktorého členstvo chce aktualizovať.| 
|  | 5. Systém zobrazí údaje o členovi a možnosť výberu zmeny platnosti členstva.| 
|  | 6. ACME vyberie možnosť „aktívne členstvo“ a potvrdí výber.| 
|  | 7. Systém uloží zmeny do databázy AČ a zobrazí pôvodné menu.|
| Výstupné podmienky:  | Aktualizované členstvo v databáze AČ| 

| Use Case:| Zobraziť zoznam úkonov |
| --- | --- | 
| Stručný opis:  | Systém zobrazí poskytovateľovi zoznam všetkých ponúkaných služieb| 
| Aktéri:  | Poskytovateľ| 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: |Poskytovateľ prihlásený do systému | 
| Hlavný scenár:  | 1.	Prihlásený poskytovateľ si v menu vyberie „Zobraziť zoznam úkonov“| 
|  | 2.	Systém zobrazí na obrazovke všetky aktuálne ponúkané služby z tabuľky služieb| 
| Výstupné podmienky:  | Výpis zoznamu úkonov(služieb) na obrazovke | 

| Use Case:| Vložiť záznam o poskytnutej službe |
| --- | --- | 
| Stručný opis:  | Poskytovateľ vloží do systému záznam o poskytnutej službe| 
| Aktéri:  | Poskytovateľ| 
| Vedľajší aktéri: | - | 
| Vstupné podmienky: |Poskytovateľ prihlásený do systému | 
| Hlavný scenár:  | 1.	Poskytovateľ si v menu vyberie „Vložiť záznam o poskytnutej službe“| 
|  |2.	Systém zobrazí formulár na vyplnenie údajov o novej poskytnutej službe | 
|  |3.	Poskytovateľ vyplní údaje o poskytnutej službe a potvrdí vloženie záznamu tlačidlom „Pridať poskytnutú službu“|
|  |4.	Systém vloží záznam do tabuľky Poskytnuta sluzba|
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
| | 1.1	REPORT PRE ČLENA| 
| | 1.2	REPORT PRE POSKYTOVATEĽA| 
| | 1.3	SUMÁRNY REPORT (pre manažéra)| 
|Výstupné podmienky:  |Vytvorené reporty sú dostupné užívateľom podľa ich práv.| 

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
| Hlavný scenár:  | 1.	Po prihlásení do systému manažér zvolí tlačidlo „Zobraziť sumárny report“| 
| | 2.	Systém mu na obrazovke zobrazí sumárny report za posledný ukončený týždeň| 
|Výstupné podmienky:  |Sumárny report zobrazený manažérovi| 

| Use Case:| Zobraziť report poskytovateľa |
| --- | --- | 
| Stručný opis:  | Zobrazenie vybraného reportu poskytovateľa| 
| Aktéri:  | Poskytovateľ| 
| Vedľajší aktéri: | Manažér | 
| Vstupné podmienky: |Vygenerované reporty za uplynulý týždeň| 
| |Člen alebo manažér prihlásený v systéme| 
| Hlavný scenár:  | 1. Po prihlásení do systému manažér alebo poskytovateľ zvolí „Vyžiadať report poskytovateľa“ | 
| | 2.	Systém zobrazí poskytovateľovi požadovaný report| 
|Výstupné podmienky:  |Vyžiadaný report je zobrazený poskytovateľovi alebo manažérovi| 
|Alternatívne scenáre:| po bode 1:| 
| | A)	Systém pri manažérovi zobrazí rozbaľovaciu ponuku všetkých poskytovateľov a ich čísel.| 
| | B)	Manažér si z ponuky vyberie poskytovateľa, ktorého report si chce zobraziť a scenár sa presunie do bodu 2.| 

| Use Case:| Zobraziť report člena|
| --- | --- | 
| Stručný opis:  | Zobrazenie vybraného reportu člena| 
| Aktéri:  | Člen| 
| Vedľajší aktéri: | Manažér | 
| Vstupné podmienky: |Vygenerované reporty za uplynulý týždeň| 
| |Člen alebo manažér prihlásený v systéme| 
| Hlavný scenár:  | 1.	Po prihlásení do systému manažér alebo člen zvolí tlačidlo „Vyžiadať report člena“ | 
| | 2.	Systém zobrazí členovi požadovaný report| 
|Výstupné podmienky:  |Vyžiadaný report je zobrazený členovi resp. manažérovi| 
|Alternatívne scenáre:| po bode 1:| 
| | A)	Systém pri manažérovi zobrazí rozbaľovaciu ponuku všetkých členov a ich čísel.| 
| | B)	Manažér si z ponuky vyberie člena, ktorého report si chce zobraziť a scenár sa presunie do bodu 2.| 
