---
layout: default
title: Regorafenib
parent: Høj evidens (L1-L2)
nav_order: 708
evidence_level: L2
indication_count: 8
monitor_inn: "Regorafenib"
predicted_indications: ["liposarcoma", "ovarian myxoid liposarcoma", "clear cell renal carcinoma", "renal cell carcinoma associated with Xp11.2 translocations/TFE3 gene fusions", "unclassified renal cell carcinoma", "renal cell carcinoma associated with neuroblastoma", "childhood kidney cell carcinoma", "vulva sarcoma"]
last_modified_at: 2026-11-24
description: "Regorafenib: forudsagt ny indikation Liposarkom (evidensniveau L2). Oprindelig indikation: Relationer registreret i vidensgrafen: metastaserende tyktarmskræft…"
---

# Regorafenib
{: .fs-9 }

Evidensniveau: **L2** | Forudsagte indikationer: **8** stk.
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

## Regorafenib: Fra kolorektal cancer og leverkræft til liposarkom
{: .text-alpha }

## Resumé i én sætning

Regorafenib er en oral multikinasehæmmer, der er knyttet til metastaserende tyktarmskræft, leverkræft og gastrointestinal stromatumor (GIST). TxGNN-modellen (deep learning) forudsiger, at lægemidlet kan have effekt ved **liposarkom**. Der er **1 klinisk forsøg** og **9 publikationer** i det indsamlede materiale, men det mest direkte randomiserede forsøg i liposarkom **understøtter ikke** rutinemæssig brug.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Relationer registreret i vidensgrafen: metastaserende tyktarmskræft, hepatocellulært karcinom, leverkræft og GIST. Den danske tilladelse indeholder ingen indikationstekst, så der er ikke dokumenteret godkendte indikationer fra lokal produktinformation. |
| Forudsagt ny indikation | Liposarkom |
| TxGNN-forudsigelsesscore | 0,9976 |
| Evidensniveau | L2 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

<!-- review:begin dk-lic-20261201r-regorafenib-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Antal godkendelser / 1 national markedsføringstilladelse" Rækken var en ekstra, modelskrevet række med et fast antal, som ikke følger Lægemiddelstyrelsens ugentlige data; den er fjernet (gennemgang 2026-12-01). Aktuelle antal og status vedligeholdes af programmet i rækkerne »Markedsstatus i Danmark« og »Antal markedsføringstilladelser« i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201r-regorafenib-1 -->

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Regorafenib (uofficiel oversættelse): »Regorafenib er en småmolekylær hæmmer af adskillige membranbundne og intracellulære kinaser, der er involveret i normale cellulære funktioner og i patologiske processer såsom onkogenese, tumorangiogenese, metastasering og tumorimmunitet. I biokemiske eller cellulære in vitro-assays hæmmede regorafenib eller dets vigtigste humane aktive metabolitter M-2 og M-5 aktiviteten af RET, VEGFR1, VEGFR2, VEGFR3, KIT, PDGFR-alfa, PDGFR-beta, FGFR1, FGFR2, TIE2, DDR2, TrkA, Eph2A, RAF-1, BRAF, BRAF V600E, SAPK2, PTK5, Abl og CSF1R ved koncentrationer af regorafenib, der er opnået klinisk.« Engelsk originaltekst: "Regorafenib is a small molecule inhibitor of multiple membrane-bound and intracellular kinases involved in normal cellular functions and in pathologic processes such as oncogenesis, tumor angiogenesis, metastasis and tumor immunity. In in vitro biochemical or cellular assays, regorafenib or its major human active metabolites M-2 and M-5 inhibited the activity of RET, VEGFR1, VEGFR2, VEGFR3, KIT, PDGFR-alpha, PDGFR-beta, FGFR1, FGFR2, TIE2, DDR2, TrkA, Eph2A, RAF-1, BRAF, BRAF V600E, SAPK2, PTK5, Abl and CSF1R at concentrations of regorafenib that have been achieved clinically." ([DailyMed: Stivarga (regorafenib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=824f19c9-0546-4a8a-8d8f-c4055c04f7c7), version af 2026-02-09; hentet 2026-11-19). Ifølge de medfølgende oversigtsartikler er regorafenib en oral multikinasehæmmer, der rammer angiogene (VEGFR1-3, TIE2), stromale (PDGFR-β, FGFR) og onkogene kinaser (KIT, RET, RAF). Disse signalveje bidrager til tumorvækst og karnydannelse i bløddelssarkomer, hvilket giver et plausibelt mekanistisk grundlag.

Forudsigelsen og scoren stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

Det kliniske billede er dog blandet. Det placebokontrollerede fase 2-forsøg REGOSARC viste effekt ved non-adipocytære sarkomer (leiomyosarkom, synovialt sarkom m.fl.), men **ikke ved liposarkom**. Liposarkomkohorten i SARC024 bekræftede dette og "understøtter ikke rutinemæssig brug af regorafenib" i denne population.

---

## Klinisk evidens

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedfund |
|---------|------|------|------|---------|
| [NCT02048371](https://clinicaltrials.gov/study/NCT02048371) | Fase 2 | Afsluttet | 131 | SARC024: protokol for oral regorafenib ved udvalgte sarkomsubtyper, herunder liposarkom |

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [32701199](https://pubmed.ncbi.nlm.nih.gov/32701199/) | 2020 | RCT (fase 2) | The Oncologist | SARC024, liposarkomkohorte: regorafenib versus placebo understøtter ikke rutinemæssig brug |
| [27751846](https://pubmed.ncbi.nlm.nih.gov/27751846/) | 2016 | RCT (fase 2) | The Lancet Oncology | REGOSARC: sikkerhed og effekt ved avanceret bløddelssarkom efter antracyklin |
| [29902612](https://pubmed.ncbi.nlm.nih.gov/29902612/) | 2018 | RCT (opdateret analyse) | European Journal of Cancer | Effekt ved non-adipocytært sarkom, men ikke ved liposarkom; analyse efter cross-over |
| [28295221](https://pubmed.ncbi.nlm.nih.gov/28295221/) | 2017 | Post hoc-analyse af RCT | Cancer | Q-TWiST-analyse af REGOSARC-forsøget |
| [29931504](https://pubmed.ncbi.nlm.nih.gov/29931504/) | 2018 | Oversigtsartikel | Targeted Oncology | Regorafenibs voksende rolle ved sarkom |
| [40975452](https://pubmed.ncbi.nlm.nih.gov/40975452/) | 2025 | Oversigtsartikel | Critical Reviews in Oncology/Hematology | Vedligeholdelsesbehandling efter førstelinjebehandling af avanceret bløddelssarkom |
| [25884155](https://pubmed.ncbi.nlm.nih.gov/25884155/) | 2015 | Forsøgsprotokol | BMC Cancer | Protokol for REGOSARC |
| [33290314](https://pubmed.ncbi.nlm.nih.gov/33290314/) | 2021 | Retrospektiv undersøgelse (andet lægemiddel) | Anti-Cancer Drugs | Anlotinib ved liposarkom (ikke regorafenib) |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28105112512 | Stivarga | filmovertrukne tabletter | Regorafenib | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

---

## Cytotoksicitet

| Punkt | Indhold |
|------|------|
| Klassifikation | Målrettet behandling (multikinasehæmmer) |
| Risiko for knoglemarvssuppression | Se produktresuméet (SmPC) |
| Emetogenicitet | Se produktresuméet (SmPC) |
| Monitoreringspunkter | Se produktresuméet (SmPC); litteraturen nævner bl.a. leverpåvirkning, hånd-fod-hudreaktion og proteinuri som kendte bivirkninger af stoffet og klassen |
| Håndteringsbeskyttelse | Se produktresuméet (SmPC) |

---

## Sikkerhedsmæssige overvejelser

Der foreligger ingen advarsler eller kontraindikationer fra produktinformationen. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

**Lægemiddelinteraktioner** (100 interaktioner registreret; et udvalg vises):
- **Alvorlige (Major):** acetylsalicylsyre, deferasirox, ibritumomab tiuxetan, tositumomab, abciximab, alteplase, antithrombin III og apixaban. Flere af dem er knyttet til blødnings- eller antikoagulationsrisiko.
- **Moderate:** dexamethason, clarithromycin, naltrexon, rosuvastatin, cobicistat, fenfluramin, dexfenfluramin og sibutramin.
- **Lette (Minor):** dapagliflozin, naloxegol og prucalopride.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Modelscoren er meget høj, og der findes et afsluttet fase 2-forsøg (SARC024). Men det randomiserede fase 2-forsøg i liposarkom (SARC024) og REGOSARC viste ingen effekt i netop liposarkom, og forfatterne fraråder rutinemæssig brug. Evidensen peger derfor mod manglende gavn, ikke mod støtte.

**For at komme videre kræves:**
- Data for virkningsmekanismen (MOA) fra DrugBank.
- Produktresuméet (SmPC) fra Lægemiddelstyrelsen med advarsler og kontraindikationer samt godkendte indikationer.
- Nye forsøg, f.eks. kombinationsbehandlinger eller biomarkørbaseret udvælgelse, før en egentlig repurposing-vurdering er mulig.
- Bemærk, at flere andre forudsigelser (f.eks. klarcellet nyrecellekarcinom) har mere støtte i form af fase 2-data og kan være mere lovende at undersøge nærmere.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Stivarga (regorafenib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=824f19c9-0546-4a8a-8d8f-c4055c04f7c7) |
| 2026-12-01 | Ekstra række „Antal godkendelser: 1 national markedsføringstilladelse“ i Hurtigt overblik fjernet (antal vedligeholdes af programmet) | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

