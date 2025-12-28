# Scénáře testování: MyCalculatorv1.exe

Tento dokument obsahuje hierarchicky strukturovaný seznam testovacích případů rozdělený do logických skupin (Test Suites).

---

## 1. Přehled testovacích sad (Test Suites Overview)

| ID sady | Priorita | Název sady testů | Popis |
| :--- | :--- | :--- | :--- |
| **TS-01** | Vysoká | Ověření funkčnosti tlačítek | Kontrola, zda všechna tlačítka v UI reagují na stisk. |
| **TS-02** | Vysoká | Aritmetické operace | Testování správnosti výpočtů (kladná, záporná, celá čísla). |
| **TS-03** | Kritická | Mezní stavy a stabilita | Testování dělení nulou, přetečení a nevalidních vstupů. |
| **TS-04** | Nízká | UI a responzivita | Kontrola vzhledu při změně velikosti okna (Resize). |

---

## 2. Detaily testovacích případů

### TS-01: Ověření funkčnosti tlačítek
*Cíl: Komplexní ověření stability, odezvy a chování grafického rozhraní (GUI) při interakci.*

| ID | Název testu | Kroky testu | Očekávaný výsledek | Skutečný výsledek | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01.1** | Číselná klávesnice (0-9) | Postupně kliknout na každé číselné tlačítko. | Každé číslo se správně zapíše do pole. | | |
| **TC-01.2** | Funkční operátory (+, -, *, /) | Postupně kliknout na tlačítka operátorů. | Symboly operátorů se korektně zobrazují v poli. | | |
| **TC-01.3** | Tlačítko "=" bez vstupu | Spustit aplikaci a ihned kliknout na "=". | Aplikace nespadne; pole zůstane prázdné nebo 0. | | |
| **TC-01.4** | Tlačítko "=" po výrazu | Zadat validní výraz (např. "5+5") a kliknout na "=". | Výraz se vyhodnotí a zobrazí se správný výsledek. | | |
| **TC-01.5** | Tlačítko "R" (Reset) | Zadat libovolný text a kliknout na "R". | Pole se vymaže a aplikace se vrátí do výchozího stavu. | | |
| **TC-01.6** | Tlačítko "Del" (jeden znak) | Zadat "123" a kliknout jednou na "Del". | Z displeje zmizí poslední znak, zůstane hodnota "12". | | |
| **TC-01.7** | Tlačítko "Del" (prázdné pole) | Kliknout na "Del" při prázdném vstupním poli. | Aplikace na akci nereaguje; nedojde k pádu. | | |
| **TC-01.8** | Tlačítko "Off" | Kliknout na tlačítko "Off". | Aplikace se okamžitě ukončí a proces se uzavře. | | |
| **TC-01.9** | Opakovaný stisk operátoru | Kliknout na tlačítko "+" vícekrát za sebou. | Logika aplikace ošetří vstup (např. ignoruje duplicity). | | |
| **TC-01.10** | Rychlé klikání (Stress UI) | Provést sérii velmi rychlých kliknutí na tlačítka. | Rozhraní nezamrzne a všechny vstupy jsou registrovány. | | |
| **TC-01.11** | Přetečení displeje (Overflow) | Klikat na "9", dokud délka nepřesáhne šířku okna. | Text nepřetéká z pole (řešeno ořezem/posuvníkem). | | |
| **TC-01.12** | Kombinovaný vstup (Myš + Klávesnice) | Kliknout na "1" myší a stisknout "2" na klávesnici. | Aplikace přijme oba vstupy a zobrazí hodnotu "12". | | |
| **TC-01.13** | Tlačítko "R" během výpočtu | Zadat část výrazu a stisknout tlačítko "R". | Dojde k okamžitému vymazání rozpracované operace. | | |
| **TC-01.14** | Vizuální zpětná vazba (Hover) | Najet kurzorem myši na tlačítko bez kliknutí. | Tlačítko vizuálně změní stav (např. změna barvy). | | |
| **TC-01.15** | Dlouhé držení tlačítka | Stisknout a držet tlačítko "Del" nebo číselné tlačítko. | Aplikace provede akci jednou nebo opakovaně (dle UX). | | |