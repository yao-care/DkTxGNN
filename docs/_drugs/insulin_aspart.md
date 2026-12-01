---
layout: default
title: Insulin Aspart
parent: Kun modelforudsigelse (L5)
nav_order: 438
evidence_level: L5
indication_count: 8
monitor_inn: "INSULIN ASPART"
predicted_indications: ["autoimmune oophoritis", "opsismodysplasia", "thiamine-responsive dysfunction syndrome", "focal stiff limb syndrome", "classic stiff person syndrome", "pancreatic agenesis", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy"]
last_modified_at: 2026-11-24
description: "Insulin Aspart: forudsagt ny indikation Autoimmun oophoritis (evidensniveau L5). Oprindelig indikation: Diabetes mellitus og diabetisk ketoacidose"
---

# Insulin Aspart
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **8** stk.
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

## Insulin aspart: Fra diabetes mellitus til autoimmun oophoritis
{: .text-alpha }

## Resumé i én sætning

Insulin aspart er en hurtigtvirkende insulinanalog. TxGNN-modellen (deep learning) forudsiger, at den kan have effekt ved **autoimmun oophoritis**, men der er **ingen kliniske forsøg og ingen publikationer** for denne sygdom. Forudsigelsen er derfor udelukkende modelbaseret og kan afspejle ligheder, modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Diabetes mellitus og diabetisk ketoacidose (relation registreret i videngrafen; godkendelsesteksten i de lokale data er tom) |
| Forudsagt ny indikation | Autoimmun oophoritis |
| TxGNN-forudsigelsesscore | 0,9992 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Hold |

## Hvorfor er forudsigelsen rimelig?

Der foreligger på nuværende tidspunkt ingen detaljerede data om virkningsmekanismen i de data, der er sammenstillet til rapporten. Insulin aspart er generelt en hurtigtvirkende insulinanalog, der virker via insulinreceptoren og sænker blodsukkeret.

Der er ikke noget klart mekanistisk link til autoimmun oophoritis, som skyldes autoimmun destruktion af ovarievæv. Scoren stammer fra TxGNN-modellen (deep learning) og afspejler sandsynligvis blot ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Forudsigelsen bør derfor ikke tolkes som et terapeutisk signal.

## Kliniske forsøg

Der er på nuværende tidspunkt ingen relaterede kliniske forsøg registreret.

## Litteratur

Der er på nuværende tidspunkt ingen relateret litteratur for autoimmun oophoritis.

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28107026923 | Dazparda | injektionsvæske, opløsning i fyldt pen | Insulin aspart | Gyldig |
| 28105905817 | Fiasp | injektionsvæske, opløsning, hætteglas | Insulin aspart | Gyldig |
| 28105710915 | Fiasp FlexTouch | injektionsvæske, opløsning i fyldt pen | Insulin aspart | Gyldig |
| 28105905717 | Fiasp Penfill | injektionsvæske, opløsning i cylinderampul | Insulin aspart | Gyldig |
| 28106526120 | Fiasp PumpCart | injektionsvæske, opløsning i cylinderampul | Insulin aspart | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

<!-- licenses:end -->

Tilladelserne gælder præparater med insulin aspart (antal og status: se Hurtigt overblik og tabellen ovenfor).

<!-- review:begin dk-lic-20261201p-insulin_aspart-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Tilladelsen er national, gyldig og omfatter et enkeltstofprodukt." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201p-insulin_aspart-1 -->

## Sikkerhedsovervejelser

Der henvises til det godkendte produktresumé (SmPC) for sikkerhedsoplysninger. Der blev ikke fundet registrerede lægemiddelinteraktioner i de sammenstillede data.

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er alene baseret på en grafmodel uden kliniske forsøg, publikationer eller et plausibelt mekanistisk link. Evidensniveauet er L5.

**For at komme videre kræves følgende:**
- Publikationer eller prækliniske data, der direkte undersøger insulin aspart ved autoimmun oophoritis
- Data om virkningsmekanisme
- Produktresuméets advarsler og kontraindikationer fra Lægemiddelstyrelsen (mangler i de nuværende data)

## Øvrige forudsagte indikationer (til orientering)

Alle nedenstående er L5 med anbefalingen Hold, bortset fra pancreatisk agenesi.

| Sygdom | Score | Evidensniveau | Bemærkning |
|------|------|------|------|
| Opsismodysplasi | 0,9959 | L5 | Teoretisk forbindelse via INPPL1/insulinsignalering; ingen evidens for effekt |
| Thiaminresponsivt dysfunktionssyndrom | 0,9957 | L5 | Diabetes er en del af syndromet; insulin ville kun behandle den glykæmiske komponent |
| Fokalt stiff limb-syndrom | 0,9951 | L5 | Komorbiditet via autoimmunitet, ikke en behandlingsmekanisme |
| Klassisk stiff person-syndrom | 0,9951 | L5 | Komorbiditet via anti-GAD65-autoimmunitet |
| Pancreatisk agenesi | 0,9944 | L5* | Insulin er rationel substitution ved insulinmangel, men de to angivne publikationer (en case-serie om insulin-autoimmunt syndrom og en generel oversigt om insulinbehandling ved type 2-diabetes) omhandler ikke sygdommen direkte |
| Lægemiddelinduceret lokaliseret lipodystrofi | 0,9935 | L5 | Insulininjektioner er en kendt årsag, ikke en behandling |
| Centrifugal lipodystrofi | 0,9932 | L5 | Ingen påvist mekanisme eller evidens |

\* Datagrundlaget angiver L4 for pancreatisk agenesi, men da ingen af de citerede studier direkte undersøger sygdommen, er evidensniveauet her korrigeret til L5.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „Tilladelsen er national og gyldig“ → præparater med insulin aspart; antal og status i overblik og tabel | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

