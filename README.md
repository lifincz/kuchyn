# kuchyn – promítání receptů na kuchyňské skříňky

Statická stránka pro GitHub Pages. Projektor svítí šikmo na 4 bílá dvířka; stránka je celá černá
a obsah kreslí jen do čtyřúhelníků zarovnaných na dvířka (corner-pin přes CSS `matrix3d`).

| Dvířko | Obsah |
|---|---|
| 1 | název, porce, ingredience |
| 2 + 3 | kroky postupu (tečou z 2 do 3, pak další strana) |
| 4 | časy a poznámky |
| další (přidané) | pruh s názvem receptu a číslem strany |

Když se obsah nevejde, stránkuje se šipkami **← / →** (vpravo dole je `1/3 ▶`).
Stránka každé 2 minuty stáhne `recept.json?t=<timestamp>` a překreslí se, když se změnil.
Krátké **OK** stáhne recept hned. Poslední recept se drží v `localStorage` (funguje i offline).

## Archiv receptů

Každý recept se ukládá i do `recepty/` a seznam je v `recepty/index.json` (nejnovější první):

```json
{ "recepty": [ { "soubor": "2026-12-05-pad-thai.json", "nazev": "Pad thai s kuřetem nebo tofu", "pridano": "2026-12-05" } ] }
```

- **▼** = starší recept, **▲** = novější (vlevo dole na prvních dvířkách je `archiv 2/5`).
- Krátké **OK** = zpět na aktuální recept (a zároveň ho stáhne).
- Když přijde nový `recept.json`, stránka se na něj přepne i z archivu.

## Kalibrace (ovladač)

- **Dlouhé OK** (podržet ~1 s) = zapnout / vypnout kalibraci.
- **Šipky** = posun aktivního rohu o 5 px (při podržení zrychluje až na 40 px).
- **OK** = další roh (1 levý horní → 2 pravý horní → 3 pravý dolní → 4 levý dolní) → další dvířko.
- **Back** = předchozí roh; z prvního rohu první oblasti kalibraci ukončí.
- Po posledním rohu poslední oblasti se ukáže **nabídka**: přidat oblast, odebrat poslední oblast,
  větší / menší písmo, výchozí rozložení (potvrzuje se 2×), hotovo.
- Vše se ukládá průběžně do `localStorage` WebView na sticku (souřadnice v ploše 1920×1080).
- Spodní hranu oblastí dávej **nad úchytky**.

Na notebooku: Enter = OK, Esc/Backspace = Back.

## Schéma `recept.json`

```jsonc
{
  "nazev": "Kuřecí paprikáš s noky",        // povinné, text
  "porce": 4,                                // číslo nebo text ("4–6")
  "cas": {                                   // minuty (číslo) nebo text; vše volitelné
    "priprava": 20, "vareni": 45, "odpocinek": 0, "celkem": 65
  },
  "ingredience": [                           // pole; položka je:
    { "skupina": "Na těsto" },               //  - nadpis skupiny
    { "mnozstvi": "300 g", "nazev": "mouka", "pozn": "polohrubá" }, // - ingredience
    "špetka soli"                            //  - nebo prostý text
  ],
  "kroky": [                                 // pole; položka je text,
    "Smíchej mouku s vejci.",
    { "text": "Vař doměkka.", "minuty": 30 } //  nebo objekt s časem (zobrazí ⏱ 30 min)
  ],
  "poznamky": ["Tip …"],                     // pole textů, volitelné
  "zdroj": "https://…"                       // odkaz na původní recept (nezobrazuje se)
}
```

Kroky piš krátce (1–2 věty) – na dvířkách je velké písmo. Neznámá pole se ignorují.

## Nový recept

Přepiš `recept.json`, ulož kopii do `recepty/` a přidej ji na začátek `recepty/index.json`,
commitni a pushni do `main`. Do 2 minut (+ cache GitHub Pages, obvykle
do ~1 min po buildu) se projeví na projektoru, nebo krátce zmáčkni OK.
