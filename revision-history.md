# Revision history

## 2026-07-17 — charging-asset-operations 0.1.11

- Field aj helpdesk skill automaticky zachytia jasnú frustráciu, opakované zlyhanie, chýbajúci tool/field/KB, neočakávané permission odmietnutie, contract mismatch alebo neúspešný readback.
- Sanitizovaný záznam používa centrálny `agevolt-ai-feedback` a SharePoint `AI Agent/feedback/inbox/`; rovnaké zlyhanie sa v jednom chate zapisuje iba raz.
- Bežné potvrdenie, fuzzy výber, oprávnený `RETAKE` ani správna bezpečnostná blokácia samy osebe nevytvárajú bug feedback.
- Teams je iba potvrdená urgentná eskalácia, nie feedback queue. Denný admin audit je read-only, zoskupuje duplicity a pripravuje najmenší approval pack bez zmeny protected source alebo mazania inboxu.

## 2026-07-17 — charging-asset-operations 0.1.10

- Asset kontrakt pridáva explicitné relation pole `station.parkingLot` pre kanonický default `evse_station.parking_lot_id`.
- `ASSIGN` prijme iba existujúce parkovisko z rovnakého space; cross-space alebo neexistujúce parkovisko sa odmietne. `UNASSIGN` odstráni iba default väzbu a parkovisko nezmaže.
- Parkovacie výnimky konektorov v `evse.parking_lot_id` sa pri zmene defaultu stanice nemenia.
- Dossier vracia `station.defaultParkingLotId`, `defaultParking.id` a `defaultParking.assignedStations`, aby skill vedel zmenu po uložení overiť.
- Očakávaný contract hash je `bd35413a334699b5c6f5724c6ee3ddf2d4418613f8a1102bedf99bb21603d28e`.

## 2026-07-17 — charging-asset-operations 0.1.9

- Asset kontrakt pridáva explicitné relation pole `station.location` pre kanonický stĺpec `evse_station.location_id`.
- `ASSIGN` prijme iba existujúcu lokalitu z rovnakého space; cross-space alebo neexistujúca lokalita sa odmietne. `UNASSIGN` odstráni iba väzbu a lokalitu nemaže.
- CREATE lokality a priradenie stanice ostávajú dve samostatné zmeny s vlastným preview, potvrdením a readbackom.
- Očakávaný contract hash je `7df20b94013e223b7baca010b9727c8c0fa227e140a453e513f1079f788aefcb`.

## 2026-07-17 — charging-asset-operations 0.1.8

- Field aj helpdesk skill sa pri prvom použití opýtajú na jednoduchý alebo technický štýl komunikácie; odporúčaný je jednoduchý režim.
- Jednoduchý režim používa bežné slovenské pomenovania, jednu otázku naraz a pred uložením ukáže starú a novú hodnotu bez pojmov `commit`, `fieldId`, `revision` alebo názvov MCP operácií.
- Technický režim môže zobraziť interné identifikátory a auditné detaily, ale nemení bezpečnostné potvrdenia ani ochranu citlivých údajov.
- Spoločné pravidlá sú v `kb/communication-style.md`, aby oba skilly komunikovali rovnako.
- Skill nesmie štýl odhadnúť podľa roly, pohlavia, slovníka ani naliehavosti; pred prvým MCP volaním musí na odpoveď používateľa počkať.

## 2026-07-17 — charging-asset-operations 0.1.6

- Plugin registruje samostatný Codex server ID `agevolt-charging-assets`, ktorý smeruje na produkčný BFF endpoint `https://api1.my.agevolt.com/mcp/agevolt/mcp`.
- Dočasný `agevolt-assets-read` WebSupport fallback už nie je v `.mcp.json`, skill dependencies ani runtime routovaní.
- Read, write a fotografie používajú iba BFF `agevolt_asset_*` tooly; pri chýbajúcom tool surface sa workflow zastaví na MCP OAuth/refresh kontrole bez raw HTTP alebo DB fallbacku.
- Plugin zostáva samostatne inštalovateľný a nekoliduje s generickým `agevolt-portal` pluginom.

## 2026-07-16 — charging-asset-operations 0.1.5

- Všetky štyri dočasné Asset MCP nástroje majú explicitné MCP anotácie
  `readOnlyHint=true` a `destructiveHint=false`, rovnako ako read nástroje
  SuperFaktúry.
- Codex tak nemusí pred read volaním vyžadovať write-like potvrdenie a
  neinteraktívny `codex exec` môže odoslať skutočný `tools/call`.
- Dočasná runtime diagnostika bola zo serverového kódu odstránená.

## 2026-07-16 — charging-asset-operations 0.1.4

- Autentifikácia pluginu je `ON_INSTALL`, rovnako ako pri funkčnom SuperFaktúra
  MCP. Codex tak dokončí OAuth pri inštalácii a neruší prvý read `tools/call`
  kvôli neinteraktívnemu on-use potvrdeniu.
- Asset MCP zostáva read-only a používa vlastný resource/audience; shared OAuth
  broker ani SuperFaktúra MCP sa nemenia.

## 2026-07-16 — charging-asset-operations 0.1.3

- Plugin už neregistruje duplicitný `agevolt-portal` MCP; ten zostáva vlastnený
  samostatným Portal pluginom a skill ho používa iba ako deklarovanú závislosť.
- `charging-asset-operations` registruje iba dočasný `agevolt-assets-read`, aby
  nevznikal konflikt MCP registrácie ani OAuth credential cache.
- Shared OAuth broker ani SuperFaktúra MCP sa touto zmenou nemenia.

## 2026-07-16 — charging-asset-operations 0.1.2

- Doplnený OAuth protected-resource metadata alias pod `/mcp/.well-known/...` pre Codex login.
- Doplnené CORS a OPTIONS hlavičky podľa overeného WebSupport MCP kontraktu.

## 2026-07-16 — charging-asset-operations 0.1.1

- Pridaný plugin `charging-asset-operations` s field a helpdesk skillom.
- Pridaný dočasný OAuth-protected `agevolt-assets-read` WebSupport MCP fallback.
- Fallback je provider-scoped, read-only, auditovaný a vracia redigovaný dossier.
- Write, fotografie, policy, invoice a reveal zostávajú výlučne na portal MCP/BFF.
