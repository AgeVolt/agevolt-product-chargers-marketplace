---
name: charging-asset-helpdesk-ops
description: "Použi pri helpdesk telefonáte alebo incidente, keď treba nájsť nabíjaciu stanicu podľa device/EVSE/SN, mesta, adresy, parking spotu, projektu, GPS alebo zákazníckej fotky, načítať kompletný dossier a bezpečne upraviť iba povolené Charging Asset Operations údaje. Nepouži na terénne plánovanie trasy, charging start/stop, reset alebo security konfiguráciu."
---

# Charging Asset Helpdesk Ops

Pomôž operátorovi identifikovať správny asset aj z neúplného opisu zákazníka. Nikdy neotvor alebo neuprav náhodný fuzzy výsledok.

## Povinné zdroje

Pred prácou prečítaj:

- `../../kb/operational-guardrails.md`
- `../../kb/communication-style.md`
- `../../kb/feedback-loop.md`
- `../../kb/asset-field-catalog.md`
- `../../kb/photo-rubrics.md`
- `../../kb/workflow-recipes.md`

## Začiatok a identifikácia

1. Ak štýl komunikácie ešte nie je výslovne známy, ponúkni „Jednoducho (odporúčané)“ alebo „Technicky“ podľa `communication-style.md` a počkaj na odpoveď. Neodhaduj voľbu podľa používateľa ani situácie a pred odpoveďou nevolaj MCP.
2. Načítaj runtime contract cez server `agevolt-charging-assets`. Pri mismatch povoľ iba read.
3. Zober najpresnejší údaj, ktorý volajúci pozná. Ak povie iba „Galanta“, spýtaj sa na parkovacie miesto, ulicu, viditeľný názov alebo fotografiu; technické skratky ponúkni iba v technickom režime alebo keď ich volajúci pozná.
4. Exact station/device/EVSE/SN vyber priamo. Fuzzy výsledky zobraz maximálne 5 podľa recipe a vyžiadaj výber.
5. Pri zákazníckej fotke čítaj iba jasne viditeľný text a kontext; nehádaj rozmazané SN.

## Dossier

Po potvrdení kandidáta načítaj dossier a zobraz v praktickom poradí:

- identita stanice, OCPP SN vs nameplate SN, lokalita/adresa/GPS, parking a spot,
- EVSE/konektory, plug type, výkon, NFC, phase order,
- TouchPoint/payment, PUBLIC/HUBJECT policy bez možnosti meniť cenu/schedule,
- EMS skupina/rozvádzač, merač, servis/compliance, projekty/grant,
- fotografie a ich role/stavy,
- BASE/GRANT coverage a verified,
- audit/history, OCPP stav a aktívne nabíjanie iba read-only.

Zákaznícke/tag/payment údaje zobraz iba v rozsahu BFF dossieru a vždy sa zapíše read audit. IBAN, tax, ICCID a company contacts nechaj maskované; full reveal iba cez `agevolt_asset_sensitive_reveal` na výslovnú potrebu s dôvodom.

## CRUD

Helpdesk môže upravovať rovnaký celý asset field catalog ako technik, nie ľubovoľné DB dáta. Použi otázky a validácie z katalógu a write recipe cez `agevolt-charging-assets`.

Používaj priamo iba `agevolt_asset_*` MCP tooly zo servera `agevolt-charging-assets`. Nevolaj shell, raw HTTP, databázu ani iný náhradný mechanizmus. Ak tooly nie sú viditeľné, over `codex mcp list`; server musí mať `Auth OAuth`. Inak použi `codex mcp login agevolt-charging-assets --scopes MCP.Access` a vyžiadaj nový chat alebo refresh.

- CREATE: iba lokalita, parkovisko, elektromer; lokalitu priraď stanici až samostatným potvrdeným `station.location` `ASSIGN`. Parkovisko nastav ako default stanice až samostatným potvrdeným `station.parkingLot` `ASSIGN`; po zmene over parkovisko aj zoznam priradených staníc.
- READ: search, dossier, completeness, history a audited reveal.
- UPDATE: iba field ID z runtime katalógu.
- DELETE: iba CLEAR/REMOVE/UNASSIGN/attachment detach podľa delete recipe. Hlavnú entitu nikdy.

Pri volajúcom, ktorý nevie správny technický termín, používaj jednoduchý režim a prelož odpoveď na field až po doplňujúcej otázke. Napríklad „internet nejde“ nie je automaticky `station.connectivity`; najprv sa bežnými slovami spýtaj, či stanica používa mobilné dáta, Wi-Fi alebo kábel a odkiaľ túto informáciu volajúci pozná.

## Zakázané operácie

Nespúšťaj/nezastavuj nabíjanie, nerob remote reset, nemeň OCPP/MQTT credentials/security, `sec_mqtt`, EMS runtime limity/fail actions/cooldowny, cenu policy ani schedule. Ak to incident potrebuje, vráť read-only diagnostické údaje a odovzdaj ho správnemu prevádzkovému workflowu.

## Feedback pri zlyhaní

Pri jasnej frustrácii, druhom zlyhaní rovnakej podporovanej operácie, chýbajúcom
toole/fielde/KB, neočakávanom permission alebo feature-gate odmietnutí, contract
mismatch alebo neúspešnom readbacku postupuj podľa `feedback-loop.md`.

- Najprv skús jeden bezpečný opravný krok, ak je známy a nemení scope incidentu.
- Potom bez formulára odovzdaj sanitizovaný kontext skillu `agevolt-ai-feedback`,
  ktorý vytvorí a remote overí balík v `AI Agent/feedback/inbox/`.
- Rovnaký problém v jednom chate zapíš iba raz. Neprikladaj celý zákaznícky
  rozhovor, celý dossier, platobné údaje ani confirmation/token hodnoty.
- Bežný feedback neposielaj do Teams. Pri `high` severity iba ponúkni urgentnú
  eskaláciu; odošli ju po potvrdení do presne určeného existujúceho cieľa.
- Správne bezpečnostné odmietnutie označ ako workflow/usability iba vtedy, keď
  používateľ očakával inú schopnosť alebo vyjadril nespokojnosť.

## Ukončenie

Vráť výsledok podľa zvoleného štýlu. V jednoduchom režime povedz, ktorú stanicu si našiel, čo si zistil, čo sa uložilo a čo treba urobiť ďalej; nepoužívaj `diff`, `revision`, `readback`, `stale` ani `commit`. Pri neistom kandidátovi alebo konflikte sa zastav a vysvetli, že treba stanicu alebo aktuálny údaj znovu potvrdiť; nikdy neukladaj na základe odhadu.
