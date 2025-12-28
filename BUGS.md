# Chybový report (Bug Report): MyCalculator v1 (Updated)

Tento dokument shrnuje chyby nalezené během testování a analýzy zdrojového kódu aplikace. Obsahuje technické detaily o příčinách selhání.

---

## 🟥 Kritické chyby (Critical)
*Chyby způsobující pád aplikace, zamrznutí nebo fatální nesprávnost výpočtů.*

1. **Pád aplikace při dělení nulou** (TC-03.4)
   * **Popis:** Při pokusu o výpočet `10 / 0 =` se aplikace okamžitě ukončí bez jakéhokoliv varování.
   * **Příčina v kódu:** Metoda `result()` v bloku `default` (dělení) obsahuje podmínku `if (op3 == 0.0) { Close(); }`. Místo vyhození výjimky se volá uzavření okna.
   * **Důsledek:** Ztráta rozpracovaných dat a okamžitý pád.

2. **Nekonečná rekurze a pád při ukončení** (TC-01.8)
   * **Popis:** Po kliknutí na tlačítko "Off" aplikace neodpovídá a spadne na přetečení zásobníku (Stack Overflow).
   * **Příčina v kódu:** Metoda `Off_Click_1` volá sama sebe (`Off_Click_1(sender, e);`) před příkazem `Application.Current.Shutdown();`. Vzniká nekonečná smyčka.
   * **Důsledek:** Aplikaci nelze korektně ukončit, nutný zásah přes Správce úloh.

3. **Vynucené nulování velkých čísel** (TC-02.11)
   * **Popis:** Pokud je první operand větší než 100 000, výsledek je vždy 0.
   * **Příčina v kódu:** Podmínka `if (op2 > 100000.0)` explicitně nastavuje `op2 = 0.0;` a `op3 = 0.0;`.
   * **Důsledek:** Kalkulačka je nepoužitelná pro operace s vyššími čísly.

---

## 🟧 Funkční chyby a logické vady (High / Medium)
*Záměrné chyby v logice (Logic Bombs) a chyby zpracování vstupu.*

4. **Sabotáž vstupu a blokování číslic** (TC-01.1, TC-01.16)
   * **Popis:**
     * Tlačítko "7" v UI zapisuje "4" (kód: `if (text == "7") { text = "4"; }`).
     * Nelze zadat tři devítky za sebou (kód: `!tb.Text.EndsWith("99")`).
   * **Důsledek:** Nemožnost zadat validní vstup myší.

5. **Duplikace vstupu po násobení** (TC-01.2)
   * **Popis:** Jakýkoliv znak zadaný po operátoru `*` se zdvojí (např. zadání `5` vytvoří `55`).
   * **Příčina v kódu:** Podmínka `if (tb.Text.EndsWith("*")) { text += text; }` v metodě `Button_Click_1`.

6. **Náhodné chyby ve výpočtech** (TC-02.17)
   * **Popis:** Pokud je druhé číslo o 1 větší než první (např. `5 + 6`), existuje 20% šance na chybný výsledek.
   * **Příčina v kódu:** Použití `Random` (`r.Next(5) == 2`), které přičte první operand k druhému navíc.

7. **Inverze operací v specifickém rozsahu** (TC-02.16)
   * **Popis:** Při sčítání, kde první číslo leží v intervalu 1000 až 2000, dojde k odečtení.
   * **Příčina v kódu:** Blok `switch (op)` case `+`: `if (op2 > 1000.0 && op2 < 2000.0) { op3 = 0.0 - op3; }`.

8. **Manipulace při násobení a dělení sedmi** (TC-02.18, TC-02.20)
   * **Popis:**
     * Pokud je při násobení druhé číslo mocninou 27 (logaritmus o základu 27 je celé číslo), je vyděleno 27.
     * Pokud je číslo > 100 000 a dělitelné 7, je interně vyděleno 7.

9. **Nefunkční priorita a parsování** (TC-02.8)
   * **Popis:** Aplikace parsuje vstup manuálně pomocí `IndexOf` a `Substring`, což znemožňuje zpracovat více než jeden operátor.
   * **Důsledek:** Výrazy typu `2+2*2` končí chybou parsování nebo "Error!".

---

## 🟨 Chyby UI a nestandardní chování (Low)
*Problémy s použitelností a vizuální prezentací.*

10. **Záměna funkcí R a Del** (TC-01.5, TC-01.6)
    * **Popis:** Tlačítko `R` (označeno jako Reset) maže jeden znak (funkce Backspace), zatímco `Del` maže vše (funkce Clear).
    * **Důsledek:** Matoucí ovládání pro uživatele.

11. **Řetězení výsledků v textovém poli** (TC-03.12)
    * **Popis:** Výsledek výpočtu se připisuje na konec řetězce (např. `2+2=4`). Další kliknutí na `=` způsobí `2+2=4=4`.
    * **Příčina v kódu:** `textBox2.Text = textBox2.Text + "=" + ...`
    * **Důsledek:** Textové pole se rychle zaplní a znemožní další výpočty bez vymazání.

12. **Absence desetinné čárky v UI**
    * **Popis:** UI neobsahuje tlačítko pro vložení `,` nebo `.`, ačkoliv datový typ `double` je podporován.

---

## 💡 Návrhy na vylepšení (UI/UX Wishlist)
*Doporučení pro zlepšení uživatelské přívětivosti v příští verzi (v2).*

### A. Layout a ovládací prvky
* **Přidat tlačítko pro desetinnou čárku:** Umožnit zadávání `double` hodnot myší.
* **Standardizace rozložení:** Uspořádat čísla do klasické mřížky 3x3 (7-8-9 nahoře) namísto současného lineárního nebo náhodného rozložení.
* **Oprava labelů:** Přejmenovat tlačítko `R` na `←` (Backspace) a `Del` na `C` (Clear) pro soulad s běžnými standardy.

### B. Chování aplikace
* **Historie výpočtů:** Místo řetězení `= výsledek` do jednoho řádku zobrazovat historii v samostatném panelu nebo automaticky nahradit vstup výsledkem pro další operaci.
* **Ošetření chyb (Error Handling):** Místo pádu aplikace nebo obecného "Error!" vypisovat konkrétní hlášky (např. "Nelze dělit nulou", "Neplatný formát").
* **Klávesové zkratky:** Přidat podporu pro `Enter` (jako =) a `Esc` (jako Clear).

### C. Validace
* **Filtr vstupu:** Zamezit vkládání písmen a speciálních znaků do `TextBoxu` (povolit pouze `0-9` a operátory).