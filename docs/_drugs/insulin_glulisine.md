---
layout: default
title: Insulin Glulisine
parent: Kun modelforudsigelse (L5)
nav_order: 442
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Insulin Glulisine: forudsagt ny indikation thiamine-responsive dysfunction syndrome (evidensniveau L5). Oprindelig indikation: Diabetes mellitus og diabetisk ketoacidose (der er ikke angivet indik…"
monitor_inn: "insulin glulisine"
predicted_indications: ["thiamine-responsive dysfunction syndrome", "opsismodysplasia", "classic stiff person syndrome", "focal stiff limb syndrome", "autoimmune oophoritis", "pancreatic agenesis", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy"]
---

# Insulin Glulisine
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

## Insulin glulisin: Fra diabetes mellitus til thiamine-responsive dysfunction syndrome
{: .text-alpha }

## Resumé i én sætning

Insulin glulisin er et hurtigtvirkende insulinanalog, som oprindeligt anvendes til behandling af diabetes mellitus og diabetisk ketoacidose.
TxGNN-modellen forudsiger, at det er virksomt ved **type 1-diabetes mellitus**,
og der er i de data, der er indsamlet til denne rapport, **30 kliniske forsøg** og **20 publikationer**, som understøtter denne retning.
Bemærk, at type 1-diabetes reelt er en kerneindikation for lægemidlet, så der er tale om en indikation inden for det kendte anvendelsesområde og ikke om egentlig omplacering.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Diabetes mellitus og diabetisk ketoacidose (der er ikke angivet indikationstekst i de danske markedsføringstilladelser) |
| Forudsagt ny indikation | Type 1-diabetes mellitus |
| TxGNN-forudsigelsesscore | 0,9947 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 3 af 3) |
| Antal markedsføringstilladelser | 3 (gyldige: 3) |
| Anbefalet beslutning | Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger) |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Insulin Glulisine (uofficiel oversættelse): »Regulering af glucosemetabolismen er den primære aktivitet for insuliner og insulinanaloger, herunder insulin glulisin. Insuliner sænker blodglucose ved at stimulere perifer glucoseoptagelse i skeletmuskulatur og fedtvæv og ved at hæmme leverens glucoseproduktion.« Engelsk originaltekst: "Regulation of glucose metabolism is the primary activity of insulins and insulin analogs, including insulin glulisine. Insulins lower blood glucose by stimulating peripheral glucose uptake by skeletal muscle and fat, and by inhibiting hepatic glucose production." ([DailyMed: Apidra (insulin glulisine) prescribing information, sanofi-aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e7af6a7a-8046-4fb4-9979-4ec4230b23aa), version af 2025-11-25; hentet 2026-11-19). Ud fra den kendte farmakologi er insulin glulisin et hurtigtvirkende humant insulinanalog, der binder til insulinreceptoren og sænker blodsukkeret. Det har hurtigere indtræden og kortere varighed end almindeligt humant insulin og bruges som måltidsinsulin.

Type 1-diabetes er kendetegnet ved absolut insulinmangel, og insulinerstatning er hjørnestenen i behandlingen. Den meget høje score fra TxGNN er derfor i overensstemmelse med lægemidlets kendte farmakologi og godkendte anvendelse. Der er som nævnt ikke tale om en ny anvendelse, men en bekræftelse af en eksisterende.

Blandt de øvrige forudsigelser fra modellen er der ingen med klinisk evidens. Flere af dem afspejler sandsynligvis komorbiditet (f.eks. stiff person-syndrom og autoimmun oophoritis) eller bivirkningssignaler (lokaliseret lipodystrofi ved injektionssteder) og ikke en terapeutisk mekanisme. Pancreasagenesi har rationel baggrund i insulinerstatning, men er symptomatisk behandling og ikke en ny indikation.

---

## Evidens fra kliniske forsøg

Tabellen viser et udvalg af de mest relevante forsøg (op til 10). Der er ikke angivet EudraCT-numre i de tilgængelige data.

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedresultater |
|---------|------|------|------|---------|
| [NCT00115570](https://clinicaltrials.gov/study/NCT00115570) | Fase 3 | Afsluttet | 572 | Insulin glulisin sammenlignet med insulin lispro hos børn og unge med type 1-diabetes (26 uger) |
| [NCT00290979](https://clinicaltrials.gov/study/NCT00290979) | Fase 3 | Afsluttet | 250 | Non-inferioritetsforsøg mod insulin lispro ved type 1-diabetes (28 uger), med HbA1c som endepunkt |
| [NCT00397553](https://clinicaltrials.gov/study/NCT00397553) | Fase 3 | Afsluttet | 104 | Åbent, ikke-randomiseret forsøg med effekt og sikkerhed sammen med insulin glargin |
| [NCT00046150](https://clinicaltrials.gov/study/NCT00046150) | Fase 3 | Afsluttet | 59 | Sikkerhed ved insulinpumpe (CSII) sammenlignet med insulin aspart |
| [NCT00467376](https://clinicaltrials.gov/study/NCT00467376) | Fase 3 | Afsluttet | 485 | Sammenligning med insulin lispro ved type 1- og type 2-diabetes sammen med insulin glargin (12 uger) |
| [NCT07070752](https://clinicaltrials.gov/study/NCT07070752) | Fase 3 | Afsluttet | 224 | Immunogenicitet af biosimilær (GP40321) sammenlignet med Apidra SoloStar |
| [NCT00607087](https://clinicaltrials.gov/study/NCT00607087) | Fase 4 | Afsluttet | 289 | Insulin glulisin sammenlignet med aspart og lispro i insulinpumpe (uforklaret hyperglykæmi, okklusion af infusionssæt) |
| [NCT01204593](https://clinicaltrials.gov/study/NCT01204593) | Fase 4 | Afsluttet | 206 | Basal-bolusbehandling (glargin + glulisin) ved ukontrolleret type 1-diabetes; ændring i HbA1c |
| [NCT01202474](https://clinicaltrials.gov/study/NCT01202474) | Fase 4 | Afsluttet | 100 | Apidra sammen med Lantus hos børn og unge med utilstrækkeligt reguleret type 1-diabetes |
| [NCT00913497](https://clinicaltrials.gov/study/NCT00913497) | Fase 4 | Afsluttet | 16 | Crossover: glulisin vs. aspart og postprandialt blodsukker ved morgenmad hos præpubertære børn |

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [16308840](https://pubmed.ncbi.nlm.nih.gov/16308840/) | 2005 | RCT | Horm Metab Res | Åbent, randomiseret forsøg (683 randomiserede voksne): glulisin sammenlignet med lispro ved type 1-diabetes |
| [19614947](https://pubmed.ncbi.nlm.nih.gov/19614947/) | 2009 | RCT | Diabetes Obes Metab | Effekt og sikkerhed af glulisin vs. lispro hos japanske patienter med type 1-diabetes med glargin som basalinsulin |
| [23243636](https://pubmed.ncbi.nlm.nih.gov/23243636/) | 2012 | Systematisk review | Drugs Today | Insulinanaloger ved type 1-diabetes hos børn og unge |
| [19496630](https://pubmed.ncbi.nlm.nih.gov/19496630/) | 2009 | Review | Drugs | Oversigt over brugen af glulisin ved diabetes; effekt svarende til lispro og non-inferior over for andre kort- og hurtigtvirkende insuliner |
| [20150026](https://pubmed.ncbi.nlm.nih.gov/20150026/) | 2010 | Review | Endocr Pract | Hurtigtvirkende analoger vs. humant insulin i basal-bolusregimer ved type 1-diabetes (HbA1c, hypoglykæmi, dosis) |
| [35933650](https://pubmed.ncbi.nlm.nih.gov/35933650/) | 2022 | Komparativt studie | Acta Diabetol | Glulisin vs. lispro og aspart ved pumpebehandling af type 1-diabetes: HbA1c, hyper- og hypoglykæmi samt diabetisk ketoacidose |
| [16706558](https://pubmed.ncbi.nlm.nih.gov/16706558/) | 2006 | Review | Drugs | Glulisin har hurtigere indtræden og kortere varighed end humant insulin og tilsvarende glykæmisk kontrol |
| [28544684](https://pubmed.ncbi.nlm.nih.gov/28544684/) | 2017 | Observationsstudie | Pediatr Int | Glulisin i CSII hos 20 børn med type 1-diabetes: bedre postprandiale blodsukkerværdier efter 1 år |
| [18076215](https://pubmed.ncbi.nlm.nih.gov/18076215/) | 2008 | Farmakologisk oversigt | Clin Pharmacokinet | Klinisk farmakokinetik og farmakodynamik af glulisin |
| [25865292](https://pubmed.ncbi.nlm.nih.gov/25865292/) | 2016 | Review | Diabetes Metab Res Rev | Kontinuerlig subkutan insulininfusion: patientgrupper, sikkerhed, effekt og sundhedsøkonomi |

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28103527003 | Apidra | injektionsvæske, opløsning | Insulin glulisin | Gyldig |
| 28103729003 | Apidra | injektionsvæske, opløsning i cylinderampul | Insulin glulisin | Gyldig |
| 28104122307 | Apidra SoloStar | injektionsvæske, opløsning i fyldt pen | Insulin glulisin | Gyldig |

Tabellen viser alle 3 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner**: I alt 495 interaktioner er registreret. Blandt de angivne er de fleste af moderat grad, f.eks. med:
  - Sympatomimetika og betaagonister: fenylefrin, adrenalin, pseudoefedrin, formoterol, salbutamol
  - Andre antidiabetika: metformin, pioglitazon, alogliptin, albiglutid
  - Øvrige: acebutolol, acetazolamid, hydrochlorthiazid, doxycyclin, ethinylestradiol, estradiol, hydrocortison, alkohol og alpelisib
  - Mindre betydende interaktioner er noteret for topikal hydrocortison og topikal alclometason.
- **Lokale reaktioner ved injektionsstedet**: Forudsigelserne om lokaliseret lipodystrofi og lipoatrofi afspejler sandsynligvis et kendt bivirkningssignal ved gentagne injektioner på samme sted. Skift af injektionssted anbefales.

Vedrørende advarsler og kontraindikationer henvises til det godkendte produktresumé (SmPC), da disse data ikke indgår i det kompilerede materiale.

---

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails**

**Begrundelse:**
Flere afsluttede fase 3-forsøg (bl.a. NCT00115570, NCT00290979 og NCT00467376) og randomiserede studier i litteraturen understøtter effekt og sikkerhed ved type 1-diabetes, hvilket giver evidensniveau L1. Da indikationen allerede ligger inden for lægemidlets kerneanvendelse, er der tale om bekræftelse af eksisterende brug og ikke ny omplacering.

**For at komme videre kræves følgende:**
- Gennemgang af produktresuméet (SmPC) for Apidra med henblik på advarsler, kontraindikationer og godkendt indikationstekst, som mangler i de kompilerede data
- Data om virkningsmekanisme fra DrugBank
- Plan for overvågning af hypoglykæmi og håndtering af interaktioner med andre lægemidler
- Retningslinjer for rotation af injektionssteder for at forebygge lipodystrofi
- Hvis de øvrige forudsagte indikationer (f.eks. pancreasagenesi) skal vurderes, kræves specifik klinisk evidens, da der for dem i dag kun foreligger modelforudsigelser

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Apidra (insulin glulisine) prescribing information, sanofi-aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e7af6a7a-8046-4fb4-9979-4ec4230b23aa) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

