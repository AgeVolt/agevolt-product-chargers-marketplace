# Asset field catalog v1

Runtime DB katalóg je autorita. Tento public-safe sprievodca vysvetľuje, ako má Codex viesť používateľa. Očakávaný hash: `bd35413a334699b5c6f5724c6ee3ddf2d4418613f8a1102bedf99bb21603d28e`.

## Stanica

| Field ID | Pýtaj sa / prijmi | Validácia a dôkaz |
|---|---|---|
| `station.identity.vendorModel` | vyber vendor a model z ponúknutého katalógu | dvojica musí existovať; nameplate/foto; neznámu dvojicu daj do reported field |
| `station.identity.reportedVendorModel` | presný text vendor/model zo štítku | povinné foto/dôkaz, vždy `NEEDS_REVIEW` |
| `station.identity.nameplateSerial` | presné fyzické SN zo štítku | nepliesť s OCPP `sn`; foto nameplate alebo dokument |
| `station.deviceId` | presný OCPP device ID | controlled correction, SECOND, systémový dôkaz |
| `station.ocppSerial` | OCPP `sn` | controlled correction, SECOND; mismatch s nameplate zachovať, nie prepisovať |
| `station.ocppFirstSeenAt` | ISO timestamp prvého OCPP seen | controlled correction, SECOND, SYSTEM evidence; N/A povolené |
| `station.touchpoint` | vyber existujúci TouchPoint rovnakého space | nevytvára sa nový; SECOND; UNASSIGN je povolený |
| `station.location` | vyber existujúcu lokalitu alebo UUID práve vytvorenej lokality | iba rovnaký space; SECOND; `ASSIGN/UNASSIGN`; po CREATE sa nepriradí automaticky |
| `station.parkingLot` | vyber existujúce parkovisko alebo UUID práve vytvoreného parkoviska | default stanice; iba rovnaký space; SECOND; `ASSIGN/UNASSIGN`; EVSE výnimky sa nemenia |
| `station.paymentEnabled` | áno/nie | vyžaduje TouchPoint/projekt; SECOND |
| `station.connectivity` | primary `MOBILE/WIFI_EXTERNAL/WIFI_TOUCHPOINT/ETHERNET/OTHER`, voliteľný backup a poznámka | OTHER musí mať poznámku; N/A povolené |
| `station.sim` | ICCID, status `ACTIVE/INACTIVE/SUSPENDED/DEACTIVATED`, dátum aktivácie | celý blok alebo N/A; ICCID sensitive/reveal |
| `station.lifecycle` | `deliveredOn`, `warrantyUntil`, `extendedSlaUntil` + zdroj každého dátumu | dátumy chronologicky; dodanie nie v budúcnosti; zdroj `DOCUMENT/NAMEPLATE/SYSTEM/CUSTOMER/MANUAL` |
| `station.projects` | číslo/názov, žiadateľ/operator, `isGrant`, `PLANNED/ACTIVE/COMPLETED/CANCELLED`, primary | viac projektov, presne jeden primary; CANCELLED nie je grant; legacy root je read-only coverage fallback |
| `station.touchpointModifications` | typ `FOIL/WHITE_COATING/SIGN/OTHER`, stav, dátum, poznámka | stav `INSTALLED/NOT_INSTALLED/DAMAGED/REMOVED/NEEDS_REVIEW`; OTHER poznámka; evidence |
| `station.serviceContacts` | rola, meno, telefón/email | rola `SERVICE/EMERGENCY/ELECTRICIAN/INSTALLER/OWNER_REPRESENTATIVE/OTHER`; OTHER vysvetli |
| `station.ursoRegistration` | áno/nie | pri áno referencia a zdroj; evidence |
| `station.inspections` | typ, scope, dátum, platnosť, výsledok, referencia | dokument určuje station vs location scope |
| `station.photo.overview/detail/nameplate/revisionReport` | natívna fotografia podľa rubriky | iba photo prepare/commit; UUID sa nevpisuje ručne |
| `station.notes` | krátka prevádzková poznámka | bez secretov a domnienok; N/A povolené |

## EVSE / konektor

| Field ID | Pýtaj sa / prijmi | Validácia a dôkaz |
|---|---|---|
| `evse.plugType` | vyber existujúci plug type katalóg | kanonický stĺpec; vizuálny dôkaz |
| `evse.connectorPowerW` | výkon vo wattoch | mimo katalógu povolený len s evidence + `NEEDS_REVIEW` |
| `evse.parkingSpot` | fyzické číslo/názov spotu, max 5 znakov | vizuálne overiť; N/A povolené |
| `evse.geo` | lat/lng alebo potvrdený geokód | SECOND; atomicky `geo` + `geo_json`; neuložiť geokód bez potvrdenia |
| `evse.emsGroup` | vyber existujúcu EMS group rovnakého space | SECOND; ASSIGN/UNASSIGN |
| `evse.phaseOrder` | jedna z `123,132,213,231,312,321` | capability `PHASE_MEASUREMENT`; SECOND; atomický meta + EMS columns write |
| `evse.nfcUri` | naskenované HTTPS URI | capability NFC; blokuj HTTP, IP, localhost, interný host a credentials |
| `evse.photo.installation/detail` | natívna fotografia | podľa rubriky; UUID ručne nie |

## Parkovisko a lokalita

| Field ID | Pýtaj sa / prijmi | Validácia a dôkaz |
|---|---|---|
| `parking.name` | kanonický názov parkoviska | povinný |
| `parking.description` | stručný popis | N/A povolené |
| `parking.locationHint` | inštrukcia „kde presne“ | praktická terénna veta, N/A povolené |
| `parking.geo` | voliteľné lat/lng | SECOND, potvrdenie mapy |
| `parking.photo.situation/horizontal/vertical` | natívne fotografie | podľa rubriky; accessibility/opening_hours sú read-only |
| `location.name` | kanonický názov lokality | SECOND; pri shared location ukáž dopad |
| `location.description` | popis vstupu/príjazdu | SECOND; shared impact; N/A povolené |
| `location.address` | štruktúrovaná ulica, číslo, mesto, PSČ, krajina | SECOND; neukladaj nepotvrdený geokód |
| `location.geo` | lat/lng + provider, accuracy, observedAt | SECOND; používateľ musí geokód potvrdiť |
| `location.inspections` | revízie so scope lokality | scope podľa dokumentu |
| `location.photo.situation/revisionReport` | natívne fotografie/dokument | podľa rubriky |

Skill môže CREATE lokalitu a priradiť ju stanici cez `station.location`, ale nikdy ju DELETE. Po CREATE vždy ukáž vytvorenú lokalitu a zvlášť sa opýtaj, či ju má priradiť potvrdenej stanici.

Skill môže CREATE parkovisko a následne ho priradiť ako default stanice cez `station.parkingLot`. CREATE a ASSIGN sú dve samostatné potvrdené zmeny. UNASSIGN odoberie iba default väzbu stanice; parkovisko nezmaže a `evse.parking_lot_id` konektorových výnimiek nemení.

## Elektromer a EMS skupina

| Field ID | Pýtaj sa / prijmi | Validácia a dôkaz |
|---|---|---|
| `meter.name` | kanonický názov | povinný |
| `meter.serialNumber` | presné SN | controlled correction, SECOND, evidence |
| `meter.emsGroup` | existujúca group rovnakého space | ASSIGN/UNASSIGN, SECOND |
| `meter.integration` | `TECO/SHELLY/OTHER`, manufacturer/model | OTHER vyžaduje popis; N/A povolené |
| `meter.sensor` | `ROGOWSKI/CURRENT_TRANSFORMER/DIRECT/OTHER`, nominálny prúd | Rogowski/CT vyžaduje kladný nominalCurrentA a evidence |
| `meter.connectivity` | connectivity typ + poznámka | OTHER poznámka; `sec_mqtt` sa nemení |
| `meter.photo.installation/detail` | natívne fotografie | podľa rubriky |
| `ems.switchboard` | ochrana `FUSE/DEON/CIRCUIT_BREAKER/OTHER`, rating A, label, manufacturer, reserved kW, output cable, GPS | evidence; child dedí nearest parent a môže override; N/A povolené |
| `ems.photo.situationAccess` | prístup a label rozvádzača | `VISUAL_PHOTO` |
| `ems.photo.inside` | vnútro rozvádzača | iba `QUALIFIED_SWITCHBOARD_ACCESS`, SECOND; inak `BLOCKED_SAFETY` |
| `ems.photo.smartSystemDetail` | smart systém/label/zapojenie | kvalifikovaný prístup |

## Space/business a policy

| Field ID | Pýtaj sa / prijmi | Validácia a dôkaz |
|---|---|---|
| `space.business.providerDisplayName` | zobrazovaný názov providera | skutočný `provider_origin` je read-only |
| `space.business.companyContacts` | kontakt + rola `LEGAL_REPRESENTATIVE/BILLING/TECHNICAL/PROJECT/EMERGENCY/OTHER` | highly sensitive; OTHER vysvetli; reveal audit |
| `space.operatorName` | kanonický operator name | SECOND; ukáž ovplyvnené stanice |
| `space.invoiceData` | iba povolené invoice údaje | SECOND; IBAN formát + dvojité potvrdenie; tax údaje masked |
| `space.invoiceTerms` | invoice terms/self-billing sekvencia | SECOND; controlled correction a collision check |
| `policy.publicAssignment` | priraď/odober existujúcu kompatibilnú PUBLIC policy alebo kópiu admin template | SECOND; nemení price/schedule/payload; server flag/template gate |
| `policy.hubjectAssignment` | to isté pre `EROAMING_HUBJECT` | SECOND; bez schválenej template nevykonať |
