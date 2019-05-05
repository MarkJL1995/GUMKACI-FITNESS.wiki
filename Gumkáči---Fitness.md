# IS pre Fitness centrum Gumkáči
![logo](https://user-images.githubusercontent.com/36454856/53507045-76ea3f00-3ab7-11e9-98ae-3719440f98c4.jpg)

## Organizačná štruktúra tímu

Náš tím je zložený zo štyroch členov, kde každý jednotlivý člen má vymedzené úlohy, ktoré vykonáva vždy po dohode s teamleaderom a zvyšnými členmi tímu. Všetci členovia tímu svoje návrhy riešení konzultujú s ostatnými členmi, s ktorými sa dospeje k finálnemu riešeniu.

| Meno a priezvisko | Pozícia |  Podiel na 1. miľníku| Podiel na 2. miľníku|  Podiel na 3. miľníku|   
| --- | --- | --- | --- | --- |
| Bc. Marek Jalč | Teamleader | 25 %| 25 %| 25 %|
| Bc. Michal Illés | Člen | 25 %| 25 %| 25 %|
| Bc. Jozef Kilik | Člen | 25 %| 25 %| 25 %|
| Bc. Petra Baxová | Člen | 25 %| 25 %| 25 %|

Komunikácia medzi členmi prebieha prostredníctvom sociálnej siete Facebook, kde bol zriadený skupinový chat, prostredníctvom ktorého sa posielajú správy alebo prijímajú hovory. Tím sa pravidelne stretáva a prostredníctvom brainstormingu sa tvoria nové nápady a riešia problémy.

## 1. miľník
## 1.1 Úvod k špecifikácií funkcií IS

Dokument opisuje základnú špecifikáciu informačného systému určeného pre fiktívne fitness centrum **Gumkáči**. V dokumente charakterizujeme význam, prečo je vhodné vytvoriť takýto IS, akým spôsobom bude celý produkt fungovať a aké funkcie v ňom budú implementované. Opis zahŕňa aj charakteristiku používateľov, ktorým má IS slúžiť, a ich špecifické požiadavky.

### 1.1.1 Zámer

Účelom produktu je správa informačného systému fitness centra Gumkáči. Táto organizácia má svojich zákazníkov - členov, ktorí pravidelne navštevujú fitness centrum. Každý člen na to, aby mohol využívať služby odborníkov(poskytovateľov), platí za členstvo mesačný poplatok v hodnote 30 €. Počas platného členstva môže člen prísť kedykoľvek do centra a využívať služby rôznych špecialistov - poskytovateľov (tréner, fyzioterapeut, výživový poradca, masér), ktorí mu pomáhajú s jeho plánom cvičenia. Používateľom tak bude produkt slúžiť na evidenciu poskytovateľov, služieb, členov fitness centra a poskytovaných služieb poskytovateľmi. Okrem toho bude systém schopný vytvárať pre manažéra fitness centra rozličné výkazy.

### 1.1.2 Oblasť nasadenia
Produkt bude slúžiť na správu dát vo fitness centre Gumkáči, primárne pre poskytovateľov, ktorí do systému môžu vkladať poskytnuté služby, ktoré členom poskytli. Ďalej so systémom pracujú operátori (recepční), a manažér, ktorí majú oprávnenia pracovať s údajmi o členoch, poskytovateľoch a službách. Ďalej bude produkt schopný vytvárať týždenné výkazy, dôležité pre manažérov na prípravu platieb poskytovateľom. Výkazy sú určené k nahliadnutiu aj pre samotných poskytovateľov, ktorí si tak môžu prezrieť výkaz poskytnutých služieb za dané obdobie. Je potrebné zabezpečiť, aby IS bol pre používateľov zrozumiteľný a ľahko ovládateľný. 

## 1.2 Všeobecný prehľad

### 1.2.1 Prostredie nasadenia produktu, perspektíva

Produkt bude slúžiť na správu dát vo fitness centre Gumkáči, a to pre operátorov systému (recepčný), poskytovateľov, a manažéra, avšak po drobných úpravách môže slúžiť aj v iných centrách. Produkt bude prispôsobiteľný potrebám a požiadavkám zákazníka.

### 1.2.2 Funkcie produktu

Produkt bude určený na spravovanie databázy členov centra, poskytovateľov a dostupných služieb. Ďalej bude obsahovať evidenciu poskytnutých služieb konkrétnymi poskytovateľmi pre konkrétnych členov a produkt bude slúžiť aj na vytváranie výkazov pre jednotlivých poskytovateľov, a pre manažérov pre platobné účely. Mal by mať prehľadné, jednoducho ovládateľné grafické rozhranie (GUI), ktoré musí podporovať vyhľadávanie v databázach. 

Softvér obmedzuje prístup k citlivým informáciám jednotlivých skupín. Údaje o členoch centra, poskytovateľoch a službách môže meniť iba operátor, resp. manažér. Údaje o poskytnutej službe môže vkladať len poskytovateľ. Manažér môže v systéme ešte aj zobrazovať týždenné výkazy.

### 1.2.3 Charakteristika používateľov produktu
Produkt bude určený primárne pre poskytovateľov na vkladanie poskytnutých služieb, pre operátora a manažéra na správu údajov v informačnom systéme, pričom manažér bude mať prístup ku týždenným výkazom.
Každý používateľ softvéru dostane na základe svojho postavenia prihlasovacie meno a heslo priradené k jeho používateľskému kontu. Každé používateľské konto bude zaradené do príslušnej používateľskej role, na základe ktorej bude mať sprístupnené určité funkcie softvéru.

## 1.3 Špecifické požiadavky

### 1.3.1 Funkčné požiadavky

### A)	Používateľom je operátor
* Operátor je osoba, ktorá má právomoci na prácu s údajmi o členoch centra, o poskytovateľoch a o službách. Systém mu po prihlásení zobrazuje ponuku Administrácie člena, poskytovateľa a služby, ktoré po výbere umožňujú nasledujúce možnosti:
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
* Používateľ musí pri vkladaní alebo úprave vyplniť všetky atribúty v správnom formáte, inak ho systém upozorní, aby vyplnil všetky povinné údaje.

### B) Používateľom je poskytovateľ
* Osoba prihlásená ako poskytovateľ bude mať právomoc vkladať do systému záznamy o poskytnutých službách. Poskytovať službu je možné len členom centra s platným členstvom, ktorých mu automaticky ponúka systém na výber.
* Do systému pri vkladaní poskytnutej služby bude načítaný jeho kód (ID prihláseného poskytovateľa).
* Poskytovateľ vyberie ID člena centra z ponuky a rovnako vyberie ID služby.
* Poskytovateľ si môže kedykoľvek v priebehu týždňa zobraziť svoj výkaz všetkých poskytnutých služieb za predchádzajúci týždeň (od minulého pondelka 00:00 do nedele 23:59) spolu s počtom konzultácií a so sumou, ktorá mu má byť vyplatená.

### C) Používateľom je manažér
* Osoba prihlásená ako manažér má rovnaké právomoci na prácu s údajmi ako operátor. Okrem týchto právomocí si manažér v systéme môže kedykoľvek v najbližšom pracovnom týždni zobraziť sumárny týždenný výkaz. Manažér tento systémom vygenerovaný výkaz dostáva po uplynutí týždňa (v pondelok o 00:00). Tento výkaz obsahuje zoznam s každým poskytovateľom, ktorému má byť za týždeň zaplatené, celkový počet poskytnutých konzultácií jednotlivými poskytovateľmi a celkovú sumu poplatkov, ktoré treba každému z nich za uplynulý týždeň zaplatiť.
* Okrem sumárneho výkazu si môže prihlásený manažér kedykoľvek v priebehu týždňa zobraziť nasledujúce výkazy:
  * výkaz pre ľubovoľného vybraného poskytovateľa
  * výkaz pre ľubovoľného vybraného člena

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
![usecase_1milnik_final_edition](https://user-images.githubusercontent.com/36454856/54022206-3f078980-4192-11e9-91f7-0b5e2a2b5e51.jpg)

## 1.4.2 Use Case scenáre
| Use Case:| Administrácia člena |
| --- | --- | 
| Stručný opis:  | Pridanie/úprava/zobrazenie/aktualizovanie členstva členov v databáze | 
| Aktéri:  | Operátor, Manažér | 
| Vstupné podmienky: | Prihlásenie sa do systému ako užívateľ (Operátor alebo Manažér) | 
| Hlavný scenár: | 1. Užívateľ si vyberie z ponuky možnosť „Administrácia člena“ |
| | 2.	Systém zobrazí užívateľovi ponuku s možnosťami „Pridať člena“, „Upraviť člena“,  „Zobraziť člena“ a „Aktualizovať členstvo“  |
| | 3.	a) Užívateľ vyberie možnosť „Pridať člena“|
| |     b) Užívateľ vyberie možnosť „Upraviť člena“, systém následne zobrazí užívateľovi ponuku všetkých členov a ich kódov ID a užívateľ si z ponuky vyberie člena, ktorého chce upraviť|
| |     c) Užívateľ vyberie možnosť „Zobraziť člena“, systém následne zobrazí užívateľovi ponuku všetkých členov a ich kódov ID a užívateľ si z ponuky vyberie člena, ktorého chce zobraziť |
| |     d) Užívateľ vyberie možnosť  „Aktualizovať členstvo“ , systém následne zobrazí užívateľovi ponuku všetkých neaktívnych členov ich kódov ID a užívateľ si z ponuky vyberie člena, ktorého členstvo chce aktualizovať |
| | 4.	a) Systém zobrazí užívateľovi formulár pre pridanie člena|
| | b) Systém zobrazí užívateľovi formulár s načítanými aktuálnymi údajmi vybraného člena|
| | c) Systém zobrazí užívateľovi výpis podrobností vybraného člena|
| | d) Systém zobrazí údaje o členovi a možnosť platnosti členstva |
| | 5.  a) Užívateľ vyplní všetky povinné polia vo formulári a potvrdí odoslanie formulára|
| | b) Užívateľ upraví potrebné údaje o vybranom členovi a potvrdí odoslanie formulára |
| |d) Užívateľ zmení členstvo na platné a potvrdí odoslanie formulára |
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí výpis všetkých členov|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí výpis všetkých členov|
|  | d) Systém uloží zmeny do databázy členov a zobrazí výpis všetkých členov |
|Výstupné podmienky: | Zaevidované:|
| | a)	rozšírenie databázy členov o nový záznam|
| | b)	aktualizácia člena v databáze|
| | d)	Aktualizované členstvo v databáze členov|
|Alternatívne scenáre: |V bode 5a:|
| | V prípade nesprávnych údajov vypíše užívateľovi chybovú hlášku a vráti ho do bodu 4a|
| |V bode 5b:|
| | V prípade nesprávnych údajov vypíše užívateľovi chybovú hlášku a vráti ho do bodu 4b|

| Use Case:| Administrácia poskytovateľa |
| --- | --- | 
| Stručný opis:  | Pridanie/úprava/zobrazenie/aktualizovanie poskytovateľstva poskytovateľov v databáze | 
| Aktéri:  | Operátor, Manažér | 
| Vstupné podmienky: | Prihlásenie sa do systému ako užívateľ (Operátor alebo Manažér) | 
| Hlavný scenár: | 1. Užívateľ si vyberie z ponuky možnosť „Administrácia poskytovateľa“ |
| | 2.	Systém zobrazí užívateľovi ponuku s možnosťami „Pridať poskytovateľa“, „Upraviť poskytovateľa“ a „Zobraziť poskytovateľa“  |
| | 3.	a) Užívateľ vyberie možnosť „Pridať poskytovateľa“|
| |     b) Užívateľ vyberie možnosť „Upraviť poskytovateľa“, systém následne zobrazí užívateľovi ponuku všetkých poskytovateľov a ich kódov ID a užívateľ si z ponuky vyberie poskytovateľa, ktorého chce upraviť|
| |     c) Užívateľ vyberie možnosť „Zobraziť poskytovateľa“, systém následne zobrazí užívateľovi ponuku všetkých poskytovateľov a ich kódov ID a užívateľ si z ponuky vyberie poskytovateľa, ktorého chce zobraziť |
| | 4.	a) Systém zobrazí užívateľovi formulár pre pridanie poskytovateľa|
| | b) Systém zobrazí užívateľovi formulár s načítanými aktuálnymi údajmi vybraného poskytovateľa|
| | c) Systém zobrazí užívateľovi výpis podrobností vybraného poskytovateľa|
| | 5.  a) Užívateľ vyplní všetky povinné polia vo formulári a potvrdí odoslanie formulára|
| | b) Užívateľ upraví potrebné údaje o vybranom poskytovateľovi a potvrdí odoslanie formulára |
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí výpis všetkých poskytovateľov|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí výpis všetkých poskytovateľov|
|Výstupné podmienky: | Zaevidované:|
| | a)	rozšírenie databázy poskytovateľov o nový záznam|
| | b)	aktualizácia poskytovateľa v databáze|
|Alternatívne scenáre: |V bode 5a:|
| | V prípade nesprávnych údajov vypíše užívateľovi chybovú hlášku a vráti ho do bodu 4a|
| |V bode 5b:|
| | V prípade nesprávnych údajov vypíše užívateľovi chybovú hlášku a vráti ho do bodu 4b|

| Use Case:| Administrácia služieb |
| --- | --- | 
| Stručný opis:  | Pridanie/úprava/zobrazenie služieb v databáze| 
| Aktéri:  | Operátor, Manažér | 
| Vstupné podmienky: | Prihlásenie sa do systému ako užívateľ (Operátor alebo Manažér) | 
| Hlavný scenár: | 1. Užívateľ si vyberie z ponuky možnosť  „Administrácia služby“ |
| | 2.	Systém zobrazí užívateľovi ponuku s možnosťami „Pridať službu“, „Upraviť službu“ a „Zobraziť službu“|
| | 3.	a) Užívateľ vyberie možnosť „Pridať službu“|
| |     b) Užívateľ vyberie možnosť „Upraviť službu“, systém následne zobrazí užívateľovi ponuku všetkých služieb a ich kódov ID a užívateľ si z ponuky vyberie službu, ktorú chce upraviť|
| |     c) Užívateľ vyberie možnosť „Zobraziť službu“, systém následne zobrazí užívateľovi ponuku všetkých služieb a ich kódov ID a užívateľ si z ponuky vyberie službu, ktorú chce zobraziť |
| | 4.	a) Systém zobrazí užívateľovi formulár pre pridanie služby|
| | b) Systém zobrazí užívateľovi formulár s načítanými aktuálnymi údajmi vybranej služby|
| | c) Systém zobrazí užívateľovi výpis podrobnosti vybranej služby|
| | 5.  a) Užívateľ vyplní všetky povinné polia vo formulári a potvrdí odoslanie formulára|
| | b) Užívateľ upraví potrebné údaje o vybranej službe a potvrdí odoslanie formulára |
| | 6. a) Systém zapíše do databázy nový záznam a zobrazí výpis všetkých služieb|
| | b) Systém zapíše aktualizované údaje do databázy a zobrazí výpis všetkých služieb|
|Výstupné podmienky:  | Zaevidované:| 
| |a)	Rozšírenie databázy služieb o nový záznam | 
| | b)	Aktualizácia služby v databáze| 
|Alternatívne scenáre: |V bode 5a:|
| | V prípade nesprávnych údajov vypíše užívateľovi chybovú hlášku a vráti ho do bodu 4a|
|Alternatívne scenáre: |V bode 5b:|
| | V prípade nesprávnych údajov vypíše užívateľovi chybovú hlášku a vráti ho do bodu 4b|

| Use Case:| Vložiť záznam o poskytnutej službe |
| --- | --- | 
| Stručný opis:  | Poskytovateľ vloží do systému záznam o poskytnutej službe| 
| Aktéri:  | Poskytovateľ| 
| Vstupné podmienky: |Poskytovateľ prihlásený do systému | 
| Hlavný scenár:  | 1.	Poskytovateľ si z ponuky vyberie možnosť „Vložiť záznam o poskytnutej službe“| 
|  |2.	Systém zobrazí formulár na vyplnenie údajov o novej poskytnutej službe | 
|  |3.	Poskytovateľ vyplní údaje o poskytnutej službe a potvrdí odoslanie formulára |
|  |4.	Systém vloží nový záznam do databázy|
| Výstupné podmienky:  | Vložený záznam o poskytnutej službe|
|Alternatívne scenáre: |V bode 3:|
| | V prípade nesprávnych údajov vypíše užívateľovi chybovú hlášku a vráti ho do bodu 2|

| Use Case:| Vytvoriť týždenné výkazy |
| --- | --- | 
| Stručný opis:  | Vytvorenie týždenných výkazov| 
| Aktéri:  | Čas| 
| Vstupné podmienky: |Nastal prednastavený čas vytvárania výkazov| 
| Hlavný scenár:  | 1.	Systém vygeneruje v pondelok v noci o 00:00 nasledovné výkazy za uplynulý pracovný týždeň:| 
| | 1.1	TÝŽDENNÝ VÝKAZ ČLENA | 
| | 1.2	TÝŽDENNÝ VÝKAZ POSKYTOVATEĽA | 
| | 1.3	TÝŽDENNÝ VÝKAZ PLATIEB (pre manažéra)| 
|Výstupné podmienky:  |Vytvorené výkazy sú dostupné podľa používateľských práv.| 

| Use Case:| Týždenný výkaz platieb |
| --- | --- | 
| Stručný opis:  | Zobrazenie týždenného výkazu platieb | 
| Aktéri:  | Manažér| 
| Vstupné podmienky: | Týždenný výkaz platieb je vygenerovaný| 
| |Manažér je prihlásený v systéme| 
| Hlavný scenár:  | 1.	Po prihlásení do systému manažér zvolí možnosť „Zobraziť týždenný výkaz platieb“| 
| | 2.	Systém mu zobrazí týždenný výkaz platieb za posledný ukončený týždeň| 
|Výstupné podmienky:  | Týždenný výkaz platieb zobrazený manažérovi| 

| Use Case:| Týždenný výkaz poskytovateľa |
| --- | --- | 
| Stručný opis:  | Zobrazenie týždenného výkazu vybraného poskytovateľa| 
| Aktéri:  | Manažér, Poskytovateľ| 
| Vstupné podmienky: |Vygenerované týždenné výkazy za uplynulý týždeň| 
| |Poskytovateľ alebo manažér prihlásený v systéme| 
| Hlavný scenár:  | 1. Po prihlásení do systému si manažér/poskytovateľ zvolí „Vyžiadať týždenný výkaz poskytovateľa“ | 
| | 2.	Systém zobrazí manažérovi/poskytovateľovi požadovaný týždenný výkaz poskytovateľa| 
|Výstupné podmienky:  |Vyžiadaný týždenný výkaz je zobrazený manažérovi/poskytovateľovi| 
|Alternatívne scenáre:| po bode 1:| 
| | A)	Systém pri manažérovi zobrazí ponuku všetkých poskytovateľov a ich kódov ID.| 
| | B)	Manažér si z ponuky vyberie poskytovateľa, ktorého výkaz si chce zobraziť a scenár sa presunie do bodu 2.| 

| Use Case:| Týždenný výkaz člena|
| --- | --- | 
| Stručný opis:  | Zobrazenie týždenného výkazu vybraného člena| 
| Aktéri:  | Manažér| 
| Vstupné podmienky: |Vygenerované týždenné výkazy za uplynulý týždeň| 
| |Manažér prihlásený v systéme| 
| Hlavný scenár:  | 1.	Po prihlásení do systému si manažér vyberie možnosť „Vyžiadať týždenný výkaz člena“ | 
| | 2.	Systém manažérovi zobrazí ponuku všetkých členov a ich kódov ID.| 
| | 3.	Manažér si z ponuky vyberie člena, ktorého výkaz si chce zobraziť.|
| | 4.	Systém zobrazí manažérovi požadovaný týždenný výkaz člena| 
|Výstupné podmienky:  |Vyžiadaný týždenný výkaz je zobrazený manažérovi|

## 1.5 Objektový model dómeny
![objektovy model-1](https://user-images.githubusercontent.com/36454856/57195463-31cd0800-6f53-11e9-8a2f-7210389fa2df.jpg)

## 1.6 Analytický model tried
![analyticky model tried-1](https://user-images.githubusercontent.com/36454856/57195464-32fe3500-6f53-11e9-9fe7-595d659f9fcc.jpg)

## 1.7 Analytické sekvenčné diagramy
### 1.7.1 Administrácia člena
![Administrácia-člena_github_final](https://user-images.githubusercontent.com/36454856/54085343-78c8c380-433d-11e9-8926-605415ddda3e.jpg)

### 1.7.2 Administrácia poskytovateľa
![Administrácia-poskytovateľa_github_final](https://user-images.githubusercontent.com/36454856/54077484-6b69f580-42b9-11e9-8d4d-5d644a923e36.jpg)

### 1.7.3 Administrácia služby
![Administrácia-služby_github_final](https://user-images.githubusercontent.com/36454856/54077490-80468900-42b9-11e9-8f4a-ee5ab1cb5449.jpg)

### 1.7.4 Vloženie poskytnutej služby
![Pridat_posk_sluzby_github_final](https://user-images.githubusercontent.com/36454856/54077519-e4694d00-42b9-11e9-9ed5-6ae7933f98bf.jpg)

### 1.7.5 Týždenný výkaz poskytovateľa
![poskytovatel_vykazy_github_final](https://user-images.githubusercontent.com/36454856/54077527-04007580-42ba-11e9-8da7-33530cf061c2.jpg)

### 1.7.6 Týždenné výkazy pre manažéra
![manažér_vykazy_github_final](https://user-images.githubusercontent.com/36454856/54077534-18447280-42ba-11e9-9d31-5bb73ac9b469.jpg)

## 2. miľník
## 2.1 Activity diagram
### 2.1.1 Administrácia členov
![administraciaclenov](https://user-images.githubusercontent.com/36454856/55596936-8eb68200-574b-11e9-999e-17fa92af99b3.jpg)

### 2.1.2 Administrácia poskytovateľov
![administraciaposkytovatelov](https://user-images.githubusercontent.com/36454856/55596937-8eb68200-574b-11e9-95d3-f458d0bd3a94.jpg)

### 2.1.3 Administrácia služieb
![administraciasluzieb](https://user-images.githubusercontent.com/36454856/55596939-8eb68200-574b-11e9-8794-226895f8d233.jpg)

### 2.1.4 Vložiť záznam o poskytnutej službe
![Vloz_zaznam_o_posk_sluzbe](https://user-images.githubusercontent.com/36454856/55596944-8f4f1880-574b-11e9-8887-b05e3ef92544.jpg)

### 2.1.5 Týždenný výkaz platieb
![tyzdenne_vykazy_platieb](https://user-images.githubusercontent.com/36454856/55596941-8eb68200-574b-11e9-998f-ccd99a27de21.jpg)

### 2.1.6 Týždenný výkaz poskytovateľa
![tyzdenne_vykazy_poskyt](https://user-images.githubusercontent.com/36454856/55596943-8f4f1880-574b-11e9-916f-f6366cc5dd1f.jpg)

### 2.1.7 Týždenný výkaz člena
![tyzdenne_vykazy_clena](https://user-images.githubusercontent.com/36454856/55596940-8eb68200-574b-11e9-958b-675c252eaeb5.jpg)

## 2.2 Funkčný aplikačný model
![funkcny-1](https://user-images.githubusercontent.com/36454856/55672633-8c643d00-589d-11e9-91bd-c87ecd7e2e90.jpg)

## 2.3 Stavové diagramy objektov aplikácie
### 2.3.1 Administrácia členov
![adm_člena_stavový](https://user-images.githubusercontent.com/36454856/55640633-586d1700-57cc-11e9-953e-7359989a5560.jpg)

### 2.3.2 Administrácia poskytovateľov
![adm_posk_stavový](https://user-images.githubusercontent.com/36454856/55640634-586d1700-57cc-11e9-999c-d3322539de71.jpg)

### 2.3.3 Administrácia služieb
![adm_služieb_stavový](https://user-images.githubusercontent.com/36454856/55640635-5905ad80-57cc-11e9-8751-5d7df47b0b4a.jpg)

### 2.3.4 Vložiť záznam o poskytnutej službe
![posk_služba_stavový](https://user-images.githubusercontent.com/36454856/55640637-5905ad80-57cc-11e9-8e6a-ec8639a45c67.jpg)

### 2.3.5 Týždenný výkaz platieb
![týždenný-výkaz-platieb](https://user-images.githubusercontent.com/36454856/55640639-5905ad80-57cc-11e9-9403-979f20bcb21c.jpg)

### 2.3.6 Týždenný výkaz poskytovateľa
![týždenný-výkaz-poskytovatela](https://user-images.githubusercontent.com/36454856/55640641-599e4400-57cc-11e9-99e3-6d04c784a3ad.jpg)

### 2.3.7 Týždenný výkaz člena
![týždenný-výkaz-člena](https://user-images.githubusercontent.com/36454856/55640638-5905ad80-57cc-11e9-9660-d46acf9ce8fe.jpg)

## 2.4 Návrh používateľského rozhrania/Navigácia aplikáciou

Navigácia aplikáciou je prostredníctvom šípiek, ktoré odkazujú na možnú nasledujúcu obrazovku.

### 0. Menu
![01](https://user-images.githubusercontent.com/36454856/55595731-95da9180-5745-11e9-90ff-c9eacd5bf65e.jpg)

### 1. Prihlásenie operátora
![02](https://user-images.githubusercontent.com/36454856/55595732-95da9180-5745-11e9-9eef-ca1838cf9b40.jpg)

### 1.1 Menu - operátor
![03](https://user-images.githubusercontent.com/36454856/55595733-95da9180-5745-11e9-8742-6b3f1990a581.jpg)

### 1.1.1 Administrácia člena
![04](https://user-images.githubusercontent.com/36454856/55595734-95da9180-5745-11e9-8be2-039ccedb7095.jpg)

### 1.1.1.1 Pridať člena
![05](https://user-images.githubusercontent.com/36454856/55595736-96732800-5745-11e9-8bc6-992edb93691e.jpg)

### 1.1.1.5 Zobraziť člena
![06](https://user-images.githubusercontent.com/36454856/55595737-96732800-5745-11e9-8318-d245f2e8c793.jpg)

### 1.1.1.2 Upraviť člena - výber
![07](https://user-images.githubusercontent.com/36454856/55595738-96732800-5745-11e9-8047-95995f2c58d3.jpg)

### 1.1.1.2.1 Upraviť člena 
![08](https://user-images.githubusercontent.com/36454856/55595739-970bbe80-5745-11e9-8067-bedf0e817df8.jpg)

### 1.1.1.3 Zobraziť člena - výber
![09](https://user-images.githubusercontent.com/36454856/55595740-970bbe80-5745-11e9-905d-5c1eb6bdd123.jpg)

### 1.1.1.3.1 Zobraziť člena
![10](https://user-images.githubusercontent.com/36454856/55595741-970bbe80-5745-11e9-83d4-02edb916b626.jpg)

### 1.1.1.4 Aktualizácia členstva - výber
![11](https://user-images.githubusercontent.com/36454856/55595742-970bbe80-5745-11e9-9906-b6cee015ecf9.jpg)

### 1.1.1.4.1 Aktualizácia členstva
![12](https://user-images.githubusercontent.com/36454856/55595743-970bbe80-5745-11e9-95d6-05ded81ca727.jpg)

### 1.1.2 Administrácia poskytovateľa
![13](https://user-images.githubusercontent.com/36454856/55595745-97a45500-5745-11e9-9af2-e310f84c7562.jpg)

### 1.1.2.1 Pridať poskytovateľa
![14](https://user-images.githubusercontent.com/36454856/55595746-97a45500-5745-11e9-9202-c4be63a567a1.jpg)

### 1.1.2.4 Zobraziť poskytovateľa
![15](https://user-images.githubusercontent.com/36454856/55595747-97a45500-5745-11e9-8600-60e978ae72a9.jpg)

### 1.1.2.2 Upraviť poskytovateľa - výber
![16](https://user-images.githubusercontent.com/36454856/55595748-97a45500-5745-11e9-8573-784f66694048.jpg)

### 1.1.2.2.1 Upraviť poskytovateľa
![17](https://user-images.githubusercontent.com/36454856/55595749-97a45500-5745-11e9-8071-ac926bdd09fa.jpg)

### 1.1.2.3 Zobraziť poskytovateľa - výber
![18](https://user-images.githubusercontent.com/36454856/55595750-983ceb80-5745-11e9-9dbe-5b1f80c5f3cb.jpg)

### 1.1.2.3.1 Zobraziť poskytovateľa
![19](https://user-images.githubusercontent.com/36454856/55595751-983ceb80-5745-11e9-884f-980ecd6bb425.jpg)

### 1.1.3 Administrácia služieb
![20](https://user-images.githubusercontent.com/36454856/55595752-983ceb80-5745-11e9-8784-be326f1d2e7d.jpg)

### 1.1.3.1 Pridať službu
![21](https://user-images.githubusercontent.com/36454856/55595753-983ceb80-5745-11e9-94b4-2ffafd7c9138.jpg)

### 1.1.3.4 Zobraziť služby
![22](https://user-images.githubusercontent.com/36454856/55595754-983ceb80-5745-11e9-8e2c-e5fb2e5d9a79.jpg)

### 1.1.3.2 Upraviť službu - výber
![23](https://user-images.githubusercontent.com/36454856/55595755-98d58200-5745-11e9-8a42-36c945120fd5.jpg)

### 1.1.3.2.1 Upraviť službu
![24](https://user-images.githubusercontent.com/36454856/55595756-98d58200-5745-11e9-8fe3-b4ba9b0b338c.jpg)

### 1.1.3.3 Zobraziť službu - výber
![25](https://user-images.githubusercontent.com/36454856/55595757-98d58200-5745-11e9-88b1-e6271c175b9e.jpg)

### 1.1.3.3.1 Zobraziť službu
![26](https://user-images.githubusercontent.com/36454856/55595758-98d58200-5745-11e9-9886-35a6bcb8a29e.jpg)

### 2 Prihlásenie poskytovateľa
![27](https://user-images.githubusercontent.com/36454856/55595759-996e1880-5745-11e9-9f1b-5099fbe32b1b.jpg)

### 2.1 Menu - poskytovateľ
![28](https://user-images.githubusercontent.com/36454856/55595760-996e1880-5745-11e9-8abc-ed4f61aa16b2.jpg)

### 2.1.1 Vložiť záznam o poskytnutej službe
![29](https://user-images.githubusercontent.com/36454856/55595761-996e1880-5745-11e9-9d00-a5ad87408071.jpg)

### 2.1.3 Zobrazenie poskytnutých služieb
![30](https://user-images.githubusercontent.com/36454856/55595762-996e1880-5745-11e9-8184-bc967593b2c0.jpg)

### 2.1.2 Týždenný výkaz poskytovateľa
![31](https://user-images.githubusercontent.com/36454856/55595763-996e1880-5745-11e9-84ba-b6708d19e023.jpg)

### 3 Prihlásenie manažéra
![32](https://user-images.githubusercontent.com/36454856/55595764-996e1880-5745-11e9-9c5f-69f437ef93d4.jpg)

### 3.1 Menu - manažér
![33](https://user-images.githubusercontent.com/36454856/55595765-9a06af00-5745-11e9-84e4-80e760f330c8.jpg)

Postupy v možnostiach 3.1.1, 3.1.2 a 3.1.3 sú identické s postupmi prihláseného operátora, pretože manažér dedí od operátora funkcie.

### 3.1.4 Týždenný výkaz platieb
![34](https://user-images.githubusercontent.com/36454856/55595766-9a06af00-5745-11e9-9cf7-de7cf1689966.jpg)

### 3.1.5 Týždenný výkaz poskytovateľa - výber
![35](https://user-images.githubusercontent.com/36454856/55595768-9a06af00-5745-11e9-8905-b51d03ecb060.jpg)

### 3.1.5.1 Týždenný výkaz poskytovateľa
![36](https://user-images.githubusercontent.com/36454856/55595769-9a06af00-5745-11e9-83ad-e9a116b05335.jpg)

### 3.1.6 Týždenný výkaz člena - výber
![37](https://user-images.githubusercontent.com/36454856/55595770-9a9f4580-5745-11e9-8780-21921c2274b5.jpg)

### 3.1.6.1 Týždenný výkaz člena
![38](https://user-images.githubusercontent.com/36454856/55595771-9a9f4580-5745-11e9-882c-36dd70e66d90.jpg)

## 2.5 Aplikačný objektový model
![aplikačný objektový model-1](https://user-images.githubusercontent.com/36454856/57195465-342f6200-6f53-11e9-8164-5ccb51fbfc9a.jpg)

## 2.6 Viacvrstvový class diagram
![diagram package-1](https://user-images.githubusercontent.com/36454856/55669372-ab9ba400-5876-11e9-8c11-ae99023ef7c4.jpg)

## 2.7 Návrh architektúry
### 2.7.1 Deployment diagram
![deployment diagram](https://user-images.githubusercontent.com/36454856/57181572-e7398600-6e95-11e9-8e9b-1deb45a5f341.jpg)

### 2.7.2 Komponent diagram
![komponent-1](https://user-images.githubusercontent.com/36454856/55674692-38b31d00-58b8-11e9-9fb0-23a41d28435c.jpg)
# 3 Miľník

## 3.1 Popis architektúry systému
* _**Komponent diagram (softvér)**_ - znázorňuje softvérové rozdelenie aplikácie. V našej webovej aplikácií užívatelia využívajú funkcie, ku ktorým majú oprávnený prístup. Poskytovateľ zo svojho rozhrania môže pridávať poskytnutú službu a zobraziť si svoj týždenný výkaz. Operátor môže prostredníctvom svojho užívateľského rozhrania vykonávať operácie s členmi, poskytovateľmi a službami. Prístup k týmto funkciám dedí manažér, ktorý si môže zároveň zobrazovať súhrnný, poskytovateľský či členský výkaz.

* _**Deployment diagram (hardvér)**_ - znázorňuje fyzické rozdelenie aplikácie. Keďže ide o webovú aplikáciu, klient sa pripája cez webový prehliadač na vlastnom zariadení a cez internet má prístup k aplikácií ktorá beží na serveri. V skutočnej verzii našej aplikácie nedošlo k žiadnym zmenám v pôvodnom návrhu architektúry, keďže tento diagram popisuje skutočný hardvérový stav. Device užívateľ predstavuje zariadenie používateľa (počítač, tablet, mobil). V podstate, to predstavuje akékoľvek zariadenie, ktoré umožňuje otvoriť webový prehliadač a podporuje HTML 5. Device webový server predstavuje fyzické umiestnenie webovej aplikácie, ku ktorej pristupujeme pomocou protokolu http. Aplikácia potrebuje komunikovať so databázovým serverom. V našom prípade ako úložisko dát využívame databázový systém MySQL, ktorý je umiestnený na externom serveri.

## 3.2 Funkčný model - popis algoritmov metód prostredníctvom Activity Diagramov
Funkčné model softvéru sa nachádza vyššie v bode 2.2 a Activity diagramy, ktoré popisujú algoritmy metód sú uvedené v bude 2.1.

## 3.3 Fyzický model DB,  Zmena V/V
### 3.3.1 Fyzický model DB
![fyzicky_model_3milnik-fitness](https://user-images.githubusercontent.com/36454856/57182060-5cf42080-6e9b-11e9-8052-ffb5a36ba264.jpg)

### 3.3.2 Zmena V/V
Oproti návrhu obrazoviek sa V/V obrazovky pri implementácii nezmenili, pri formulároch pridania (člena, poskytovateľa, služby) sa pridalo pole pridania čísla/kódu a pri prihlasovaní poskytovateľa sa namiesto dvoch polí (meno a heslo) implementovalo len jedno vstupné pole na zadanie čísla poskytovateľa. Zmenil sa taktiež dizajn, avšak funkcionalita webovej aplikácie zostala rovnaká. 

## 3.4 Testovacie scenáre
### 3.4.1 Testovací scenár - administrácia člena
![scenare-1](https://user-images.githubusercontent.com/36454856/57182533-63d16200-6ea0-11e9-9203-02347c6383d8.jpg)

### 3.4.2 Testovací scenár - administrácia poskytovateľa
![scenare-2](https://user-images.githubusercontent.com/36454856/57182534-63d16200-6ea0-11e9-8a9c-199673d5739e.jpg)

### 3.4.3 Testovací scenár - administrácia služieb
![scenare-3](https://user-images.githubusercontent.com/36454856/57182535-63d16200-6ea0-11e9-9654-4ec8575e76d7.jpg)

### 3.4.4 Testovací scenár - Vložiť záznam o poskytnutej službe
![scenare-4](https://user-images.githubusercontent.com/36454856/57182536-63d16200-6ea0-11e9-8386-b68a6d972649.jpg)

### 3.4.5 Testovací scenár - Vytvoriť týždenné výkazy
![scenare-5](https://user-images.githubusercontent.com/36454856/57182537-6469f880-6ea0-11e9-8664-640b51898ec3.jpg)

### 3.4.6 Testovací scenár - Týždenný výkaz platieb
![scenare-6](https://user-images.githubusercontent.com/36454856/57182538-6469f880-6ea0-11e9-8621-2411c553c709.jpg)

### 3.4.7 Testovací scenár - Týždenný výkaz poskytovateľa
![scenare-7](https://user-images.githubusercontent.com/36454856/57182539-6469f880-6ea0-11e9-8252-c4e5c310984f.jpg)

### 3.4.8 Testovací scenár - Týždenný výkaz člena
![scenare-8](https://user-images.githubusercontent.com/36454856/57182540-6469f880-6ea0-11e9-8dec-2881242708ad.jpg)

## 3.5 Používateľská príručka k fungujúcej aplikácii
V používateľskej príručke poukážeme na funkcionality systému pre každý typ užívateľa, ktorý môže so systémom pracovať. Používateľská príručka slúži ako prehľadný návod pre jednotlivých používateľov, vďaka ktorému vykonajú potrebné činnosti v aplikácií.

### 3.5.1 Úvodná obrazovka
Pri zapnutí aplikácie sa zobrazí úvodná obrazovka, v ktorej daný používateľ označí, akým typom užívateľa je, teda či je poskytovateľ, manažér alebo operátor (viď obrázok 1). Každý typ užívateľa má v systéme odlišné práva.

![01](https://user-images.githubusercontent.com/36454856/57180353-37115080-6e88-11e9-8b72-3549b7bd5802.JPG)
_obrázok 1 - úvodná obrazovka_

### 3.5.2 Prihlásenie
Po uvedení typu používateľa je potrebné pre všetkých používateľov, aby sa prihlásili (obrázok 2) pomocou svojho ID a hesla. Systém tieto údaje okamžite porovná s údajmi v databáze. Pre úplnosť je potrebné povedať, že prístup do systému má len 1 používateľ s právomocami manažéra a 1 s právomocami operátora. Čo sa týka poskytovateľov, do systému sa môže prihlásiť každý poskytovateľ, ktorý zadá správne ID (meno = heslo). Každého poskytovateľa do systému pridáva operátor.

![02](https://user-images.githubusercontent.com/36454856/57180354-37a9e700-6e88-11e9-976f-32269a19c546.JPG)
_obrázok 2 - login_

### 3.5.3 Poskytovateľ
* _**Úvodná obrazovka poskytovateľa**_ - používateľ prihlásený ako poskytovateľ má v systéme práva na pridávanie poskytnutých služieb, ktoré poskytol členom fitness centra, a na zobrazovanie svojich týždenných výkazov tj. zoznamu služieb, ktoré poskytol jednotlivým členom v uplynulom týždni, a aká suma by mu za ne mala byť vyplatená (obrázok 3).

![03](https://user-images.githubusercontent.com/36454856/57186331-a7968c80-6edd-11e9-8da1-85d29c46a4de.JPG)
_obrázok 3 - úvodná obrazovka poskytovateľ_

* _**Vložiť záznam o poskytnutej službe**_ - táto funkcionalita je najdôležitejšou funkcionalitou systému. Poskytovateľovi sa po zvolení možnosti „Vložiť záznam o poskytnutej službe“ zobrazí formulár pre pridanie poskytnutej služby, v ktorom musí vyplniť všetky povinné polia (obrázok 4). Po úspešnom vyplnení potrebných polí je záznam o poskytnutej službe pridaný do databázy poskytnutých služieb, o čom je užívateľ oboznámený.

![04](https://user-images.githubusercontent.com/36454856/57180356-37a9e700-6e88-11e9-87f8-6106bde27a8b.JPG)
_obrázok 4 - pridanie poskytnutej služby_

* _**Vyžiadanie týždenného výkazu**_ - pri zvolení možnosti vyžiadať týždenný výkaz v úvodnej obrazovke poskytovateľa sa poskytovateľovi zobrazí týždenný výkaz jeho poskytnutých služieb (obrázok 5), ktoré vykonal v uplynulom týždni, ktorým členom tieto služby poskytol, v ktorý deň, a podobne.

![05](https://user-images.githubusercontent.com/36454856/57180358-37a9e700-6e88-11e9-9fec-47e49dc825cf.JPG)
_obrázok 5 - týždenný výkaz poskytovateľa_

### 3.5.4 Operátor
* _**Úvodná obrazovka operátora**_ - operátor môže v systéme administrovať (pridávať, upravovať a zobrazovať) údaje o poskytovateľoch, členoch, a službách. Po úspešnom prihlásení sa mu zobrazí obrazovka (obrázok 6), v ktorej si môže vybrať, s akým typom údajov chce pracovať. Hneď v úvode je nutné povedať, že všetky autorizácie, ktoré má v systéme operátor, má aj manažér.

![06](https://user-images.githubusercontent.com/36454856/57180484-30370d80-6e89-11e9-8419-ea5cfa0352ca.JPG)
_obrázok 6 - úvodná obrazovka operátora_

* _**Administrácia členov, poskytovateľov, služieb**_ - po kliknutí na jednu z administrácií sa mu zobrazia možnosti, či chce údaje databázy zobraziť, upraviť alebo pridať nový záznam. Ilustráciu pre administráciu služieb možno vidieť na obrázku 7. Táto obrazovka však vyzerá rovnako aj pri administrácií poskytovateľov. Pri administrácií členov je naviac možnosť upraviť členstvo, ktorú ešte spomenieme neskôr.

![07](https://user-images.githubusercontent.com/36454856/57180485-30370d80-6e89-11e9-9572-5ebfb49fead6.JPG)
_obrázok 7 - administrácia služieb_

* _**Pridanie členov, poskytovateľov, služieb**_ - pri zvolení Pridať službu (člena, poskytovateľa) sa operátorovi zobrazí formulár pre pridanie, v ktorom musí vyplniť všetky povinné polia (obrázok 8). Po úspešnom vyplnení potrebných polí je záznam pridaný do databázy, o čom je užívateľ oboznámený. Následne sa zobrazí obrazovka s celou databázou, do ktorej bol záznam pridaný.

![08](https://user-images.githubusercontent.com/36454856/57180487-30cfa400-6e89-11e9-822a-20de0a006ec6.JPG)
_obrázok 8 - pridanie služby_

* _**Upraviť, zobraziť členov, poskytovateľov, služby**_ - po zvolení možnosti Upraviť službu (člena, poskytovateľa) sa operátorovi zobrazí obrazovka s drop-down listom (rozbaľovacím listom), z ktorého si operátor vyberie službu (člena, poskytovateľa), ktorú chce upraviť (obrázok 9). Po vybratí konkrétneho objektu, ktorý chce operátor zmeniť, sa mu zobrazí formulár s jeho aktuálnymi údajmi, ktoré operátor podľa potreby zmení (obrázok 10). Po úspešnom vyplnení potrebných polí je upravený záznam pridaný do databázy, o čom je užívateľ opäť oboznámený. Následne sa zobrazí obrazovka s celou databázou, do ktorej bol záznam pridaný. Pri zvolení možnosti Zobraziť ide o obdobný postup, operátorovi sa zobrazí rozbaľovací list, kde si vyberie, ktoré údaje chce zobraziť, a vybraný údaj sa mu zobrazí na obrazovke (obrázok 11).

![09](https://user-images.githubusercontent.com/36454856/57180488-30cfa400-6e89-11e9-824b-5a04fa097140.JPG)
_obrázok 9 - upravenie služby – rozbaľovací list_

![10](https://user-images.githubusercontent.com/36454856/57180490-30cfa400-6e89-11e9-9310-92e8ec1dcfdf.JPG)
_obrázok 10 - upravenie služby - formulár_

![11](https://user-images.githubusercontent.com/36454856/57180650-1dbdd380-6e8b-11e9-811f-91d73a81fc15.JPG)
_obrázok 11 - zobrazenie služby_

* _**Aktualizácia členstva**_ - poslednou funkciou operátora je aktualizácia členstva. Operátor systému po zaplatení poplatku člena a prihlásení sa do systému zvolí možnosť Aktualizovať členstvo. Tu sa mu zobrazí obrazovka s rozbaľovacím listom, ktorý mu ponúka na výber zo všetkých neaktívnych členov (obrázok 12). Operátor si vyberie člena a kliknutím na „Vybrať člena“ vyberie člena, ktorému chce aktualizovať členstvo.  Následne vyberie platnosť členstva a kliknutím na „Aktualizovať členstvo“ má člen aktualizované svoje členstvo (obrázok 13). Po aktualizácií členstva sa zobrazí výpis z databázy členov (obrázok 14).

![12](https://user-images.githubusercontent.com/36454856/57180651-1dbdd380-6e8b-11e9-8ec9-e1222f27cce4.JPG)
_obrázok 12 - aktualizovať členstvo – rozbaľovací list_

![13](https://user-images.githubusercontent.com/36454856/57180681-67a6b980-6e8b-11e9-9b0d-22ac67b27d69.JPG)
_obrázok 13 - aktualizovať členstvo – výber platnosti_

![14](https://user-images.githubusercontent.com/36454856/57180680-67a6b980-6e8b-11e9-81b6-b2ea3dfc2f17.JPG)
_obrázok 14 - aktualizovať členstvo – zobrazenie členov_

### 3.5.5 Manažér
* _**Úvodná obrazovka manažér**_ - ako už bolo spomenuté, manažér má v systéme všetky autorizácie, ktoré má aj operátor. To znamená, že celá príručka pre operátora je vhodná aj pre manažéra. Okrem týchto práv však má prihlásený manažér na svojej úvodnej obrazovke aj iné možnosti a to Zobraziť výkaz poskytovateľa, Zobraziť výkaz člena, a Zobraziť týždenný výkaz platieb (obrázok 15).

![15](https://user-images.githubusercontent.com/36454856/57186263-5508a080-6edc-11e9-968e-901dbb06e9b4.JPG)
_obrázok 15 - úvodná obrazovka manažér_

* _**Vyžiadať týždenný výkaz poskytovateľa/ člena**_ - manažérovi sa po zvolení možnosti „Vyžiadať týždenný výkaz poskytovateľa“ / „Vyžiadať týždenný výkaz člena“ zobrazí rozbaľovací list, v ktorom sú na výber všetci poskytovatelia/členovia (obrázok 16). Z tohto zoznamu si vyberie konkrétneho poskytovateľa/člena, ktorého výkaz si chce pozrieť, a po potvrdení výberu sa mu zobrazí týždenný výkaz daného poskytovateľa/člena (obrázok 17).

![16](https://user-images.githubusercontent.com/36454856/57180956-27950600-6e8e-11e9-9ddf-96005813e887.JPG)
_obrázok 16 - výber poskytovateľa/člena_

![17](https://user-images.githubusercontent.com/36454856/57180957-282d9c80-6e8e-11e9-9b3f-67c703f42883.JPG)
_obrázok 17 - výkaz poskytovateľa/člena_

* _**Zobrazenie týždenného výkazu platieb**_ - po zvolení možnosti „Zobraziť týždenný výkaz platieb“ sa manažérovi zobrazí hlavný výkaz (obrázok 18), ktorý obsahuje záznamy všetkých poskytovateľov, ktorý v danom týždni poskytli nejaké služby, počet poskytnutých služieb a suma, ktorá im má byť vyplatená. V poslednom riadku je celkový počet služieb za všetkých poskytovateľov a celková suma poskytovateľov, ktorá má byť spolu vyplatená.

![18](https://user-images.githubusercontent.com/36454856/57180958-282d9c80-6e8e-11e9-9ee1-764ed9aa26a9.JPG)
_obrázok 18 - týždenný výkaz platieb_

## 3.6 Webová aplikácia

### 3.6.1 Tvorba webovej aplikácie
Na vytvorenie webovej aplikácie sa použili nasledujúce jazyky:
* značkovací jazyk HTML;
* štýlový jazyk CSS;
* skriptovací jazyk PHP;
* dopytovací jazyk SQL;
* skriptovací jazyk JavaScript.

Pri tvorbe webovej aplikácie sa použili programy:
* WAMPSERVER;
* Notepad++;

Webová aplikácia je umiestnená na lokálnom serveri (localhoste).  Pre prístup na lokálny databázový server a k databáze centra sú v súbore _**config.php**_ nastavené tieto prihlasovacie údaje: 
![config-1](https://user-images.githubusercontent.com/36454856/57192993-f6244500-6f36-11e9-86e1-30e944ae894f.jpg)

### 3.6.2 Používateľské práva

* Operátor: 
  * meno: JKilik
  * heslo: 7jhGXk

* Manažér: 
  * meno: MJalc
  * heslo: rV3yu5

* Príklad poskytovateľa: 
  * meno: 016894258

### 3.6.3 Popis vybraných kódov aplikácie

#### 3.6.3.1 Aktualizovať členstvo
##### 3.6.3.1.1 administracia_clena.php
![administracia_clena php-1](https://user-images.githubusercontent.com/36454856/57193730-d6911a80-6f3e-11e9-98c5-52b0fb341c59.jpg)

##### 3.6.3.1.2 server_administracia_clena.php
![server_administracia_clena php-1](https://user-images.githubusercontent.com/36454856/57193918-cb3eee80-6f40-11e9-9310-392992911796.jpg)

##### 3.6.3.1.3 aktualizacia_clenstva_vyber.php

![aktualizacia_clenstva_vyber php-1](https://user-images.githubusercontent.com/36454856/57194171-ea8b4b00-6f43-11e9-9841-7d8b314ab5ab.jpg)
![aktualizacia_clenstva_vyber php-2](https://user-images.githubusercontent.com/36454856/57194172-ea8b4b00-6f43-11e9-8a37-3fbf175e8c0d.jpg)

##### 3.6.3.1.4 server_aktualizacia_clenstva_vyber.php
![server_aktualizacia_clenstva_vyber php-1](https://user-images.githubusercontent.com/36454856/57194402-e44a9e00-6f46-11e9-97f2-646e34cfdc88.jpg)

##### 3.6.3.1.5 aktualizacia_clenstva.php

![aktualizacia_clenstva php-1](https://user-images.githubusercontent.com/36454856/57194535-5e2f5700-6f48-11e9-86fa-c4c01a64c787.jpg)
![aktualizacia_clenstva php-2](https://user-images.githubusercontent.com/36454856/57194536-5e2f5700-6f48-11e9-9d69-b3e85cf55ba8.jpg)
![aktualizacia_clenstva php-3](https://user-images.githubusercontent.com/36454856/57194537-5e2f5700-6f48-11e9-8656-e8a4ff32641e.jpg)

##### 3.6.3.1.6 server_aktualizacia_clenstva.php
![server_aktualizacia_clenstva php-1](https://user-images.githubusercontent.com/36454856/57194722-5375c180-6f4a-11e9-8f84-d38cdb87dfc9.jpg)
![server_aktualizacia_clenstva php-2](https://user-images.githubusercontent.com/36454856/57194723-5375c180-6f4a-11e9-80fa-410182420f4c.jpg)

#### 3.6.3.2 Vložiť záznam o poskytnutej službe
Validácia členov v menu prebehne rovnako ako pri aktualizovaní členstva.

##### 3.6.3.2.1 pridat_poskytnutu_sluzbu.php
![pridat_poskytnutu_sluzbu php-1](https://user-images.githubusercontent.com/36454856/57194918-e0ba1580-6f4c-11e9-933f-6009f26fa4a4.jpg)
![pridat_poskytnutu_sluzbu php-2](https://user-images.githubusercontent.com/36454856/57194919-e0ba1580-6f4c-11e9-8ca0-d0c047f0d9dc.jpg)

##### 3.6.3.2.2 server_pridat_poskytnutu_sluzbu.php
![server_pridat_poskytnutu_sluzbu php-1](https://user-images.githubusercontent.com/36454856/57195155-a43be900-6f4f-11e9-8323-c7e232aa8fc9.jpg)
![server_pridat_poskytnutu_sluzbu php-2](https://user-images.githubusercontent.com/36454856/57195156-a43be900-6f4f-11e9-97d3-d20b1b592c49.jpg)

#### 3.6.3.3 Týždenný výkaz poskytovateľa
![tyzdenny vykaz-1](https://user-images.githubusercontent.com/36454856/57193504-1c001880-6f3c-11e9-8a33-0a35d1bde9fb.jpg)
![tyzdenny vykaz-2](https://user-images.githubusercontent.com/36454856/57193505-1c001880-6f3c-11e9-9784-60e8d2975947.jpg)
![tyzdenny vykaz-3](https://user-images.githubusercontent.com/36454856/57193506-1c001880-6f3c-11e9-9bb3-17f17ac5caaf.jpg)
![tyzdenny vykaz-4](https://user-images.githubusercontent.com/36454856/57193507-1c001880-6f3c-11e9-9b2f-e55b439d1ffd.jpg)
![tyzdenny vykaz-5](https://user-images.githubusercontent.com/36454856/57193508-1c001880-6f3c-11e9-866a-53ea0c9452aa.jpg)

### 3.6.4 Fragmenty kódu implementujúce základné správanie
Body 3.6.3.1, 3.6.3.2, 3.6.2.3 taktiež vyjadrujú základné správanie aplikácie.

#### 3.6.4.1 Login
##### 3.6.4.1.1 prihlasenie_operator.php
![login-1](https://user-images.githubusercontent.com/36454856/57186660-ae280280-6ee3-11e9-9b95-5fdf44342e92.jpg)

##### 3.6.4.1.2 server_operator.php
![login-2](https://user-images.githubusercontent.com/36454856/57186661-aec09900-6ee3-11e9-800a-a190c3238ad2.jpg)

#### 3.6.4.2 Výkaz (platieb)
##### 3.6.4.2.1 tyzdenny_vykaz_platieb.php
![vykaz-1](https://user-images.githubusercontent.com/36454856/57186703-4cb46380-6ee4-11e9-844a-c11654d7af37.jpg)
![vykaz-2](https://user-images.githubusercontent.com/36454856/57186704-4cb46380-6ee4-11e9-8a45-09dc403f7dbd.jpg)
![vykaz-3](https://user-images.githubusercontent.com/36454856/57186702-4cb46380-6ee4-11e9-96bb-53e9685f7783.jpg)

#### 3.6.4.3 Pridanie
##### 3.6.4.3.1 pridat_clena.php
![administracia kod-01](https://user-images.githubusercontent.com/36454856/57186811-137cf300-6ee6-11e9-8fb9-246c089f24f3.jpg)

##### 3.6.4.3.2 server_clen.php
![administracia kod-02](https://user-images.githubusercontent.com/36454856/57186812-14158980-6ee6-11e9-86e8-d7e391339bee.jpg)
![administracia kod-03](https://user-images.githubusercontent.com/36454856/57186813-14158980-6ee6-11e9-91cd-872ae2cb2c6b.jpg)

#### 3.6.4.4 Výber (úprava)
##### 3.6.4.4.1 upravit_clena_vyber.php
![administracia kod-04](https://user-images.githubusercontent.com/36454856/57186815-14158980-6ee6-11e9-90d7-e15c72520954.jpg)

##### 3.6.4.4.2 server_clen_uprava_vyber.php
![administracia kod-05](https://user-images.githubusercontent.com/36454856/57186816-14158980-6ee6-11e9-9324-e79f1975c34e.jpg)

#### 3.6.4.5 Úprava
##### 3.6.4.5.1 uprava_clena.php
![administracia kod-06](https://user-images.githubusercontent.com/36454856/57186817-14158980-6ee6-11e9-8478-df2d2634579e.jpg)
![administracia kod-07](https://user-images.githubusercontent.com/36454856/57186818-14ae2000-6ee6-11e9-9a85-0e57b0f10455.jpg)

##### 3.6.4.5.2 server_uprava_clen.php
![administracia kod-08](https://user-images.githubusercontent.com/36454856/57186819-14ae2000-6ee6-11e9-82b0-b58ed7918b50.jpg)

#### 3.6.4.6 Zobrazenie
##### 3.6.4.5.1 zobraz_clena.php
![administracia kod-09](https://user-images.githubusercontent.com/36454856/57186820-14ae2000-6ee6-11e9-9adb-ce6899007c54.jpg)
![administracia kod-10](https://user-images.githubusercontent.com/36454856/57186821-14ae2000-6ee6-11e9-9dcc-7a290d1b440c.jpg)