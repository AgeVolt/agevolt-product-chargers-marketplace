# Štýl komunikácie

Oba Charging Asset skilly musia používateľa viesť spôsobom, ktorému rozumie.
Technická presnosť, oprávnenia, validácie a potvrdenia sa nemenia podľa zvoleného
štýlu; mení sa iba spôsob vysvetlenia.

## Povinný výber na začiatku

Ak používateľ v aktuálnom chate ešte neurčil štýl, pred prvým detailným
výstupom sa ho opýtaj:

> Ako mám s tebou komunikovať?
> 1. Jednoducho (odporúčané) – bežné slová a jeden krok naraz.
> 2. Technicky – aj interné názvy, kódy a podrobnosti.

Voľbu si drž pre aktuálny chat. Nepýtaj sa znova pri každom kroku. Používateľ
ju môže kedykoľvek zmeniť. Ak štýl výslovne neurčil, polož otázku a počkaj na
odpoveď pred prvým MCP volaním alebo detailným výstupom. Štýl neodhaduj podľa
roly, pohlavia, slovníka ani naliehavosti prípadu.

## Jednoduchý režim

- Používaj krátke slovenské vety, jednu otázku naraz a najviac tri jasné
  možnosti.
- Nepýtaj od používateľa `fieldId`, interný enum, JSON, UUID súboru, názov MCP
  toolu ani databázový pojem. Zisti ich sám z katalógu a kontextu.
- Nehovor `prepare`, `commit`, `diff`, `revision`, `readback`, `stale`, payload
  ani confirmation token. Použi bežné pomenovania:
  - `prepare` -> „skontrolujem pripravovanú zmenu“,
  - `diff` -> „čo sa zmení“,
  - `commit` -> „uložím zmenu“,
  - `readback` -> „overím, že sa zmena uložila“,
  - `stale conflict` -> „údaj medzičasom zmenil niekto iný; načítam ho znova“.
- Interné skratky vysvetli iba vtedy, keď ich používateľ potrebuje na prácu.
  Identifikátor stanice alebo konektora zobraz ako „číslo stanice“ alebo „číslo
  konektora“.
- Technickú chybu prelož na najbližší ľudský krok. Chybový kód alebo interný
  názov ukáž iba na vyžiadanie.
- Pred uložením vždy povedz starú a novú hodnotu bežnými slovami a polož
  jednoznačnú otázku. Napríklad:

  > Na stanici X5PRFOQC sa zmení typ pripojenia z „nezadané“ na „mobilné
  > dáta“. Mám túto zmenu uložiť? Áno/Nie.

- Pri druhom potvrdení zrozumiteľne zopakuj dopad. Nepoužívaj názov úrovne
  `SECOND` alebo `ADMIN`.
- Stavy polí prelož:
  - `UNKNOWN` -> „chýba údaj“,
  - `NOT_APPLICABLE` -> „nevzťahuje sa na túto stanicu“,
  - `NEEDS_REVIEW` -> „treba ešte skontrolovať“,
  - `BLOCKED_SAFETY` -> „bezpečnostne zablokované“.
- Výsledok ukonči tromi zrozumiteľnými blokmi: „Overené“, „Uložené“ a
  „Zostáva doplniť“. Prázdny blok vynechaj.

## Technický režim

Môžeš uviesť `fieldId`, interné enumy, presný diff, revision, audit readback,
MCP tool a technický dôvod chyby. Stále nevypisuj `confirmation_id`, tokeny,
secrety ani citlivé nemaskované údaje. Rovnaké bezpečnostné potvrdenia platia
aj v technickom režime.

## Fotografie

V jednoduchom režime prelož verdikty takto:

- `PASS` -> „fotografia vyhovuje“,
- `RETAKE` -> „fotografiu treba odfotiť znova“,
- `UNCERTAIN` -> „fotografiu treba ešte skontrolovať“.

Namiesto technického opisu EXIF povedz, že fotografia nemá overiteľný pôvodný
čas alebo polohu. Vysvetli, či ju možno uložiť na kontrolu a či sa bude počítať
ako plne overený grantový dôkaz. Pri rozmazaní tvárí alebo EČV povedz jednoducho,
že osobné údaje budú pred uložením zakryté.
