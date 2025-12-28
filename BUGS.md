# Chybový report (Bug Report): MyCalculator v1

Tento dokument shrnuje všechny identifikované chyby a vady nalezené během testovacích cyklů TS-01, TS-02 a TS-03.

---

## 🟥 Kritické chyby (Critical)
*Chyby způsobující pád aplikace, ztrátu dat nebo znemožňující základní použití.*

1. **Pád aplikace při dělení nulou** (TC-03.4)
   * **Popis:** Při pokusu o výpočet `10 / 0 =` dojde k okamžitému pádu celé aplikace (Crash).
   * **Důsledek:** Úplné přerušení práce s programem.

2. **Zámrz aplikace při ukončení** (TC-01.8)
   * **Popis:** Po kliknutí na tlačítko "Off" aplikace zamrzne (přestane odpovídat) a ukončí se až po cca 20 sekundách.
   * **Důsledek:** Nutnost násilného ukončení procesu v systému.

3. **Přetečení číselné hodnoty (Overflow)** (TC-02.11)
   * **Popis:** Při násobení velkých čísel (např. `9999999 * 9999999`) kalkulačka zobrazí výsledek `0` namísto správné hodnoty.
   * **Důsledek:** Matematicky zcela nesprávný výsledek u velkých operací.

---

## 🟧 Funkční chyby (High / Medium)
*Chyby v logice výpočtů a zpracování dat.*

4. **Chybné mapování tlačítek v UI** (TC-01.1)
   * **Popis:** Grafické tlačítko "7" v rozhraní zapisuje do pole číslici "4".
   * **Poznámka:** Vstup přes numerickou klávesnici (Numpad) funguje správně.

5. **Nefunkční matematická priorita (BODMAS)** (TC-02.8, TC-02.9, TC-02.10)
   * **Popis:** Kalkulačka nezvládá složitější výrazy (např. `2 + 2 * 2`) a vyhazuje chybu "Error!". Nepodporuje ani závorky.
   * **Důsledek:** Aplikace zvládne pouze jednu binární operaci najednou.

6. **Absence validace vstupu** (TC-03.1, TC-03.2)
   * **Popis:** Vstupní pole umožňuje zadávání písmen (např. "adww") a speciálních znaků z klávesnice.
   * **Důsledek:** Možnost vyvolání neočekávaného stavu aplikace nevalidními daty.

7. **Neschopnost navázat na předchozí výsledek** (TC-02.15)
   * **Popis:** Aplikace neumožňuje použít výsledek předchozího výpočtu pro další operaci (např. `5 + 5 = 10`, poté ihned kliknout na `* 2`). Výsledkem je "Error!".

8. **Chybná logika duplikace operátorů** (TC-01.2)
   * **Popis:** Po stisknutí tlačítka pro násobení `*` v UI dojde k duplikaci následujícího zadaného operátoru (např. `+-* //`).

---

## 🟨 Chyby uživatelského rozhraní (UI/UX)
*Chyby v popiscích, ovládání a vizuální zpětné vazbě.*

9. **Záměna funkcí tlačítek R a Del** (TC-01.5, TC-01.6)
   * **Popis:** Funkce jsou prohozeny. Tlačítko **R** (Reset) maže pouze jeden znak, zatímco tlačítko **Del** maže celý obsah pole.
   * **Očekávání:** R by mělo resetovat vše, Del (nebo Backspace) by mělo mazat jeden znak.

10. **Chybová hláška při prázdném vstupu** (TC-01.3, TC-03.3)
    * **Popis:** Kliknutí na tlačítko `=` ihned po spuštění aplikace vyvolá hlášku "Error!".
    * **Očekávání:** Aplikace by měla zůstat ve stavu 0 nebo nereagovat.

11. **Chybějící ovládací prvky v UI** (TC-02.7, TC-02.14)
    * **Popis:** V grafickém rozhraní chybí tlačítko pro desetinnou tečku/čárku, ačkoliv aplikace výpočty s desetinnými čísly podporuje (při zadání z klávesnice).