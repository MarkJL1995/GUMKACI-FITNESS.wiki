# IS pre Fitness centrum Gumkáči
![logo](https://user-images.githubusercontent.com/36454856/53507045-76ea3f00-3ab7-11e9-98ae-3719440f98c4.jpg)

## Organizačná štruktúra tímu

Náš tím je zložený zo štyroch členov, kde každý jednotlivý člen má vymedzené úlohy, ktoré vykonáva vždy po dohode s teamleaderom a zvyšnými členmi tímu. Všetci členovia tímu svoje návrhy riešení konzultujú s ostatnými členmi, s ktorými sa dospeje k finálnemu riešeniu.

| Meno a priezvisko | Pozícia |  Podiel na 1. miľníku| Podiel na 2. miľníku|  Podiel na 3. miľníku|   
| --- | --- | --- | --- | --- |
| Bc. Marek Jalč | Teamleader | 25 %| 25 %| - |
| Bc. Michal Illés | Člen | 25 %| 25 %| - |
| Bc. Jozef Kilik | Člen | 25 %| 25 %| - |
| Bc. Petra Baxová | Člen | 25 %| 25 %| - |

Komunikácia medzi členmi prebieha prostredníctvom sociálnej siete Facebook, kde bol zriadený skupinový chat, prostredníctvom ktorého sa posielajú správy alebo prijímajú hovory. Tím sa pravidelne stretáva a prostredníctvom brainstormingu sa tvoria nové nápady a riešia problémy.

# 1 Špecifikácia programového systému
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
![Domenovy_github_final](https://user-images.githubusercontent.com/36454856/54077463-cfd88500-42b8-11e9-88c1-0eb1cfb22e39.jpg)


## 1.6 Analytický model tried
![Analyticky_github_final](https://user-images.githubusercontent.com/36454856/54077462-cfd88500-42b8-11e9-87b4-60bb88f587ea.jpg)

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