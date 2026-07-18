# Charging Asset Operations

Plugin obsahuje dva oddelené workflowy nad jedným uzavretým MCP kontraktom:

- `charging-asset-field-ops`: audit, trasa, checklist, dopĺňanie údajov a fotografií v teréne.
- `charging-asset-helpdesk-ops`: identifikácia stanice, kompletný dossier a striktne obmedzený CRUD.

Pri prvom použití v chate sa oba skilly opýtajú, či má byť komunikácia jednoduchá alebo technická. Jednoduchý režim je odporúčaný pre terénnych technikov a helpdesk: používa bežné slovenské slová, jednu otázku naraz a pred uložením opisuje zmenu bez interných pojmov ako `commit`, `fieldId` alebo `revision`.

Plugin registruje vlastný Codex server ID `agevolt-charging-assets`, ktorý smeruje na produkčný BFF endpoint `https://api1.my.agevolt.com/mcp/agevolt/mcp`. Vlastný ID robí plugin samostatne inštalovateľný a nekoliduje s generickým pluginom `agevolt-portal`. OAuth sa dokončí pri inštalácii.

Read, write, fotografie, policy, invoice a reveal používajú iba allowlistované `agevolt_asset_*` nástroje z BFF. Plugin nikdy nevolá raw HTTP, raw SQL, generickú procedúru ani WebSupport PHP fallback. Zápisy a fotografie zachovávajú prepare/commit, autorizáciu, audit a readback.

Lokalitu možno vytvoriť a následne explicitne priradiť stanici cez `station.location`. Väzba prijme iba existujúcu lokalitu z rovnakého space, podporuje bezpečné odobratie a po každej zmene vyžaduje readback.

Parkovisko možno vytvoriť alebo vybrať a následne explicitne nastaviť ako default stanice cez `station.parkingLot`. Väzba prijme iba existujúce parkovisko z rovnakého space, podporuje bezpečné odobratie, nemení konektorové výnimky a readback ukáže parkovisko aj jeho priradené stanice.

Ak skill narazí na jasnú frustráciu, opakované zlyhanie, chýbajúci field/tool/KB,
neočakávané odmietnutie alebo neúspešný readback, vytvorí cez spoločný
`agevolt-ai-feedback` sanitizovaný balík v SharePoint
`AI Agent/feedback/inbox/`. Teams nie je feedback úložisko; urgentná eskalácia
sa odošle iba po potvrdení do presne určeného cieľa. Denný admin audit queue je
read-only a nesmie sám meniť protected source ani mazať feedback.

DB kontrakt je verzia `1`, hash `bd35413a334699b5c6f5724c6ee3ddf2d4418613f8a1102bedf99bb21603d28e`. Skill pri prvom read porovná runtime verziu/hash a pri odchýlke zastaví write.

Po inštalácii over `codex mcp list`. Server `agevolt-charging-assets` musí mať `Auth OAuth`; ak login chýba, použi `codex mcp login agevolt-charging-assets --scopes MCP.Access` a otvor nový chat.
