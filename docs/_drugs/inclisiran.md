---
layout: default
title: Inclisiran
parent: Kun modelforudsigelse (L5)
nav_order: 434
evidence_level: L5
indication_count: 9
monitor_inn: "Inclisiran"
predicted_indications: ["potassium deficiency disease", "esophageal disease", "atypical coarctation of aorta", "migraine disorder", "non-syndromic esophageal malformation", "migraine with brainstem aura", "aortic malformation", "esophageal ulcer", "Raynaud disease"]
last_modified_at: 2026-11-24
description: "Inclisiran: forudsagt ny indikation Kaliummangelsygdom (evidensniveau L5). Oprindelig indikation: Ikke angivet i de indsamlede data"
---

# Inclisiran
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **9** stk.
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

## Inclisiran: Fra hæmning af PCSK9 til kaliummangelsygdom
{: .text-alpha }

## Kort resumé

Inclisiran er et siRNA-lægemiddel, der hæmmer PCSK9 i leveren. Den oprindelige godkendte anvendelse fremgår ikke af de indsamlede data for den danske markedsføringstilladelse. TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **kaliummangelsygdom**, men der er **ingen kliniske studier** og **ingen publikationer**, der direkte undersøger denne sygdom.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de indsamlede data |
| Forudsagt ny indikation | Kaliummangelsygdom |
| TxGNN-forudsigelsesscore | 0,9993 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Inclisiran (uofficiel oversættelse): »Inclisiran er en dobbeltstrenget small interfering ribonukleinsyre (siRNA), konjugeret på sense-strengen med triantennær N-acetylgalactosamin (GalNAc) for at fremme optagelse i hepatocytter. I hepatocytter udnytter inclisiran RNA-interferensmekanismen og styrer katalytisk nedbrydning af mRNA for PCSK9.« Engelsk originaltekst: "Inclisiran is a double-stranded small interfering ribonucleic acid (siRNA), conjugated on the sense strand with triantennary N-Acetylgalactosamine (GalNAc) to facilitate uptake by hepatocytes. In hepatocytes, inclisiran utilizes the RNA interference mechanism and directs catalytic breakdown of mRNA for PCSK9." ([DailyMed: Leqvio (inclisiran) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fc0afca-4513-4c35-b594-6544aee29a44), version af 2026-08-19; hentet 2026-11-19). Det er dog kendt, at inclisiran er et siRNA, som dæmper PCSK9 i leveren. Det øger genbrugen af LDL-receptorer og sænker LDL-kolesterol.

PCSK9 har ingen kendt rolle i kaliumhomeostase. Der kan derfor ikke identificeres en plausibel mekanistisk sammenhæng mellem lægemidlets virkning og kaliummangel. Den høje score er en beregningsmæssig forudsigelse uden støtte fra kliniske data eller litteratur. Forudsigelsen bør derfor betragtes som hypotesegenererende og ikke som et holdepunkt for klinisk anvendelse.

---

## Klinisk evidens

Der er for øjeblikket ingen relaterede kliniske studier registreret for kaliummangelsygdom.

---

## Litteraturevidens

Der foreligger for øjeblikket ingen relateret litteratur.

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106393820 | Leqvio | injektionsvæske, opløsning i fyldt injektionssprøjte | Inclisiran | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

<!-- review:begin dk-lic-20261201s-inclisiran-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Der er i alt 1 gyldig markedsføringstilladelse for et enkeltstofpræparat." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-inclisiran-1 -->

---

## Sikkerhedsovervejelser

Der henvises til det godkendte produktresumé (SmPC) for sikkerhedsoplysninger. Der blev ikke fundet registrerede lægemiddelinteraktioner i de indsamlede data.

---

## Øvrige forudsagte indikationer

Modellen har også forudsagt otte andre sygdomme. Ingen af dem har direkte klinisk støtte, og alle er vurderet som Hold.

| Forudsagt sygdom | Score | Evidensniveau | Vurdering |
|------|------|------|------|
| Esofagussygdom | 0,9987 | L5 | Ingen kendt mekanistisk forbindelse; kun forudsigelse |
| Atypisk coarctatio aortae | 0,9986 | L5 | Medfødt strukturel afvigelse; LDL-sænkning forventes ikke at påvirke den |
| Migrænesygdom | 0,9983 | L5 | Ingen etableret mekanisme |
| Ikke-syndromisk esofagusmalformation | 0,9983 | L5 | Medfødt misdannelse; ingen plausibel respons |
| Migræne med hjernestammeaura | 0,9978 | L5 | Ingen mekanistisk begrundelse |
| Aortamalformation | 0,9976 | L5 | To fase 3-studier er knyttet til termen, men de ser ud til at omhandle børn med familiær hyperkolesterolæmi (NCT06597019, NCT06597006) og ikke aortamalformation. Sandsynligvis en kortlægningsartefakt, som bør verificeres på ClinicalTrials.gov |
| Esofagusulcus | 0,9973 | L5 | Slimhindeskade er ikke koblet til PCSK9 |
| Raynauds sygdom | 0,9973 | L5 | Kun spekulativ forbindelse |

Bemærk: Den automatiske evidensvurdering angav L4 for aortamalformation. Da ingen af de citerede studier direkte undersøger sygdommen, er niveauet her korrigeret til L5.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Der er ingen kliniske studier eller publikationer, som direkte undersøger inclisiran ved kaliummangelsygdom, og der er ingen kendt mekanistisk sammenhæng. Forudsigelsen hviler alene på modellens beregnede score.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA) fra DrugBank
- Godkendt indikationstekst og sikkerhedsoplysninger (advarsler og kontraindikationer) fra produktresuméet hos Lægemiddelstyrelsen
- Mekanistiske eller præklinske data, der kan understøtte en forbindelse mellem PCSK9-hæmning og kaliumhomeostase
- Verifikation af, hvilke tilstande de to pædiatriske studier faktisk omfatter

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Leqvio (inclisiran) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fc0afca-4513-4c35-b594-6544aee29a44) |
| 2026-12-01 | „i alt 1 gyldig tilladelse“ → fjernet | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

