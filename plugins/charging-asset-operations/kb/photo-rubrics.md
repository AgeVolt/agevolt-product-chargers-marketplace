# Photo rubrics

## Spoločný flow

1. Najprv urč presný target a photo field ID. Ak target nie je jednoznačný, vyhľadaj a nechaj používateľa vybrať.
2. Vizuálne skontroluj obrázok podľa subtype rubric nižšie. Rozpoznateľné tváre a EČV označ normalizovanými bounding boxes pre redakciu.
3. Verdikt:
   - `PASS`: jasný správny objekt, dostatočný detail, žiadna zásadná prekážka.
   - `RETAKE`: nesprávny objekt, rozmazané/nečitateľné, prekryté alebo chýba povinný kontext. Nič nezapisuj; daj jednu konkrétnu inštrukciu na novú fotku.
   - `UNCERTAIN`: pravdepodobne správne, ale neisté. Vysvetli neistotu; druhé potvrdenie uloží `NEEDS_REVIEW`.
4. `photo_prepare` musí dostať natívny Codex file objekt. Nikdy base64, lokálnu cestu ani voľnú URL.
5. Server znovu overí MIME/magic, 20 MB, hash, duplicate, EXIF, target space a privacy redaction. PASS iba ponúkne commit. Chýbajúci EXIF vyžaduje druhé potvrdenie, uloží `receivedAt` a nesplní grantové verified.
6. Po commit vždy načítaj target a over attachment UUID/state.

## Rubriky podľa field ID

| Field ID | Fotografia musí ukázať | RETAKE ak |
|---|---|---|
| `station.photo.overview` | celú stanicu, stojan/stenový bod a bezprostredné okolie | vidno iba detail konektora alebo je stanica zakrytá |
| `station.photo.detail` | poškodenie, komponent alebo servisný detail v ostrom zábere | nie je zrejmé, kde sa detail na stanici nachádza |
| `station.photo.nameplate` | celý nameplate kolmo, ostrý vendor/model/SN | SN/model nie je čitateľný alebo štítok chýba |
| `station.photo.revisionReport` | celý relevantný dokument bez odrezaných strán | text/dátum/rozsah nie je čitateľný |
| `evse.photo.installation` | konkrétny konektor/port a jeho väzbu na stanicu/spot | nemožno rozlíšiť connector alebo spot |
| `evse.photo.detail` | detail konektora, kábla, NFC alebo poškodenia | detail je rozmazaný alebo bez identifikačného kontextu |
| `parking.photo.situation` | stanica, parkovacie miesto, príjazd a dopravný kontext | vidno iba značku alebo iba stanicu bez parkovania |
| `parking.photo.horizontal` | celé vodorovné značenie a hranice spotu | značenie je prekryté autom alebo odrezané |
| `parking.photo.vertical` | celú zvislú značku vrátane dodatkovej tabuľky | text/symboly značky nie sú čitateľné |
| `location.photo.situation` | širšiu lokalitu, vstup/príjazd a orientačné body | záber neumožňuje lokalitu nájsť |
| `location.photo.revisionReport` | dokument revízie preukazujúci scope lokality | scope, dátum alebo výsledok chýba |
| `meter.photo.installation` | celý elektromer v rozvádzači a jeho označenie | nie je zrejmé zapojenie/umiestnenie |
| `meter.photo.detail` | nameplate/SN/snímač alebo relevantný detail | SN alebo typ snímača nie je čitateľný |
| `ems.photo.situationAccess` | rozvádzač, prístup k nemu a identifikačný label | nemožno rozvádzač bezpečne lokalizovať |
| `ems.photo.inside` | vnútro rozvádzača, ochrany a labely; iba kvalifikovaná osoba | kryt nie je bezpečne otvorený alebo chýba kvalifikácia |
| `ems.photo.smartSystemDetail` | smart riadenie/komponent a čitateľné zapojenie/label | nie je jasné, ktorý komponent sa dokumentuje |
