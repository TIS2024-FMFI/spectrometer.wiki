### Zápis zo stretnutia

***

#### účastníci
* Lukáš Košina, Alex Juráška, Kristián Rusnák, Lenka Záhradníková

***

#### Vyhotovené tasky z posledného stretnutia
* Zahrnúť komponenty do webovej stránky (Issue#16)
* Pause/Resume kamery (Issue#18)
* Ukladanie a Načítavanie kalibračného súboru (Issue#19)
* Implementovať kalibračné funkcie (Issue#20)

#### Agenda
* Možnosti ukladania dát: Cookies a sessiony
* Návrh a diskusia o zlúčení komponentov
* Návrh systému výberu jazykov (JSON)

***

#### Práca na stretnutí 
* Možnosti ukladania dát: Cookies a sessiony - Tím diskutoval o stratégiách ukladania dát so zameraním na využitie cookies a sessions. Hlavným cieľom bolo definovať najvhodnejšie spôsoby správy údajov používateľov, ktoré by zabezpečili rovnováhu medzi výkonnosťou, bezpečnosťou a používateľskou skúsenosťou. Rozoberali sa rozdiely medzi krátkodobým a dlhodobým ukladaním dát, otázky ochrany súkromia, šifrovania

* Návrh a diskusia o zlúčení komponentov - Tím sa venoval diskusii o zlúčení kamerového, kalibračného a grafového komponentu do jedného celku. Hlavným cieľom bolo zjednodušiť prácu s jednotlivými komponentmi a ich funkciami, optimalizovať vzájomnú spoluprácu a zabezpečiť efektívnejšie spracovanie údajov. Tento krok by mal priniesť lepšiu prehľadnosť, jednoduchšiu údržbu a možnosť rýchlejšieho rozšírenia funkcionalít systému. Diskusia zahŕňala technické aspekty, výzvy integrácie a očakávané prínosy spojené so zlúčením.

* Návrh systému výberu jazykov (JSON) - Tím navrhol využiť formát JSON na implementáciu výberu jazykov. JSON bude slúžiť ako flexibilný a prehľadný spôsob na uchovávanie jazykových textov a prekladov. Tento prístup umožní jednoduchú rozšíriteľnosť o ďalšie jazyky, efektívnu správu existujúcich prekladov a rýchle načítavanie údajov do aplikácie. Diskusia zahŕňala návrh štruktúry súboru, spôsob dynamického načítania jazykových dát a integráciu s užívateľským rozhraním na zmenu jazyka.
***

#### Rozdelenie úloh na ďalší týždeň
* Lukáš - Opraviť bugy pri zastavenej kamere (Issue#31)
* Alex - Spojiť funkcionalitu setupu a recordingu do jedného súboru (Issue#34)
* Lenka - Vytvoriť možnosť výberu jazyka (Issue#32)
* Kristián - Pridať možnosť uložiť aktuálne RGB hodnoty z grafu (Issue#39)

***
#### Plán nasledujúceho stretnutia 
Utorok (26.11.2024):