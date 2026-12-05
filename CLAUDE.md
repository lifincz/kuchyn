# Pokyny pro Claude: správa receptů

Tento repozitář je GitHub Pages stránka, která promítá recept na kuchyňské skříňky.
Uživatel posílá (obvykle z telefonu) jen **odkaz na recept**, případně text receptu.

## Co udělat s každým odkazem

1. Načti stránku receptu. Když to nejde (blokovaná síť, paywall), řekni to a požádej o vložení textu.
2. Přepiš **celý** `recept.json` podle schématu v `README.md`:
   - česky a **vlastními slovy** (nekopíruj text doslova),
   - kroky krátké (1–2 věty, na dvířkách je velké písmo); dlouhý krok rozděl,
   - u kroků s čekáním / vařením / pečením doplň `"minuty"`,
   - ingredience s `mnozstvi` (jednotky jako "200 g", "2 lžíce"); při více částech receptu použij `{"skupina": "…"}`,
   - `cas` v minutách (`priprava`, `vareni`, případně `odpocinek`, `celkem`), `porce` číslem,
   - 1–4 krátké `poznamky` (tipy, náhrady), `zdroj` = odkaz.
3. Ověř, že JSON je validní a v UTF-8.
4. Commitni a **pushni přímo do větve `main`** (žádná jiná větev ani PR – stránka se nasazuje z `main`).
   Commit message: `Recept: <název>`.
5. Odpověz jednou dvěma větami: název, počet porcí a kroků, a že se do ~2 minut objeví na projektoru
   (nebo hned po krátkém OK na ovladači).

## Co neměnit

`index.html`, `README.md` a tento soubor needituj, pokud o to uživatel výslovně nepožádá.
