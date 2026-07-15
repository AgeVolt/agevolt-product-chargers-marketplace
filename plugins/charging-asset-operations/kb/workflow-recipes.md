# Workflow recipes

## Trasa technika

Pred volaním route toolu musí byť známe všetko:

1. Odkiaľ a kam ide používateľ.
2. Scope: `GRANT_ONLY` alebo `ALL`. Ak ho nepovedal, spýtaj sa: „Chceš iba stanice z výzvy alebo všetky stanice?“
3. Maximálna obchádzka v km.
4. Maximálny počet zastávok.
5. Capability technika: najmenej jedna z `VISUAL_PHOTO`, `NFC`, `PHASE_MEASUREMENT`, `QUALIFIED_SWITCHBOARD_ACCESS`.

Do trasy patria iba `FIELD`/`BOTH` medzery, ktoré capability pokrýva. `BLOCKED_SAFETY` bez kvalifikácie vynechaj. Invoice, policy, projekty a business kontakty daj do samostatného remote backlogu. Vráť best route a dve alternatívy, detour, checklist a odhad minút na zastávke.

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

## Delete recipe

„Zmazať“ musí byť preložené na konkrétnu bezpečnú operáciu: CLEAR hodnota, REMOVE nested položka, UNASSIGN väzba alebo REMOVE attachment UUID. Ak používateľ žiada zmazať stanicu/konektor/space/EMS skupinu, odmietni a ponúkni iba podporovanú korekciu.
