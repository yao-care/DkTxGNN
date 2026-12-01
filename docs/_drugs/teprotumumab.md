---
layout: default
title: Teprotumumab
parent: Kun modelforudsigelse (L5)
nav_order: 809
evidence_level: L5
indication_count: 10
monitor_inn: "Teprotumumab"
predicted_indications: ["monosomy X", "esophageal varices without bleeding", "esophageal varices with bleeding", "mixed gonadal dysgenesis", "mitochondrial oxidative phosphorylation disorder due to nuclear DNA anomalies", "Turner syndrome due to structural X chromosome anomalies", "mosaic monosomy X", "sex chromosome disorder of sex development", "varicose disease", "X chromosome number anomaly"]
last_modified_at: 2026-11-24
description: "Teprotumumab: forudsagt ny indikation Monosomi X (evidensniveau L5). Oprindelig indikation: Endokrin eksoftalmus"
---

# Teprotumumab
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **10** stk.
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

## Teprotumumab: Fra endokrin eksoftalmus til monosomi X
{: .text-alpha }

## Resumé

Teprotumumab er et antistof, der hæmmer IGF-1-receptoren, og som i videnskabsgrafen (PrimeKG) er registreret med endokrin eksoftalmus som oprindeligt anvendelsesområde.
TxGNN-modellen forudsiger, at det kan have effekt ved **monosomi X** (Turners syndrom).
Der er i de sammenstillede data **ingen kliniske forsøg og ingen publikationer**, der direkte undersøger denne sygdom, så forudsigelsen er rent beregningsbaseret.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindeligt anvendelsesområde | Endokrin eksoftalmus (relation registreret i videnskabsgrafen; godkendelsesteksten i den danske registrering er tom) |
| Forudsagt ny indikation | Monosomi X |
| TxGNN-forudsigelsesscore | 0,9979 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Teprotumumab (uofficiel oversættelse): »Virkningsmekanismen for teprotumumab-trbw hos patienter med thyroidea-associeret øjensygdom er ikke fuldt karakteriseret. Teprotumumab-trbw binder til IGF-1R og blokerer dets aktivering og signalering.« Engelsk originaltekst: "Teprotumumab-trbw's mechanism of action in patients with Thyroid Eye Disease has not been fully characterized. Teprotumumab-trbw binds to IGF-1R and blocks its activation and signaling." ([DailyMed: Tepezza (teprotumumab) prescribing information, Horizon Therapeutics USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3e6c54a1-cefd-4a5b-a855-ab9f268b6cce), version af 2026-09-28; hentet 2026-11-19). Teprotumumab er kendt som et monoklonalt antistof, der blokerer IGF-1-receptoren (IGF-1R).

Monosomi X er kendetegnet ved væksthæmning og gonadal dysgenesi, og GH/IGF-1-aksen spiller en rolle i behandlingen. Men hæmning af IGF-1R forventes at modvirke vækst snarere end at understøtte den, så sammenhængen er spekulativ og muligvis uhensigtsmæssig, især hos børn. Den høje score afspejler en netværksbaseret association og ikke dokumenteret klinisk gavn.

Modellen forudsiger også andre tilstande med lignende lav evidens, bl.a. mosaik-monosomi X, Turners syndrom pga. strukturelle X-kromosomanomalier, blandet gonadal dysgenesi, øsofagusvaricer med og uden blødning, åreknuder og mitokondrielle lidelser. For ingen af dem foreligger forsøg eller litteratur.

---

## Klinisk evidens

Der er for øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er for øjeblikket ingen relateret litteratur tilgængelig.

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28107168224 | TEPEZZA | pulver til koncentrat til infusionsvæske, opløsning | Teprotumumab | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

**Lægemiddelinteraktioner:** Der er identificeret 45 interaktioner, og de 20 vist i data er alle af moderat sværhedsgrad. De drejer sig om antidiabetika, bl.a. metformin, pioglitazon, glimepirid, glipizid, glibenclamid, humant insulin, semaglutid, dulaglutid, exenatid, albiglutid, acarbose, alogliptin, linagliptin, saxagliptin, canagliflozin, dapagliflozin, empagliflozin og ertugliflozin. Blodsukkeret bør derfor følges tæt ved samtidig brug.

For øvrig sikkerhedsinformation (advarsler og kontraindikationer) henvises til det godkendte produktresumé (SmPC).

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger udelukkende på netværksassociation uden kliniske forsøg eller publikationer, der direkte omhandler monosomi X, og hæmning af IGF-1R kan teoretisk være skadelig for vækst. Evidensniveauet er derfor L5.

**For at gå videre kræves følgende:**
- Data om virkningsmekanisme (MOA) og en vurdering af, om IGF-1R-hæmning er forenelig med væksten ved Turners syndrom
- Præklinisk eller mekanistisk evidens, der direkte vedrører monosomi X
- Sikkerhedsdata fra produktresumé (advarsler og kontraindikationer), herunder særligt for børn
- Godkendt indikationstekst for den danske tilladelse

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Tepezza (teprotumumab) prescribing information, Horizon Therapeutics USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3e6c54a1-cefd-4a5b-a855-ab9f268b6cce) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

