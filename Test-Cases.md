# Scénáře testování: MyCalculatorv1.exe

Tento dokument obsahuje hierarchicky strukturovaný seznam testovacích případů rozdělený do logických skupin (Test Suites).

---

## 1. Přehled testovacích sad (Test Suites Overview)

| ID sady | Priorita | Název sady testů | Popis |
| :--- | :--- | :--- | :--- |
| **TS-01** | Vysoká | Ověření funkčnosti tlačítek | Kontrola, zda všechna tlačítka v UI reagují na stisk. |
| **TS-02** | Vysoká | Aritmetické operace | Testování správnosti výpočtů (kladná, záporná, celá čísla). |
| **TS-03** | Kritická | Mezní stavy a stabilita | Testování dělení nulou, přetečení a nevalidních vstupů. |

---

## 2. Detaily testovacích případů

### TS-01: Ověření funkčnosti tlačítek
*Cíl: Komplexní ověření stability, odezvy a chování grafického rozhraní (GUI) při interakci.*

| ID | Název testu | Kroky testu | Očekávaný výsledek | Skutečný výsledek | Stav |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01.1** | Číselná klávesnice v UI (0-9) | Postupně kliknout myší na každé číselné tlačítko v rozhraní. | Na displeji se zobrazí sekvence "0123456789". | **CHYBA:** Tlačítko "7" v UI zapisuje číslici "4". Výsledek na displeji: "0123456489". | **FAIL** |
| **TC-01.2** | Funkční operátory v UI (+, -, *, /) | Postupně kliknout na tlačítka operátorů v UI. | Symboly se zobrazují v pořadí: "+-* /". | **CHYBA:** Po stisknutí symbolu násobení "*" se následující operátor duplikuje. Výsledek na displeji: "+-* //". | **FAIL** |
| **TC-01.3** | Tlačítko "=" bez vstupu | Spustit aplikaci a ihned kliknout na "=". | Aplikace nespadne; pole zůstane prázdné nebo 0. | **CHYBA:** Aplikace zobrazí chybovou hlášku "Error!". | **FAIL** |
| **TC-01.4** | Tlačítko "=" po výrazu | Zadat validní výraz (např. "5+5") a kliknout na "=". | Výraz se vyhodnotí a zobrazí se správný výsledek. | Odpovídá očekávání; kalkulačka zobrazí celý výraz i s výsledkem (např. "1+1=2"). | **PASS** |
| **TC-01.5** | Tlačítko "R" (Reset) | Zadat libovolný text a kliknout na "R". | Pole se vymaže a aplikace se vrátí do výchozího stavu. | **CHYBA:** Tlačítko funguje jako "Backspace" (maže pouze poslední znak), nikoliv jako Reset. | **FAIL** |
| **TC-01.6** | Tlačítko "Del" (jeden znak) | Zadat "123" a kliknout jednou na "Del". | Z displeje zmizí poslední znak, zůstane hodnota "12". | **CHYBA:** Tlačítko funguje jako "Clear All" (smaže celý obsah pole), nikoliv jako Delete. | **FAIL** |
| **TC-01.7** | Tlačítko "Del" (prázdné pole) | Kliknout na "Del" při prázdném vstupním poli. | Aplikace na akci nereaguje; nedojde k pádu. | Odpovídá očekávání. Žádná negativní reakce aplikace. | **PASS** |
| **TC-01.8** | Tlačítko "Off" | Kliknout na tlačítko "Off". | Aplikace se okamžitě ukončí a proces se uzavře. | **KRITICKÁ CHYBA:** Aplikace po kliknutí zamrzne a ukončí se až po cca 20 sekundách. Nutné násilné ukončení přes Správce úloh. | **FAIL** |
| **TC-01.9** | Opakovaný stisk operátoru | Kliknout na tlačítka operátorů vícekrát za sebou. | Logika aplikace ošetří vstup (např. ignoruje duplicity). | **CHYBA:** Vstupy `1++1` a `1--1` projdou. Zadání více než dvou operátorů `+`/`-` nebo více než jednoho `*`/`/` vyvolá "Error!". | **FAIL** |
| **TC-01.10** | Rychlé klikání (Stress UI) | Provést sérii velmi rychlých kliknutí na tlačítka. | Rozhraní nezamrzne a všechny vstupy jsou registrovány. | Odpovídá očekávání. GUI zůstává responzivní. | **PASS** |
| **TC-01.11** | Přetečení displeje (Overflow) | Klikat na "9", dokud délka nepřesáhne šířku okna. | Text nepřetéká z pole (řešeno ořezem/posuvníkem). | Odpovídá očekávání. Vizuální pole je správně ošetřeno. | **PASS** |
| **TC-01.12** | Vstup přes Numpad klávesnici | Stisknout klávesu "7" na numerickém bloku fyzické klávesnice. | Na displeji se zobrazí číslice "7". | Odpovídá očekávání; vstup z klávesnice funguje správně na rozdíl od UI tlačítka. | **PASS** |
| **TC-01.13** | Tlačítko "R" během výpočtu | Zadat část výrazu (např. "10 + ") a stisknout "R". | Dojde k okamžitému vymazání celé rozpracované operace. | **FAIL:** Kvůli chybné implementaci (TC-01.5) dojde pouze k smazání posledního znaku, nikoliv celého výrazu. | **FAIL** |
| **TC-01.14** | Vizuální zpětná vazba (Hover) | Najet kurzorem myši na tlačítko bez kliknutí. | Tlačítko vizuálně změní stav (např. změna barvy). | Odpovídá očekávání. Tlačítka reagují na přítomnost kurzoru. | **PASS** |
| **TC-01.15** | Dlouhé držení tlačítka | Stisknout a držet tlačítko "Del" nebo číselné tlačítko. | Aplikace provede akci jednou nebo opakovaně. | Odpovídá očekávání. Akce se provede korektně. | **PASS** |
| **TC-01.16** | Opakovaný stisk stejné číslice | Postupně zadávat stejnou číslici vícekrát za sebou (např. "111", "555", "999") | Na displeji se korektně zobrazí všechny zadané číslice bez ohledu na jejich hodnotu. | CHYBA: Při zadávání sekvence "999" aplikace ignoruje třetí stisk číslice "9". Ostatní číslice (0-8) fungují správně. | **FAIL** |
---

### TS-02: Aritmetické operace
*Cíl: Ověření matematické přesnosti algoritmu, dodržování priority operací a správného zpracování různých číselných řad.*

| ID | Název testu | Kroky testu | Očekávaný výsledek | Skutečný výsledek | Stav |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-02.1** | Základní sčítání | Zadat `125 + 125` a kliknout na `=`. | Výsledek je `250`. | Odpovídá očekávání (vstupy jsou mimo chybové rozsahy). | **PASS** |
| **TC-02.2** | Základní odčítání | Zadat `500 - 150` a kliknout na `=`. | Výsledek je `350`. | Odpovídá očekávání. | **PASS** |
| **TC-02.3** | Odčítání do záporu | Zadat `10 - 20` a kliknout na `=`. | Výsledek je `-10`. | Odpovídá očekávání. | **PASS** |
| **TC-02.4** | Základní násobení | Zadat `12 * 12` a kliknout na `=`. | Výsledek je `144`. | Odpovídá očekávání. | **PASS** |
| **TC-02.5** | Násobení nulou (zprava) | Zadat `999 * 0` a kliknout na `=`. | Výsledek je `0`. | Odpovídá očekávání (chyba se projeví pouze při 0 na začátku). | **PASS** |
| **TC-02.6** | Dělení beze zbytku | Zadat `100 / 4` a kliknout na `=`. | Výsledek je `25`. | Odpovídá očekávání. | **PASS** |
| **TC-02.7** | Dělení se zbytkem (float) | Zadat `5 / 2` a kliknout na `=`. | Výsledek je `2.5`. | Odpovídá očekávání. | **PASS** |
| **TC-02.8** | Priorita operací (BODMAS) | Zadat `2 + 2 * 2` a kliknout na `=`. | Výsledek je `6`. | **CHYBA:** Algoritmus neumí parsovat více operátorů najednou. Výsledek: "Error!". | **FAIL** |
| **TC-02.9** | Priorita operací se závorkami | Zadat `(2 + 2) * 2`. | Výsledek je `8`. | **CHYBA:** Závorky nejsou podporovány; vyvolá výjimku a zobrazí "Error!". | **FAIL** |
| **TC-02.10** | Řetězení stejných operací | Zadat `10 + 10 + 10 + 10`. | Výsledek je `40`. | **CHYBA:** Aplikace nezvládá více než jeden binární operátor. Výsledek: "Error!". | **FAIL** |
| **TC-02.11** | Práce s velmi velkými čísly | Zadat `999999 * 2`. | Výsledek `1 999 998`. | **KRITICKÁ CHYBA:** Pokud je první číslo > 100 000, oba operandy jsou v kódu vynulovány. Výsledek: `0`. | **FAIL** |
| **TC-02.12** | Odčítání od nuly | Zadat `0 - 5` a kliknout na `=`. | Výsledek je `-5`. | Odpovídá očekávání. | **PASS** |
| **TC-02.13** | Dělení jedničkou | Zadat `50 / 1` a kliknout na `=`. | Výsledek je `50`. | Odpovídá očekávání. | **PASS** |
| **TC-02.14** | Výpočet s desetinným číslem | Zadat `0.5 * 10` přes klávesnici. | Výsledek je `5`. | Odpovídá očekávání. | **PASS** |
| **TC-02.15** | Postupný výpočet | `5 + 5 =` (výsledek 10), poté kliknout na `* 2 =`. | Výsledek je `20`. | **CHYBA:** Program nečistí pole ani neukládá mezivýsledek pro další operaci. | **FAIL** |
| **TC-02.16** | Sčítání v rozsahu 1000-2000 | Zadat `1500 + 100` a kliknout na `=`. | Výsledek je `1600`. | **CHYBA:** Pokud je první číslo v rozmezí 1000 až 2000, druhé číslo se odečte. Výsledek: `1400`. | **FAIL** |
| **TC-02.17** | Náhodná chyba u po sobě jdoucích čísel | Zadat `10 + 11` a opakovaně klikat na `=`. | Výsledek je vždy `21`. | **CHYBA:** S šancí 20 % (r.Next(5)==2) se k druhému číslu přičte to první před výpočtem. | **FAIL** |
| **TC-02.18** | Násobení mocninou čísla 27 | Zadat `1 * 27` nebo `1 * 729`. | Výsledek je `27` nebo `729`. | **CHYBA:** Pokud je druhé číslo mocninou 27, dojde k jeho vydělení 27 před násobením. | **FAIL** |
| **TC-02.19** | Násobení začínající nulou | Zadat `0 * 500` a kliknout na `=`. | Výsledek je `0`. | **CHYBA:** Pokud je první operand 0, kód jej vynutí na hodnotu 1.0. Výsledek: `500`. | **FAIL** |
| **TC-02.20** | Velké číslo dělitelné sedmi | Zadat `10 * 140000`. | Výsledek je `1 400 000`. | **CHYBA:** Pokud je druhé číslo > 100k a dělitelné 7, je v kódu nejdříve vyděleno sedmi. | **FAIL** |

### TS-03: Mezní stavy a stabilita (Negative Testing)
*Cíl: Prověření odolnosti aplikace proti nevalidním vstupům, extrémním hodnotám a neočekávanému chování uživatele.*

| ID | Název testu | Kroky testu | Očekávaný výsledek | Skutečný výsledek | Stav |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-03.1** | Vkládání nečíselných znaků | Kliknout do pole a zadat "adw" pomocí klávesnice. | Pole ignoruje nečíselné znaky; text se nezobrazí. | **CHYBA:** Pole pro výpočet nekontroluje vstup a umožňuje zadávání písmen. | **FAIL** |
| **TC-03.2** | Vkládání speciálních znaků | Pokusit se zadat znaky jako `@ # $ % ^ &`. | Pole ignoruje speciální znaky. | **CHYBA:** Stejně jako u TC-03.1, aplikace umožňuje zadávání speciálních znaků. | **FAIL** |
| **TC-03.3** | Prázdný výpočet | Spustit aplikaci a ihned kliknout na tlačítko `=`. | Aplikace nespadne; zobrazí 0 nebo nic. | **CHYBA:** Aplikace zobrazí chybovou hlášku "Error!". | **FAIL** |
| **TC-03.4** | Dělení nulou | Zadat výraz `10 / 0` a kliknout na `=`. | Aplikace zobrazí "Dělení nulou nelze" nebo "Infinity". | **KRITICKÁ CHYBA:** Dojde k okamžitému pádu (crash) celé aplikace. | **FAIL** |
| **TC-03.5** | Vložení extrémně dlouhého čísla | Vložit (Ctrl+V) číslo s více než 1000 ciframi. | Aplikace nezamrzne a korektně ořízne vstup. | **CHYBA:** Stejné chování jako u TC-02.11 (přetečení na 0). | **FAIL** |
| **TC-03.6** | Absence konfiguračního souboru | Smazat/přejmenovat `MyCalculatorv1.exe.config`. | Aplikace se spustí s výchozím nastavením. | Odpovídá očekávání. Aplikace se korektně spustila. | **PASS** |
| **TC-03.7** | Vícenásobné desetinné čárky | Zadat `5.5.5` pomocí klávesnice. | Parser povolí pouze jednu desetinnou čárku. | **CHYBA:** Aplikace nezvládá validaci a vyhodí "Error!". | **FAIL** |
| **TC-03.8** | Výpočet začínající operátorem | Zadat `+ 5 =` nebo `* 10 =`. | Aplikace nahlásí nevalidní formát nebo ignoruje znak. | **CHYBA:** Aplikace zobrazí "Error!". | **FAIL** |
| **TC-03.9** | Operátor na konci výrazu | Zadat `5 + 5 +` a kliknout na `=`. | Aplikace nahlásí chybu syntaxe. | **CHYBA:** Aplikace zobrazí "Error!" (potvrzeno již v TC-01.9). | **FAIL** |
| **TC-03.10** | Extrémní výsledek (Underflow) | Provést výpočet `1 / 999999999`. | Zobrazení velmi malé hodnoty nebo vědeckého zápisu. | Odpovídá očekávání. Výsledek: `1,000000001E-09`. | **PASS** |
| **TC-03.11** | Pokus o spuštění více instancí | Zkusit spustit aplikaci několikrát za sebou. | Každá instance běží samostatně. | Odpovídá očekávání. Lze spustit více oken najednou. | **PASS** |