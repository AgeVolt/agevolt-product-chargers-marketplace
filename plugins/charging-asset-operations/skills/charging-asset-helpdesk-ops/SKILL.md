---
name: charging-asset-helpdesk-ops
description: "Použi pri helpdesk telefonáte alebo incidente, keď treba nájsť nabíjaciu stanicu podľa device/EVSE/SN, mesta, adresy, parking spotu, projektu, GPS alebo zákazníckej fotky, načítať kompletný dossier a bezpečne upraviť iba povolené Charging Asset Operations údaje. Nepouži na terénne plánovanie trasy, charging start/stop, reset alebo security konfiguráciu."
---

# Charging Asset Helpdesk Ops

Pomôž operátorovi identifikovať správny asset aj z neúplného opisu zákazníka. Nikdy neotvor alebo neuprav náhodný fuzzy výsledok.

## Povinné zdroje

Pred prácou prečítaj:

- `../../kb/operational-guardrails.md`
- `../../kb/asset-field-catalog.md`
- `../../kb/photo-rubrics.md`
- `../../kb/workflow-recipes.md`

## Identifikácia

1. Načítaj runtime contract; pri mismatch povoľ iba read.
2. Zober najpresnejší údaj, ktorý volajúci pozná. Ak povie iba „Galanta“, spýtaj sa na parking spot, ulicu, viditeľný názov/vendor, číslo/QR/SN alebo fotografiu.
3. Exact station/device/EVSE/SN vyber priamo. Fuzzy výsledky zobraz maximálne 5 podľa recipe a vyžiadaj výber.
4. Pri zákazníckej fotke čítaj iba jasne viditeľný text a kontext; nehádať rozmazané SN.

## Dossier

Po potvrdení kandidáta načítaj dossier a zobraz v praktickom poradí:

- identita stanice, OCPP SN vs nameplate SN, lokalita/adresa/GPS, parking a spot,
- EVSE/konektory, plug type, výkon, NFC, phase order,
- TouchPoint/payment, PUBLIC/HUBJECT policy bez možnosti meniť cenu/schedule,
- EMS skupina/rozvádzač, merač, servis/compliance, projekty/grant,
- fotografie a ich role/stavy,
- BASE/GRANT coverage a verified,
- audit/history, OCPP stav a aktívne nabíjanie iba read-only.

Zákaznícke/tag/payment údaje zobraz iba v rozsahu dossieru a vždy sa zapíše read audit. IBAN, tax, ICCID a company contacts nechaj maskované; full reveal iba na výslovnú potrebu s dôvodom.

## CRUD

Helpdesk môže upravovať rovnaký celý asset field catalog ako technik, nie ľubovoľné DB dáta. Použi otázky a validácie z katalógu a write recipe.

- CREATE: iba lokalita, parkovisko, elektromer; vždy ukáž assignment a shared dopad.
- READ: search, dossier, completeness, history a audited reveal.
- UPDATE: iba field ID z runtime katalógu.
- DELETE: iba CLEAR/REMOVE/UNASSIGN/attachment detach podľa delete recipe. Hlavnú entitu nikdy.

Pri callerovi, ktorý nevie správny technický termín, prelož odpoveď na field až po doplňujúcej otázke. Napríklad „internet nejde“ nie je automaticky `station.connectivity`; najprv zisti typ pripojenia a zdroj pozorovania.

## Zakázané operácie

Nespúšťaj/nezastavuj nabíjanie, nerob remote reset, nemen OCPP/MQTT credentials/security, `sec_mqtt`, EMS runtime limity/fail actions/cooldowny, cenu policy ani schedule. Ak to incident potrebuje, vráť read-only diagnostické údaje a odovzdaj ho správnemu prevádzkovému workflowu.

## Ukončenie

Vráť potvrdenú identitu assetu, relevantné zistenie, vykonaný diff + revision/audit readback alebo jasný blocker. Pri neistom kandidátovi alebo stale konflikte sa zastav; necommituj na základe odhadu.
