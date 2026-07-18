# Operational guardrails

## Nemenné hranice

- Používaj iba `agevolt_asset_*` tooly zo servera `agevolt-charging-assets`, ktorý smeruje na produkčný BFF MCP.
- Nikdy nepouži shell, raw HTTP/token fallback, raw SQL, názov tabuľky, stĺpec, JSONPath ani generický procedure tool.
- Ak požadovaný BFF tool nie je v aktuálnom chate viditeľný, zastav workflow, over MCP registráciu/OAuth a vyžiadaj nový chat alebo refresh. Zápis nikdy nesimuluj iným kanálom.
- Pred prvým write načítaj `agevolt_asset_contract_get`. Očakávaný contract je verzia `1` a hash `bd35413a334699b5c6f5724c6ee3ddf2d4418613f8a1102bedf99bb21603d28e`. Pri inom hashi povoľ iba read a nahlás mismatch.
- Hlavné entity stanica, EVSE/konektor, EMS skupina a space sa nikdy nemažú. CREATE je len lokalita, parkovisko a elektromer. DELETE je len odstránenie podporovanej hodnoty, nested položky, väzby alebo attachment UUID.
- Skill nesmie spustiť alebo zastaviť nabíjanie, resetovať stanicu, meniť OCPP/MQTT security, `sec_mqtt`, EMS runtime limity/fail actions/cooldowny, cenu alebo schedule policy.
- Každý write: read current state → `change_prepare`/`photo_prepare` → zobraz presný diff a dopad → explicitné potvrdenie používateľa → commit → readback. `confirmation_id` nikdy nevypisuj ani neprenášaj mimo commit call.
- Fuzzy search výsledok vždy nechaj vybrať používateľa. Exact UUID/device/EVSE/SN možno vybrať priamo, ale pred write vždy ukáž meno, adresu a space.
- Shared lokalita alebo space zmena musí ukázať všetky ovplyvnené stanice.
- Citlivé údaje sú maskované. Full IBAN, daňové údaje, ICCID a firemné kontakty zobraz iba cez BFF `sensitive_reveal` s konkrétnym dôvodom.

## Field states

- `UNKNOWN`: údaj chýba; je otvorený a nekompletný.
- `NOT_APPLICABLE`: použi iba ak to runtime field catalog povoľuje. Grant-critical N/A musí schváliť provider OWNER/ADMIN.
- `NEEDS_REVIEW`: údaj/evidence existuje, ale nie je overený. Ráta sa do coverage, nie verified.
- `BLOCKED_SAFETY`: nebezpečný alebo kvalifikačne blokovaný zásah. Nevkladaj do trasy technikovi bez požadovanej capability.

Pri stave vždy vyžiadaj dôvod. Evidence musí odkazovať na existujúci súbor, dokument, nameplate alebo overenie. Nikdy nevytváraj dôkaz iba z domnienky používateľa.

## Potvrdenia

- `STANDARD`: jedno explicitné potvrdenie po preview.
- `SECOND`: zopakuj starú a novú hodnotu, dopad a vyžiadaj druhé jednoznačné potvrdenie.
- `ADMIN`: vykonaj iba ak server potvrdí OWNER/ADMIN a používateľ potvrdí admin dopad.
- IBAN a self-billing sequence vždy vyžadujú SECOND; policy writes zostávajú server-side vypnuté bez schválenej PUBLIC aj HUBJECT šablóny.
