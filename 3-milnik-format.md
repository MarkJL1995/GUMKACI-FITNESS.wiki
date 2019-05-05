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
Po uvedení typu používateľa je potrebné pre všetkých používateľov, aby sa prihlásili (obrázok 2) pomocou svojho ID a hesla. Systém tieto údaje okamžite porovná s údajmi v databáze. Pre úplnosť je potrebné povedať, že prístup do systému má len 1 používateľ s právomocami manažéra a 1 s právomocami operátora. Čo sa týka poskytovateľov, do systému sa môže prihlásiť každý poskytovateľ, ktorý zadá správne ID. Každého poskytovateľa do systému pridáva operátor.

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

## 3.6 Implementácia - tvorba webu
### 3.6.1 Tvorba webovej aplikácie
Na vytvorenie webovej aplikácie sa použili nasledujúce jazyky:
* značkovací jazyk HTML;
* štýlový jazyk CSS;
* skriptovací jazyk PHP;
* dopytovací jazyk SQL;
* skriptovací jazyk JavaScript.

### 3.6.2 Popis vybraného kódu aplikácie

#### 3.6.2.1 Vložiť záznam o poskytnutej službe
#### 3.6.2.2 Aktualizovať členstvo
#### 3.6.2.3 Týždenný výkaz poskytovateľa

### 3.6.3 Fragmenty kódu implementujúce základné správanie
#### 3.6.3.1 Login
##### 3.6.3.1.1 prihlasenie_operator.php
![login-1](https://user-images.githubusercontent.com/36454856/57186660-ae280280-6ee3-11e9-9b95-5fdf44342e92.jpg)

##### 3.6.3.1.2 server_operator.php
![login-2](https://user-images.githubusercontent.com/36454856/57186661-aec09900-6ee3-11e9-800a-a190c3238ad2.jpg)

#### 3.6.3.2 Výkaz (platieb)
##### 3.6.3.2.1 tyzdenny_vykaz_platieb.php
![vykaz-1](https://user-images.githubusercontent.com/36454856/57186703-4cb46380-6ee4-11e9-844a-c11654d7af37.jpg)
![vykaz-2](https://user-images.githubusercontent.com/36454856/57186704-4cb46380-6ee4-11e9-8a45-09dc403f7dbd.jpg)
![vykaz-3](https://user-images.githubusercontent.com/36454856/57186702-4cb46380-6ee4-11e9-96bb-53e9685f7783.jpg)

#### 3.6.3.3 Pridanie
##### 3.6.3.3.1 pridat_clena.php
![administracia kod-01](https://user-images.githubusercontent.com/36454856/57186811-137cf300-6ee6-11e9-8fb9-246c089f24f3.jpg)

##### 3.6.3.3.2 server_clen.php
![administracia kod-02](https://user-images.githubusercontent.com/36454856/57186812-14158980-6ee6-11e9-86e8-d7e391339bee.jpg)
![administracia kod-03](https://user-images.githubusercontent.com/36454856/57186813-14158980-6ee6-11e9-91cd-872ae2cb2c6b.jpg)

#### 3.6.3.4 Výber (úprava)
##### 3.6.3.4.1 upravit_clena_vyber.php
![administracia kod-04](https://user-images.githubusercontent.com/36454856/57186815-14158980-6ee6-11e9-90d7-e15c72520954.jpg)

##### 3.6.3.4.2 server_clen_uprava_vyber.php
![administracia kod-05](https://user-images.githubusercontent.com/36454856/57186816-14158980-6ee6-11e9-9324-e79f1975c34e.jpg)

#### 3.6.3.5 Úprava
##### 3.6.3.5.1 uprava_clena.php
![administracia kod-06](https://user-images.githubusercontent.com/36454856/57186817-14158980-6ee6-11e9-8478-df2d2634579e.jpg)
![administracia kod-07](https://user-images.githubusercontent.com/36454856/57186818-14ae2000-6ee6-11e9-9a85-0e57b0f10455.jpg)

##### 3.6.3.5.2 server_uprava_clen.php
![administracia kod-08](https://user-images.githubusercontent.com/36454856/57186819-14ae2000-6ee6-11e9-82b0-b58ed7918b50.jpg)

#### 3.6.3.6 Zobrazenie
##### 3.6.3.5.1 zobraz_clena.php
![administracia kod-09](https://user-images.githubusercontent.com/36454856/57186820-14ae2000-6ee6-11e9-9adb-ce6899007c54.jpg)
![administracia kod-10](https://user-images.githubusercontent.com/36454856/57186821-14ae2000-6ee6-11e9-9dcc-7a290d1b440c.jpg)