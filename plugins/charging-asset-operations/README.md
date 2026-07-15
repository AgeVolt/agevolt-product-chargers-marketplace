# Charging Asset Operations

Plugin obsahuje dva oddelené workflowy nad jedným uzavretým MCP kontraktom:

- `charging-asset-field-ops`: audit, trasa, checklist, dopĺňanie údajov a fotografií v teréne.
- `charging-asset-helpdesk-ops`: identifikácia stanice, kompletný dossier a striktne obmedzený CRUD.

Používa jediný existujúci AgeVolt portal MCP endpoint `https://api1.my.agevolt.com/mcp/agevolt/mcp` a jeho OAuth/token-exchange flow. Nevytvára druhý MCP server, druhé prihlásenie, API kľúč ani verejný S3 upload. Produkčné write/photos/policy-invoice flagy a pilotný space allowlist sú riadené serverom.

DB kontrakt je verzia `1`, hash `a619478a2dbb3a39191774d1ba37d7e68f154fcb78f80a907d4e9a057a6ddbba`. Skill pri prvom read porovná runtime verziu/hash a pri odchýlke zastaví write.
