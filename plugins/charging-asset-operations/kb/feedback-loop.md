# Feedback loop pre Charging Asset Operations

Tento dokument určuje, ako oba Charging Asset skilly zachytia problém bez toho,
aby technik alebo helpdesk museli vypĺňať formulár. Kanonický cieľ je centrálny
SharePoint queue `AI Agent/feedback/inbox/` podľa skillu `agevolt-ai-feedback`.
Teams je iba voliteľná eskalácia, nie úložisko ani zdroj pravdy.

## Kedy feedback zachytiť automaticky

Vytvor krátky sanitizovaný feedback balík, ak nastane aspoň jeden signál:

- používateľ jasne povie, že výsledok nepomohol, je nesprávny alebo je frustrovaný,
- rovnaká podporovaná operácia zlyhá dvakrát v jednom chate,
- MCP tool, contract, prepare, commit, upload alebo readback skončí neočakávanou chybou,
- runtime kontrakt neobsahuje field alebo operáciu, ktorú tento plugin verejne sľubuje,
- skill nevie pokračovať pre chýbajúcu KB, nejednoznačný proces alebo neexistujúci tool,
- autorizácia alebo feature gate odmietne operáciu, ktorú má podľa potvrdenej roly a kontraktu používateľ vedieť vykonať,
- používateľ musí opakovane opravovať identifikáciu assetu, význam fieldu alebo očakávaný workflow.

Feedback nevytváraj iba preto, že:

- skill čaká na povinné potvrdenie,
- fuzzy vyhľadávanie potrebuje výber používateľa,
- fotografia dostala oprávnený verdikt `RETAKE`,
- capability alebo bezpečnostné pravidlo správne zablokovalo nebezpečnú operáciu,
- používateľ požiadal o operáciu, ktorú skill zámerne nesmie robiť.

Ak používateľ aj pri správnom bezpečnostnom odmietnutí očakával inú schopnosť
alebo vyjadrí nespokojnosť, zachyť to ako `workflow` alebo `usability`, nie ako
bug a nenavrhuj oslabenie bezpečnostnej hranice.

## Obsah balíka

Použi centrálny formát z `agevolt-ai-feedback` a navyše, ak sú známe, uveď:

```text
Failure stage: contract/search/dossier/prepare/commit/photo/readback/auth/other
Operation: ľudský názov operácie a bezpečný MCP tool name
Entity type:
Field ID:
Asset reference: iba nevyhnutný station/device/EVSE identifikátor
Expected result:
Observed result:
Error category: permission/validation/contract/tool/runtime/stale/unknown
Attempt count:
Skill version:
Contract version/hash:
Fresh chat reproduction prompt:
```

Nikdy nepridávaj `confirmation_id`, OAuth token, cookie, heslo, celý dossier,
celé telo chatu, zákaznícke platobné údaje, nemaskovaný ICCID/IBAN, fotografiu
ani raw export. Presnú serverovú chybu možno pridať iba po odstránení tokenov,
osobných údajov a nepotrebného payloadu.

## Uloženie a odpoveď používateľovi

1. Použi flow skillu `agevolt-ai-feedback` a vytvor jeden balík v
   `AI Agent/feedback/inbox/YYYY-MM-DD-HHMM-sanitized-topic/`.
2. Povinne over remote SharePoint stav. Bez read-backu vráť
   `FEEDBACK_SYNC_PENDING` a netvrď, že tím feedback dostal.
3. Po úspechu pokračuj v pôvodnej úlohe, ak existuje bezpečný alternatívny krok.
4. V jednoduchom režime povedz iba:
   „Tento problém som zapísal pre tím AgeVolt AI. Môžeme pokračovať ďalším bezpečným krokom.“
5. Rovnaké zlyhanie v jednom chate zapisuj iba raz. Ďalší pokus doplň do počtu
   pokusov, nevytváraj duplicitný balík.

## Teams eskalácia

Bežný feedback neposielaj automaticky do Teams. SharePoint inbox je spoločný
queue a zabraňuje náhodným správam nesprávnym ľuďom.

Pri `high` severity ponúkni jednu krátku otázku, či chce používateľ urgentnú
Teams eskaláciu. Správu odošli iba po potvrdení a iba do presne určeného
existujúceho chatu alebo kanála. Správa obsahuje link na feedback balík a
sanitizovaný súhrn; neobsahuje celý chat, credential ani citlivý dossier.

## Denný admin audit

Odporúčaná osobná Codex automatizácia admina raz denne:

- číta iba `AI Agent/feedback/inbox/`,
- vyberie feedback pre `product-chargers / charging-asset-operations`,
- zoskupí duplicity podľa skillu, failure stage, operation, field ID a error category,
- zoradí `high`, opakované a viacpoužívateľské problémy pred jednotlivými návrhmi,
- pri každej skupine určí pravdepodobnú vrstvu opravy: skill, KB, MCP/BFF, DB kontrakt, OAuth/config alebo onboarding,
- pripraví fresh-chat reprodukciu a approval pack pre najmenší opraviteľný celok,
- nič nemaže, nemení protected source, nevykonáva PROD write a neposiela Teams správu.

Inbox zostáva pending queue. Zapracovanie alebo odmietnutie a následné zmazanie
balíka robí admin samostatne podľa Creator pravidiel.
