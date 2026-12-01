---
layout: default
title: Elosulfase Alfa
parent: Kun modelforudsigelse (L5)
nav_order: 298
evidence_level: L5
indication_count: 8
monitor_inn: "Elosulfase alfa"
predicted_indications: ["Scheie syndrome", "Hurler syndrome", "Sanfilippo syndrome", "camptodactyly, myopia, and fibrosis of the medial rectus muscle of eye", "ptosis-vocal cord paralysis syndrome", "ptosis-strabismus-ectopic pupils syndrome", "ptosis-upper ocular movement limitation-absence of lacrimal punctum syndrome", "congenital Horner syndrome (disease)"]
last_modified_at: 2026-11-24
description: "Elosulfase Alfa: forudsagt ny indikation Scheie syndrom (evidensniveau L5). Oprindelig indikation: Mukopolysakkaridose"
---

# Elosulfase Alfa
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

## Elosulfase alfa: Fra mukopolysakkaridose til Scheie syndrom
{: .text-alpha }

## Resumé i én sætning

Elosulfase alfa er en enzymerstatningsterapi, som er knyttet til mukopolysakkaridose (især MPS IVA, Morquio A syndrom).
TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **Scheie syndrom**, men der er **ingen kliniske forsøg og ingen publikationer**, som direkte undersøger denne sammenhæng. Forudsigelsen bygger kun på modellen.

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Mukopolysakkaridose (relation registreret i vidensgrafen; licenstekst for det danske produkt indeholder ingen indikationstekst) |
| Forudsagt ny indikation | Scheie syndrom |
| TxGNN-forudsigelsesscore | 0,9990 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

## Hvorfor er forudsigelsen rimelig (eller ikke)?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Elosulfase Alfa (uofficiel oversættelse): »Mucopolysakkaridoser omfatter en gruppe lysosomale aflejringssygdomme forårsaget af mangel på specifikke lysosomale enzymer, der er nødvendige for katabolismen af glykosaminoglykaner (GAG). Mucopolysakkaridose IVA (MPS IVA, Morquio A-syndrom) er karakteriseret ved fravær af eller markant nedsat N -acetylgalaktosamin-6-sulfatase-aktivitet. […] Cellernes optagelse af elosulfase alfa i lysosomer medieres af bindingen af elosulfase alfas mannose-6-fosfat-terminerede oligosakkaridkæder til mannose-6-fosfat-receptorer.« Engelsk originaltekst: "Mucopolysaccharidoses comprise a group of lysosomal storage disorders caused by the deficiency of specific lysosomal enzymes required for the catabolism of glycosaminoglycans (GAG). Mucopolysaccharidosis IVA (MPS IVA, Morquio A Syndrome) is characterized by the absence or marked reduction in N -acetylgalactosamine-6-sulfatase activity. […] Elosulfase alfa uptake by cells into lysosomes is mediated by the binding of mannose-6-phosphate-terminated oligosaccharide chains of elosulfase alfa to mannose-6-phosphate receptors." ([DailyMed: Vimizim (elosulfase alfa) prescribing information, BioMarin Pharmaceutical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0caa2565-12b2-0ad0-1f9a-273e81c3d4cc), version af 2025-10-30; hentet 2026-11-19). Elosulfase alfa erstatter enzymet N-acetylgalactosamin-6-sulfatase (GALNS), som nedbryder keratansulfat og chondroitin-6-sulfat. Litteraturen i datagrundlaget beskriver brugen ved MPS IVA (Morquio A).

Scheie syndrom (afsvækket MPS I) skyldes mangel på alfa-L-iduronidase, hvor dermatansulfat og heparansulfat ophobes. Enzym og substrat er altså andre end dem, elosulfase alfa virker på, så den mekanistiske sammenhæng er svag. Den høje score kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme (MPS-familien), ikke biologisk evidens. Laronidase er den specifikke enzymerstatningsterapi ved MPS I.

## Kliniske forsøg

Der er ingen kliniske forsøg, som undersøger Scheie syndrom. Der er registreret forsøg for andre forudsagte sygdomme (fx Hurler syndrom, se nedenfor), men de er ikke relevante som direkte evidens for Scheie syndrom.

Currently no related clinical trials registered for Scheie syndrome: **Der er i øjeblikket ingen relaterede kliniske forsøg registreret.**

## Litteraturevidens

Der er i øjeblikket ingen relateret litteratur om elosulfase alfa ved Scheie syndrom.

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28105295813 | Vimizim | koncentrat til infusionsvæske, opløsning | Elosulfase alfa | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

Antal godkendelser: 1 enkeltstofsprodukt, gyldigt.

## Andre forudsagte sygdomme i datagrundlaget

| Sygdom | Score | Evidensniveau | Vurdering |
|------|------|------|------|
| Hurler syndrom | 0,9943 | L5 | Fase 1-forsøget NCT04532047 (PEARL, prænatal enzymerstatning, 10 deltagere, rekrutterer) undersøger lysosomale lagringssygdomme generelt. Det fremgår ikke, at elosulfase alfa indgår. Kun indirekte signal. |
| Sanfilippo syndrom | 0,9942 | L5 | Litteraturen handler næsten udelukkende om Morquio A. Sygdommen er primært neurologisk, og intravenøse enzymer passerer dårligt blod-hjerne-barrieren. |
| Camptodaktyli, myopi og fibrose af øjets mediale rectusmuskel | 0,9909 | L5 | Ingen identificerbar mekanistisk sammenhæng. Sandsynligvis grafartefakt. |
| Ptosis-stemmebåndslammelse-syndrom | 0,9906 | L5 | Ingen plausibel sammenhæng. |
| Ptosis-strabismus-ektopiske pupiller-syndrom | 0,9903 | L5 | Ingen plausibel sammenhæng. |
| Ptosis-begrænset opadrettet øjenbevægelse-manglende tåreprik-syndrom | 0,9903 | L5 | Ingen plausibel sammenhæng. |
| Medfødt Horners syndrom | 0,9902 | L5 | Ingen forbindelse til lysosomal glykosaminoglykan-ophobning. |

Bemærk: Litteraturen om Morquio A (bl.a. en fase 3 randomiseret, placebokontrolleret undersøgelse, PMID 24810369, og forlængelsesstudier) vedrører det lægemiddels kendte brug ved MPS IVA og ikke nogen af de forudsagte nye sygdomme. Den kan derfor ikke løfte evidensniveauet for Scheie syndrom.

## Sikkerhedsovervejelser

Der er ingen tilgængelige data om advarsler, kontraindikationer eller lægemiddelinteraktioner i det udarbejdede datagrundlag. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen for Scheie syndrom hviler kun på modellen. Der findes hverken forsøg eller litteratur, og enzym og substrat adskiller sig fra elosulfase alfas mål. Laronidase er den specifikke behandling ved MPS I.

**For at komme videre kræves:**
- Data om virkningsmekanisme (MOA)
- Præklinisk dokumentation for, at elosulfase alfa kan påvirke ophobningen af dermatan- og heparansulfat, eller en afklaring af, at forudsigelsen er en grafartefakt
- Indikationstekst og sikkerhedsoplysninger fra produktresuméet for Vimizim (advarsler og kontraindikationer)
- Sammenligning med eksisterende godkendt behandling (laronidase)

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Vimizim (elosulfase alfa) prescribing information, BioMarin Pharmaceutical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0caa2565-12b2-0ad0-1f9a-273e81c3d4cc) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

