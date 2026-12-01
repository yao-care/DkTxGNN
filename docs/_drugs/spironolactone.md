---
layout: default
title: Spironolactone
parent: Kun modelforudsigelse (L5)
nav_order: 774
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "spironolactone"
predicted_indications: ["hypotrichosis simplex of the scalp", "congenital hypotrichosis milia"]
description: "Spironolactone: forudsagt ny indikation Hypotrichosis simplex i hovedbunden (hypotrichosis simplex of the scalp) (evidensniveau L5). I Danmark, markedsføringstilladelser: 17 (gyldige: 17)"
---

# Spironolactone
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **2** stk.
{: .fs-6 .fw-300 }

---

## Indholdsfortegnelse
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<div id="pharmacist" markdown="1">

## Farmaceutens vurderingsrapport

</div>

## Spironolactone: Hypotrichosis simplex i hovedbunden (hypotrichosis simplex of the scalp)
{: .text-alpha }

## Sammenfatning i en enkelt sætning

Spironolacton er en aldosteronantagonist, der oprindeligt anvendes ved forhøjet blodtryk, hjertesvigt og tilstande med for høj aldosteronproduktion (hyperaldosteronisme).
TxGNN-modellen forudsiger, at det kan have effekt ved **hypotrichosis simplex i hovedbunden** (en sjælden arvelig form for hårtab),
men der er **ingen registrerede kliniske forsøg** og **ingen publikationer**, der understøtter forudsigelsen.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Hypotrichosis simplex i hovedbunden (hypotrichosis simplex of the scalp) |
| TxGNN-forudsigelsesscore | 0.9926 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 17 af 17) |
| Antal markedsføringstilladelser | 17 (gyldige: 17) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Spironolactone (uofficiel oversættelse): »Spironolacton og dets aktive metabolitter er specifikke farmakologiske antagonister af aldosteron, som primært virker gennem kompetitiv binding af receptorer på det aldosteronafhængige natrium-kalium-udvekslingssted i den distale snoede nyretubulus. Spironolacton medfører, at øgede mængder natrium og vand udskilles, mens kalium tilbageholdes.« Engelsk originaltekst: "Spironolactone and its active metabolites are specific pharmacologic antagonists of aldosterone, acting primarily through competitive binding of receptors at the aldosterone-dependent sodium-potassium exchange site in the distal convoluted renal tubule. Spironolactone causes increased amounts of sodium and water to be excreted, while potassium is retained." ([DailyMed: Aldactone (spironolactone) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0fed2822-3a03-4b64-9857-c682fcd462bc), version af 2025-11-28; hentet 2026-11-19). Ud fra almen farmakologi er spironolacton både en mineralokortikoidreceptorantagonist og en antiandrogen. Det anvendes off-label ved androgendrevet hårtab, f.eks. kvindeligt hårtab (female pattern hair loss).

Hypotrichosis simplex i hovedbunden er derimod en sjælden arvelig, ikke-androgen hårtabslidelse, forbundet med gener som CDSN, APCDD1 og RPL21. En antiandrogen mekanisme har derfor ingen klar relevans. Sammenhængen er plausibel, men ikke bevist. Den høje score (0,9926) kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

Den næstrangerede forudsigelse, **congenital hypotrichosis milia** (score 0,9904), har ingen etableret mekanistisk forbindelse. Det er en sjælden genetisk lidelse i hårsækkens udvikling, hvor anti-androgen eller mineralokortikoidreceptorblokade ikke har nogen dokumenteret rolle.

---

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er i øjeblikket ingen relateret litteratur tilgængelig.

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106702821 | Qaialdo | oral suspension | SPIRONOLACTON | Gyldig |
| 28101084681 | Spirix | tabletter | SPIRONOLACTON | Gyldig |
| 28100996278 | Spirix | tabletter | SPIRONOLACTON | Gyldig |
| 28101199184 | Spirix | tabletter | SPIRONOLACTON | Gyldig |
| 28104925811 | Spiron | tabletter | SPIRONOLACTON | Gyldig |

Tabellen viser 5 af 17 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

Dataene indeholder desuden 6 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet), som ikke er medtaget i tabellen eller i antallet ovenfor.

<!-- licenses:end -->

De humane tilladelser gælder enkeltstofprodukter til oral anvendelse (tabletter og oral suspension); antal og status står i Hurtigt overblik og i tabellen ovenfor. Tyggetabletterne Cardalis og Cepeloron er veterinærlægemidler og indgår ikke i tabellen.

<!-- review:begin dk-lic-20261124b-spironolactone-1 -->

> **Rettelse ved gennemgang (2026-11-24)**: Oprindeligt stod der: "Begge tilladelser er gyldige og gælder enkeltstofprodukter til oral anvendelse. Bemærk, at begge produkter er tyggetabletter, og at Cardalis og Cepeloron er produkter fra producenter, der er kendt for veterinære præparater. Det bør verificeres, om tilladelserne vedrører human eller veterinær anvendelse, før de bruges som grundlag for en human indikationsvurdering." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05): Listen har mange humane tilladelser med spironolacton; Cardalis og Cepeloron er veterinærlægemidler (ATC-kode Q), og Cardalis er et kombinationspræparat med benazepril. Antal og status for tilladelserne vedligeholdes af programmet i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261124b-spironolactone-1 -->

---

## Sikkerhedsovervejelser

**Kontraindikationer (fra vidensgrafen, ikke fra produktresumé):**
Vidensgrafen angiver følgende sygdomme som kontraindikationer: nyresygdom, anuri, pyouretær, pancreatitis, systemisk lupus erythematosus (inkl. pædiatrisk form), kaliummangel, diabetes mellitus, diabetisk ketoacidose, hyperurikæmi, hyperparatyroidisme, osteitis fibrosa, leverkoma, hepatisk encefalopati, neonatal gulsot, urinsyregigt, hyperkalcæmi, nefrokalcinose og forstyrrelser i fosformetabolismen.

**Lægemiddelinteraktioner:**
Der er identificeret 325 mulige interaktioner. Blandt de viste eksempler er:
- **Alvorlig (Major):** loperamid
- **Moderat:** hydrocortison, metformin, bupropion, triamcinolon, morfin, dexamethason, betamethason, bisacodyl, budesonid, canagliflozin, dapagliflozin, empagliflozin, ertugliflozin, exenatid, ricinusolie, dronabinol
- **Mindre (Minor):** doxycyclin, acetylsalicylsyre, fidaxomicin

Der foreligger ikke data om advarsler og kontraindikationer fra produktresuméet. Se det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger udelukkende på en computermodel (evidensniveau L5) uden kliniske forsøg eller publikationer. Den mekanistiske sammenhæng er svag, da hypotrichosis simplex er en ikke-androgen, genetisk betinget lidelse. Derudover er sikkerhedsdata fra produktresuméet ikke tilgængelige.

**For at komme videre kræves følgende:**
- Hentning og gennemgang af produktresuméet fra Lægemiddelstyrelsen (advarsler og kontraindikationer) som grundlag for sikkerhedsscreening
- Dokumenteret data om virkningsmekanisme (MOA), f.eks. fra DrugBank
- Verifikation af, om de danske tilladelser vedrører human eller veterinær anvendelse
- Præklinisk eller mekanistisk evidens for en rolle af mineralokortikoid- eller androgenreceptorblokade i hypotrichosis simplex
- Litteratursøgning og case-rapporter om spironolacton ved arvelige hårtabslidelser
- Vurdering af lægemiddelform og administrationsvej (oral vs. topisk) for den nye indikation

<!-- review:begin dk-lic-20261124b-spironolactone-2 -->

> **Rettelse ved gennemgang (2026-11-24)**: Oprindeligt stod der: "Verifikation af, om de to danske tilladelser vedrører" Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05): Antallet er fjernet fra opgaven; der er flere end to danske tilladelser. Antal og status for tilladelserne vedligeholdes af programmet i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261124b-spironolactone-2 -->

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Aldactone (spironolactone) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0fed2822-3a03-4b64-9857-c682fcd462bc) |
| 2026-11-24 | Begge tilladelser er gyldige og gælder enkeltstofprodukter til oral anvendelse. Bemærk, at begge produkter er tyggetabletter, og at Cardalis og Cepeloron er produkter fra producenter, der er kendt for veterinære præparater. Det bør verificeres, om tilladelserne vedrører human eller veterinær anvendelse, før de bruges som grundlag for en human indikationsvurdering. | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-11-24 | Verifikation af, om de to danske tilladelser vedrører | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

