# AgeVolt Product Chargers Marketplace

Marketplace pre nabijacky, produkty, cenniky, navody a sluzby okolo nabijacej infrastruktury.

Ma sluzit ludom, ktori pripravuju alebo pouzivaju informacie o nabijackach a suvisiacich sluzbach: produktove navody, technicke parametre, cenniky, sluzby, servisne alebo obchodne podklady, porovnavanie variantov, zakaznicke vysvetlenia a internu KB okolo zariadeni.

Tento marketplace nema byt miestom pre portalove developer workflowy okolo myAgeVolt. Tie patria do `agevolt-product-myagevolt-marketplace`.

## Pluginy

### `charger-tender-bid-copilot`

Plugin pre predaj a podavanie tendrov na nabijacie stanice. Vznikol z GPT3/GPT6 tender chatov, kde sa najviac opakoval workflow `tender-review`: citanie zadavacej dokumentacie, kvalifikacie, poziadavky, rizika, terminy a checklist podania.

V1 obsahuje iba public-safe workflow pravidla a odkazy na private KB. Konkretne tender dokumenty, cenniky, zakaznicke data, rozpocty a interne rozhodnutia ostavaju mimo public Gitu.

### `charging-asset-operations`

Plugin pre helpdesk a terénnych technikov: identifikácia stanice, audit
completeness, dossier, checklisty a striktne obmedzené zapisovanie asset údajov
a fotografií cez produkčný BFF MCP.

Plugin registruje samostatný Codex server ID `agevolt-charging-assets` na
existujúcom BFF Portal MCP endpointe. OAuth sa spúšťa pri inštalácii a
WebSupport PHP fallback nie je súčasťou runtime registrácie.
