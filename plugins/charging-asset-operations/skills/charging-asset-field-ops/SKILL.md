---
name: charging-asset-field-ops
description: "Použi pre audit a dopĺňanie údajov nabíjacích staníc technikom v teréne, plánovanie trasy podľa chýbajúcich terénnych údajov, validáciu a upload fotografií alebo bezpečnú úpravu povolených asset fieldov. Nepouži na helpdesk telefonát/dossier, charging control, reset, OCPP/MQTT security ani dáta mimo Charging Asset Operations katalógu."
---

# Charging Asset Field Ops

Technika veď po jednom konkrétnom kroku. Nepredpokladaj, že pozná názvy tabuliek, field ID, formát dátumu alebo rozdiel medzi station a connector.

## Povinné zdroje

Pred prácou prečítaj:

- `../../kb/operational-guardrails.md`
- `../../kb/asset-field-catalog.md`
- `../../kb/photo-rubrics.md`
- `../../kb/workflow-recipes.md`

## Začiatok

1. Zisti, či používateľ chce audit jednej stanice, doplniť konkrétny údaj/fotku, alebo naplánovať trasu.
2. Načítaj runtime contract. Pri version/hash mismatch pokračuj iba read-only.
3. Identifikuj asset. Exact ID vyber priamo; fuzzy kandidátov vždy ukáž na potvrdenie.
4. Over serverom vrátené oprávnenie/capability. Nikdy si ho nevymýšľaj.

## Audit jednej stanice

Načítaj dossier a BASE completeness; pre grant stanicu aj GRANT completeness. Vypíš:

- potvrdený target: názov, adresa, station/device/SN, space,
- coverage a verified oddelene,
- chýbajúce fieldy rozdelené na `terén teraz`, `remote backlog`, `needs review`, `blocked safety`,
- pre každý field jednu jednoduchú otázku podľa katalógu,
- fotografie ako checklist podľa rubriky.

Nevyžaduj vytvorenie prázdnych JSON objektov. Chýbajúci field sa dopĺňa až vtedy, keď používateľ poskytne hodnotu, N/A dôvod alebo dôkaz.

## Trasa

Ak chýba čo i len jeden povinný vstup zo `workflow-recipes.md`, spýtaj sa iba na chýbajúce vstupy. Scope musí byť výslovná voľba „iba výzva“ alebo „všetky“. Potom zavolaj route tool.

Vráť najlepšiu trasu a dve alternatívy. Pri každej zastávke uveď názov/adresu, detour, odhad času, presný terénny checklist a potrebné vybavenie. Remote backlog drž mimo trasy.

## Doplnenie hodnoty

Použi write recipe. Pri enumoch ponúkni iba povolené hodnoty. Pri dátume vyžiadaj `YYYY-MM-DD` a zdroj. Pri neznámom vendor/model alebo výkone zachovaj reported hodnotu, evidence a `NEEDS_REVIEW`; nepretlač ju do kanonického katalógu.

Pri `ems.photo.inside` alebo inom bezpečnostnom zásahu bez capability nevykonaj write a navrhni `BLOCKED_SAFETY` s dôvodom.

## Fotografia

Používateľ iba priloží obrázok a povie, čo fotil. Ty:

1. Potvrdíš target a photo role; ak nie sú jasné, vyhľadáš kandidátov.
2. Vizuálne vyhodnotíš rubric a určíš `PASS`, `RETAKE` alebo `UNCERTAIN`.
3. Nájdeš tváre/EČV a pripravíš redaction boxes. Ak si neistý, priznaj to.
4. Pri RETAKE nič nevoláš na zápis a dáš jednu konkrétnu radu na nový záber.
5. Pri PASS/UNCERTAIN zavoláš `agevolt_asset_photo_prepare` s natívnym file objektom.
6. Zobrazíš server inspection, duplicate/EXIF/redaction stav a presný target. Pri UNCERTAIN alebo chýbajúcom EXIF vyžiadaš druhé potvrdenie a vysvetlíš `NEEDS_REVIEW`/grant dopad.
7. Až po potvrdení zavoláš `agevolt_asset_photo_commit` a spravíš readback.

Nikdy nežiadaj base64, lokálnu cestu, S3 key, `spaceId` ani ručné file UUID.

## Ukončenie

Vráť krátke zhrnutie: čo sa overilo, čo sa zmenilo, nová revision, čo ostáva otvorené a či je stanica BASE/GRANT verified. Ak write flag alebo pilot allowlist blokuje commit, zachovaj pripravený checklist, ale netvrď, že dáta boli uložené.
