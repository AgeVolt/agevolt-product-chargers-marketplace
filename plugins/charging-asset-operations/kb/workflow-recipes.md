# Workflow recipes

## Trasa technika

Pred výberom kandidátov a plánovaním trasy musí byť známe všetko:

1. Odkiaľ a kam ide používateľ.
2. Scope: `GRANT_ONLY` alebo `ALL`. Ak ho nepovedal, spýtaj sa: „Chceš iba stanice z výzvy alebo všetky stanice?“
3. Maximálna obchádzka v km.
4. Maximálny počet zastávok.
5. Capability technika: najmenej jedna z `VISUAL_PHOTO`, `NFC`, `PHASE_MEASUREMENT`, `QUALIFIED_SWITCHBOARD_ACCESS`.

Do trasy patria iba `FIELD`/`BOTH` medzery, ktoré capability pokrýva. `BLOCKED_SAFETY` bez kvalifikácie vynechaj. Invoice, policy, projekty a business kontakty daj do samostatného remote backlogu.

Server-side Google Routes API ani používateľov API kľúč sa nepoužíva. Best route, alternatívy a detour uveď iba z dostupného Codex first-party browser routing alebo dôveryhodného portal route toolu. Ak nie sú dostupné, vráť overených kandidátov a checklist bez vymysleného poradia alebo detour.

## Identifikácia pre helpdesk

Hľadaj postupne podľa najpresnejšieho známeho údaja: station UUID/device ID/EVSE ID/OCPP SN/nameplate SN → parking spot + mesto → projekt → adresa → GPS → zákaznícka fotografia. Pri fotografii najprv opíš viditeľný vendor/model, SN/QR len ak je čitateľný, spot a okolie; nič z rozmazaného textu nehádaj.

Ak je viac kandidátov, zobraz najviac 5: station name, mesto/adresa, parking spoty, device/SN maskovaný suffix a vzdialenosť. Požiadaj o výber; dossier neotváraj pre náhodný prvý výsledok.

## Write recipe

1. Načítaj dossier alebo target context.
2. Vyber field ID iba z runtime katalógu.
3. Vysvetli požadovaný formát jednoduchou otázkou; enum zobraz ako možnosti.
4. Validuj lokálne podľa `asset-field-catalog.md`.
5. Zavolaj prepare s `expectedRevision`, reason a source `TECHNICIAN_TOOL` alebo `HELP_DESK_TOOL`.
6. Ukáž diff bez `confirmation_id`.
7. Po explicitnom potvrdení zavolaj commit.
8. Readbackom over hodnotu, revision a audit. Pri stale konflikte znovu načítaj a nezačni automaticky nový commit.

Write recipe je povolený iba cez server `agevolt-charging-assets` na produkčnom BFF MCP. Iný kanál ho nikdy nenahrádza.

## Vytvorenie a priradenie lokality

CREATE lokality a priradenie stanice sú dve samostatné potvrdené zmeny:

1. Vytvor `EVSE_STATION_LOCATION` a readbackom získaj jej UUID a space.
2. Over, že stanica aj lokalita patria do rovnakého space. Pri rozdiele sa zastav.
3. Používateľovi ukáž názov/adresu lokality a potvrdenú stanicu. V jednoduchom režime sa spýtaj: „Mám túto lokalitu priradiť k stanici?“
4. Po súhlase priprav na stanici field `station.location`, action `ASSIGN` a value s UUID lokality.
5. Po druhom potvrdení vykonaj commit a dossier/readbackom over `locationId`, názov aj adresu.

Na odobratie väzby použi `station.location` s action `UNASSIGN`. Lokalitu tým nemaž. Nikdy nehádaj field ID, nepouži `location.name` a nepriraďuj lokalitu automaticky len preto, že bola práve vytvorená.

## Vytvorenie a priradenie parkoviska

CREATE parkoviska a nastavenie default parkoviska stanice sú dve samostatné potvrdené zmeny:

1. Vytvor `EVSE_PARKING_LOT` alebo vyber existujúce parkovisko a readbackom získaj jeho UUID a space.
2. Over, že stanica aj parkovisko patria do rovnakého space. Pri rozdiele sa zastav.
3. Používateľovi ukáž názov parkoviska, potvrdenú stanicu a jej aktuálne default parkovisko. V jednoduchom režime sa spýtaj: „Mám toto parkovisko priradiť k stanici?“
4. Po súhlase priprav na stanici field `station.parkingLot`, action `ASSIGN` a value s UUID parkoviska.
5. Po druhom potvrdení vykonaj commit a dossier/readbackom over `station.defaultParkingLotId`, `defaultParking.id` a že `defaultParking.assignedStations` obsahuje potvrdenú stanicu.

Na odobratie default väzby použi `station.parkingLot` s action `UNASSIGN`. Parkovisko tým nemaž a nemeň `evse.parking_lot_id`; konektor môže mať vlastnú parkovaciu výnimku. Nikdy nepouži `parking.name` ako náhradu relation fieldu a samotný CREATE nepovažuj za priradenie.

## Delete recipe

„Zmazať“ musí byť preložené na konkrétnu bezpečnú operáciu: CLEAR hodnota, REMOVE nested položka, UNASSIGN väzba alebo REMOVE attachment UUID. Ak používateľ žiada zmazať stanicu/konektor/space/EMS skupinu, odmietni a ponúkni iba podporovanú korekciu.
