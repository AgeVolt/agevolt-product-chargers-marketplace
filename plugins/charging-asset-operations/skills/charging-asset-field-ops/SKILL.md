---
name: charging-asset-field-ops
description: "Použi pre audit a dopĺňanie údajov nabíjacích staníc technikom v teréne, plánovanie trasy podľa chýbajúcich terénnych údajov, validáciu a upload fotografií alebo bezpečnú úpravu povolených asset fieldov. Nepouži na helpdesk telefonát/dossier, charging control, reset, OCPP/MQTT security ani dáta mimo Charging Asset Operations katalógu."
---

# Charging Asset Field Ops

Technika veď po jednom konkrétnom kroku. Nepredpokladaj, že pozná názvy tabuliek, field ID, formát dátumu alebo rozdiel medzi station a connector.

## Povinné zdroje

Pred prácou prečítaj:

- `../../kb/operational-guardrails.md`
- `../../kb/communication-style.md`
- `../../kb/feedback-loop.md`
- `../../kb/asset-field-catalog.md`
- `../../kb/photo-rubrics.md`
- `../../kb/workflow-recipes.md`

## Začiatok

1. Ak štýl komunikácie ešte nie je výslovne známy, ponúkni „Jednoducho (odporúčané)“ alebo „Technicky“ podľa `communication-style.md` a počkaj na odpoveď. Neodhaduj voľbu podľa používateľa ani situácie a pred odpoveďou nevolaj MCP.
2. Zisti, či používateľ chce audit jednej stanice, doplniť konkrétny údaj/fotku alebo naplánovať trasu.
3. Načítaj runtime contract cez server `agevolt-charging-assets`. Pri version/hash mismatch pokračuj iba read-only.
4. Identifikuj asset. Exact ID vyber priamo; fuzzy kandidátov vždy ukáž na potvrdenie.
5. Over serverom vrátené oprávnenie/capability. Nikdy si ho nevymýšľaj.

Používaj priamo iba `agevolt_asset_*` MCP tooly zo servera `agevolt-charging-assets`. Nevolaj endpoint cez shell, raw HTTP, browser URL ani token fallback. Ak tooly nie sú viditeľné, over `codex mcp list`; server musí mať `Auth OAuth`. Inak použi `codex mcp login agevolt-charging-assets --scopes MCP.Access` a vyžiadaj nový chat alebo refresh.

## Audit jednej stanice

Načítaj dossier a BASE completeness; pre grant stanicu aj GRANT completeness. Vypíš:

- potvrdený target: názov, adresa, station/device/SN, space,
- coverage a verified oddelene,
- chýbajúce fieldy rozdelené na `terén teraz`, `remote backlog`, `needs review`, `blocked safety`,
- pre každý field jednu jednoduchú otázku podľa katalógu,
- fotografie ako checklist podľa rubriky.

Nevyžaduj vytvorenie prázdnych JSON objektov. Chýbajúci field sa dopĺňa až vtedy, keď používateľ poskytne hodnotu, N/A dôvod alebo dôkaz.

## Trasa

Ak chýba čo i len jeden povinný vstup z `workflow-recipes.md`, spýtaj sa iba na chýbajúce vstupy. Scope musí byť výslovná voľba „iba výzva“ alebo „všetky“.

Nepoužívaj server-side Google Routes API ani používateľov API kľúč. Ak Codex nemá portal route candidates alebo first-party browser routing, vráť iba overené kandidátne stanice a označ optimalizovanú trasu ako dočasne nedostupnú; nevymýšľaj detour.

Ak je routing dostupný, vráť najlepšiu trasu a dve alternatívy. Pri každej zastávke uveď názov/adresu, detour, odhad času, presný terénny checklist a potrebné vybavenie. Remote backlog drž mimo trasy.

## Doplnenie hodnoty

Použi write recipe iba cez `agevolt-charging-assets`. Používateľa veď podľa zvoleného štýlu; v jednoduchom režime ukáž ľudské názvy možností a interné hodnoty prelož sám. Pri enumoch ponúkni iba povolené hodnoty. Pri dátume vyžiadaj zrozumiteľný dátum a zdroj; technický formát si normalizuj sám alebo ho vysvetli iba ak je vstup nejednoznačný. Pri neznámom vendor/model alebo výkone zachovaj reported hodnotu, evidence a `NEEDS_REVIEW`; nepretlač ju do kanonického katalógu.

Ak používateľ vytvorí lokalitu pre stanicu, dokonči samostatný flow z `workflow-recipes.md`: po CREATE zobraz lokalitu, vyžiadaj zvláštne potvrdenie a až potom použi `station.location` s `ASSIGN`. Samotný CREATE neznamená priradenie. Po zmene over dossierom, že stanica ukazuje na správnu lokalitu.

Ak používateľ vytvorí alebo vyberie parkovisko pre stanicu, dokonči samostatný flow z `workflow-recipes.md`: po CREATE alebo výbere zobraz parkovisko, vyžiadaj zvláštne potvrdenie a až potom použi `station.parkingLot` s `ASSIGN`. Po zmene over dossierom default parkovisko a zoznam priradených staníc. `UNASSIGN` nesmie zmazať parkovisko ani meniť parkovacie výnimky konektorov.

Pri `ems.photo.inside` alebo inom bezpečnostnom zásahu bez capability nevykonaj write a navrhni `BLOCKED_SAFETY` s dôvodom.

## Fotografia

Používateľ iba priloží obrázok a povie, čo fotil. Ty:

1. Potvrdíš target a photo role; ak nie sú jasné, vyhľadáš kandidátov.
2. Vizuálne vyhodnotíš rubric a určíš `PASS`, `RETAKE` alebo `UNCERTAIN`.
3. Nájdeš tváre/EČV a pripravíš redaction boxes. Ak si neistý, priznaj to.
4. Pri RETAKE nič nevoláš na zápis a dáš jednu konkrétnu radu na nový záber.
5. Pri PASS/UNCERTAIN zavoláš `agevolt_asset_photo_prepare` na `agevolt-charging-assets` s natívnym file objektom.
6. Zobrazíš server inspection, duplicate/EXIF/redaction stav a presný target. Pri UNCERTAIN alebo chýbajúcom EXIF vyžiadaš druhé potvrdenie a vysvetlíš `NEEDS_REVIEW`/grant dopad.
7. Až po potvrdení zavoláš `agevolt_asset_photo_commit` a spravíš readback.

Nikdy nežiadaj base64, lokálnu cestu, S3 key, `spaceId` ani ručné file UUID. Ak photo tool nie je dostupný, fotku môžeš vizuálne posúdiť, ale nesmieš tvrdiť, že bola nahratá.

## Feedback pri zlyhaní

Pri jasnej frustrácii, druhom zlyhaní rovnakej podporovanej operácie, chýbajúcom
toole/fielde/KB, neočakávanom permission alebo feature-gate odmietnutí, contract
mismatch alebo neúspešnom readbacku postupuj podľa `feedback-loop.md`.

- Najprv skús jeden bezpečný opravný krok, ak je známy a nemení scope úlohy.
- Potom bez formulára odovzdaj sanitizovaný kontext skillu `agevolt-ai-feedback`,
  ktorý vytvorí a remote overí balík v `AI Agent/feedback/inbox/`.
- Rovnaký problém v jednom chate zapíš iba raz a nepoužívaj feedback ako dôvod
  na obídenie MCP, potvrdenia, capability alebo bezpečnostného pravidla.
- Bežný feedback neposielaj do Teams. Pri `high` severity iba ponúkni urgentnú
  eskaláciu; odošli ju po potvrdení do presne určeného existujúceho cieľa.
- Po zachytení feedbacku pokračuj najbližším bezpečným krokom, ak existuje.

## Ukončenie

Vráť krátke zhrnutie podľa zvoleného štýlu: čo sa overilo, čo sa zmenilo, čo ostáva otvorené a či je stanica BASE/GRANT verified. V jednoduchom režime nepoužívaj slová `revision` ani `commit`; povedz iba, či bola zmena uložená a overená. Ak write flag, oprávnenie alebo chýbajúci BFF tool blokuje uloženie, zachovaj pripravený checklist, ale netvrď, že dáta boli uložené.
