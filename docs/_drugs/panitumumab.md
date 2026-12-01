---
layout: default
title: Panitumumab
parent: Kun modelforudsigelse (L5)
nav_order: 628
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Panitumumab: forudsagt ny indikation Lægemiddelinduceret osteoporose (evidensniveau L5). Oprindelig indikation: Metastatisk kræft i tyktarmen"
monitor_inn: "Panitumumab"
predicted_indications: ["drug-induced osteoporosis", "severe nonproliferative diabetic retinopathy"]
---

# Panitumumab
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

## Panitumumab: Fra metastatisk tyktarmskræft til lægemiddelinduceret osteoporose
{: .text-alpha }

## Opsummering i én sætning

Panitumumab er et monoklonalt antistof mod EGFR, som oprindeligt anvendes til behandling af metastatisk kræft i tyktarmen.
TxGNN-modellen forudsiger, at det kan have effekt ved **lægemiddelinduceret osteoporose**,
men der er **0 kliniske forsøg** og **0 publikationer**, der understøtter denne forudsigelse. Den er udelukkende beregningsbaseret.

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Metastatisk kræft i tyktarmen (fra videnbasen; godkendt indikationstekst for det danske produkt er ikke tilgængelig i de indsamlede data) |
| Forudsagt ny indikation | Lægemiddelinduceret osteoporose |
| TxGNN-forudsigelsesscore | 0,9913 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

## Hvorfor kan forudsigelsen være rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Panitumumab (uofficiel oversættelse): »EGFR er et transmembrant glykoprotein, der tilhører en underfamilie af type I-receptortyrosinkinaser, som omfatter EGFR, HER2, HER3 og HER4. EGFR udtrykkes konstitutivt i normalt epitelvæv, herunder huden og hårfolliklerne. […] Panitumumab bindes specifikt til EGFR på både normale celler og tumorceller og hæmmer kompetitivt bindingen af ligander til EGFR.« Engelsk originaltekst: "The EGFR is a transmembrane glycoprotein that is a member of a subfamily of type I receptor tyrosine kinases, including EGFR, HER2, HER3, and HER4. EGFR is constitutively expressed in normal epithelial tissues, including the skin and hair follicle. […] Panitumumab binds specifically to EGFR on both normal and tumor cells, and competitively inhibits the binding of ligands for EGFR." ([DailyMed: Vectibix (panitumumab) prescribing information, Amgen, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e0fa4bca-f245-4d92-ae29-b0c630a315c2), version af 2026-06-23; hentet 2026-11-19). Panitumumab er kendt som et fuldt humant monoklonalt antistof, der blokerer den epidermale vækstfaktorreceptor (EGFR). Dets effekt ved metastatisk tyktarmskræft er etableret.

EGFR-signalering spiller en rolle i osteoblastdifferentiering og knogleomsætning, så EGFR-blokade kan i princippet påvirke knoglemetabolismen. Retningen er dog tvivlsom: EGFR-hæmning vil sandsynligvis snarere hæmme knogledannelsen end beskytte mod osteoporose. Anti-EGFR-behandling er desuden forbundet med hypomagnesæmi og hypokalcæmi, som kan påvirke knoglerne negativt.

Den høje score (0,9913) er en ren modelberegning uden klinisk eller litterær støtte. Mekanismen bør derfor betragtes som spekulativ.

Modellen forudsiger også andre indikationer med lignende høje scorer, alle på evidensniveau L5 og uden forsøg eller litteratur:

| Forudsagt indikation | Score | Vurdering af mekanistisk sammenhæng |
|------|------|------|
| Svær non-proliferativ diabetisk retinopati | 0,9905 | Kun indirekte (EGFR–VEGF-krydstale). Stort IgG2-antistof ville kræve intravitreal administration; ingen okulære sikkerhedsdata; etablerede anti-VEGF-behandlinger findes |

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

## Evidens fra litteraturen

Der er i øjeblikket ingen relevant litteratur tilgængelig.

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28103945506 | Vectibix | koncentrat til infusionsvæske, opløsning | Panitumumab | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

## Cytotoksicitet

| Punkt | Indhold |
|------|------|
| Cytotoksicitetsklassifikation | Målrettet behandling (monoklonalt anti-EGFR-antistof), ikke konventionelt cytotoksisk |
| Myelosuppressionsrisiko | Se produktresuméet (SmPC) for advarsler og forsigtighedsregler |
| Emetogenicitetsklassifikation | Se produktresuméet (SmPC) for advarsler og forsigtighedsregler |
| Monitoreringspunkter | Se produktresuméet (SmPC); anti-EGFR-behandling er kendt for at kunne give hypomagnesæmi og hypokalcæmi, så elektrolytter er relevante at følge |
| Beskyttelse ved håndtering | Følg lokale retningslinjer for håndtering af antineoplastiske lægemidler |

## Sikkerhedsovervejelser

Data om advarsler og kontraindikationer fra produktresuméet er ikke tilgængelige i de indsamlede data. Se det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

**Lægemiddelinteraktioner** (27 registrerede i alt; et udvalg er vist):

- **Alvorlige (Major)**: amiodaron, arsentrioxid, bevacizumab, dofetilid, dronedaron, droperidol, aminolevulinsyre, irinotecan (herunder liposomal), levacetylmethadol
- **Moderate**: protonpumpehæmmere (rabeprazol, omeprazol, dexlansoprazol, esomeprazol, lansoprazol, pantoprazol), methoxsalen, topikal aminolevulinsyre, disopyramid, idelalisib

Ved eventuel anvendelse bør især kombinationer med QT-forlængende lægemidler og med bevacizumab og irinotecan vurderes nøje.

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende beregningsbaseret (evidensniveau L5) uden kliniske forsøg eller publikationer. Den mekanistiske retning er tvivlsom, da EGFR-blokade snarere kan skade end beskytte knoglerne, og den kendte toksicitetsprofil passer dårligt til en kronisk, ikke-malign tilstand.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA) og en grundig mekanistisk gennemgang af EGFR-hæmning og knoglemetabolisme
- Prækliniske data, der understøtter en gavnlig effekt på knogler
- Produktresuméets advarsler og kontraindikationer (blokerende datamangel for sikkerhedsscreening)
- Afklaring af administrationsvej og risk-benefit i forhold til eksisterende behandlinger
- Systematisk litteratur- og forsøgssøgning for den forudsagte indikation

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Vectibix (panitumumab) prescribing information, Amgen, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e0fa4bca-f245-4d92-ae29-b0c630a315c2) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

