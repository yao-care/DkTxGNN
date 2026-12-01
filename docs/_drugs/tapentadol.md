---
layout: default
title: Tapentadol
parent: Kun modelforudsigelse (L5)
nav_order: 793
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Tapentadol: forudsagt ny indikation Migræne (migraine disorder) (evidensniveau L5). Oprindelig indikation: Ikke tilgængelig i de indsamlede data (indikationsteksten er tom)"
monitor_inn: "tapentadol"
predicted_indications: ["migraine disorder", "migraine with brainstem aura"]
---

# Tapentadol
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

## Tapentadol: Fra smertebehandling til migræne
{: .text-alpha }

## Resumé

Tapentadol er et stærkt virkende smertestillende middel, der i Lægemiddelstyrelsens data findes bl.a. som Palexia (filmovertrukne tabletter og depottabletter). Der foreligger ingen godkendt indikationstekst i de data, der er indsamlet til denne rapport.
TxGNN-modellen forudsiger, at det kan have effekt på **migræne** (score 0,9967), men der er **ingen registrerede kliniske forsøg** og **ingen publikationer, der direkte undersøger tapentadol ved migræne**. Forudsigelsen er rent beregningsmæssig.

<!-- review:begin dk-lic-20261201p-tapentadol-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "der er markedsført i Danmark som Palexia (filmovertrukne tabletter)" Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201p-tapentadol-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke tilgængelig i de indsamlede data (indikationsteksten er tom) |
| Forudsagt ny indikation | Migræne (migraine disorder) |
| TxGNN-forudsigelsesscore | 0,9967 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Tapentadol (uofficiel oversættelse): »Tapentadol er et centralt virkende syntetisk analgetikum. Den nøjagtige virkningsmekanisme er ukendt. Selvom den kliniske relevans er uklar, har prækliniske studier vist, at tapentadol er en mu-opioidreceptor (MOR)-agonist og en noradrenalingenoptagshæmmer (NRI).« Engelsk originaltekst: "Tapentadol is a centrally-acting synthetic analgesic. The exact mechanism of action is unknown. Although the clinical relevance is unclear, preclinical studies have shown that tapentadol is a mu-opioid receptor (MOR) agonist and a norepinephrine reuptake inhibitor (NRI)." ([DailyMed: Nucynta (tapentadol hydrochloride) prescribing information, Collegium Pharmaceutical, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80938c30-9fe3-4c7d-9d9c-5476638cfb2d), version af 2025-12-30; hentet 2026-11-19). Tapentadol er generelt kendt som både en agonist på mu-opioidreceptoren og en hæmmer af noradrenalingenoptag. Den noradrenerge komponent giver kun et spekulativt link til central smertemodulering ved migræne.

TxGNN-scoren er meget høj, men den kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Opioider anbefales generelt ikke til migræne på grund af begrænset effekt, risiko for medicinoverforbrugshovedpine (medication-overuse headache), risiko for kronificering samt afhængighed.

Modellen forudsiger også en beslægtet fænotype: *migræne med hjernestammeaura* (score 0,9957). Ved hjernestammeaura kan opioidernes sedative effekt desuden forplumre neurologiske symptomer. Ingen af de to forudsigelser understøttes af kliniske data.

---

## Klinisk evidens

Der er for øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Ingen publikationer undersøger tapentadol direkte ved migræne. To indirekte publikationer blev fundet under den genetiske migrænefænotype:

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [33689517](https://pubmed.ncbi.nlm.nih.gov/33689517/) | 2021 | Review | Expert Opin Pharmacother | Gennemgang af NSAID og paracetamol som alternativer til opioider ved akut smerte. Tester ikke tapentadol ved migræne. |
| [29760569](https://pubmed.ncbi.nlm.nih.gov/29760569/) | 2018 | Kohorte | Drug Healthc Patient Saf | Samtidig brug af opioider med triptaner eller serotonerge antidepressiva i USA. Opioider anbefales ikke rutinemæssigt til migræne pga. risiko for medicinoverforbrugshovedpine og afhængighed. Omtaler risiko for serotoninsyndrom. |

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28104515109 | Palexia | filmovertrukne tabletter | Tapentadolhydrochlorid | Gyldig |
| 28104515509 | Palexia Depot | depottabletter | Tapentadolhydrochlorid | Gyldig |
| 28104515609 | Palexia Depot | depottabletter | Tapentadolhydrochlorid | Gyldig |
| 28104515709 | Palexia Depot | depottabletter | Tapentadolhydrochlorid | Gyldig |
| 28104515809 | Palexia Depot | depottabletter | Tapentadolhydrochlorid | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner:** Der er identificeret 136 interaktioner. Blandt de registrerede er følgende klassificeret som **alvorlige (Major)**: bupropion, morfin, lorcaserin, diethylpropion, dolasetron, palonosetron og phentermin. Moderate interaktioner omfatter bl.a. adrenalin, hyoscyamin, atropin, glycopyrronium, dicyclomin, dronabinol, eluxadolin, naloxon, trospium og nabilon.
- **Serotonerg risiko:** Litteraturen advarer om risikoen for serotoninsyndrom ved samtidig brug af opioider med triptaner (standardbehandling ved migræne) eller serotonerge antidepressiva (SSRI/SNRI). Det er særligt relevant ved migræne.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige oplysninger om advarsler og kontraindikationer.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger udelukkende på en beregningsmodel (L5) uden kliniske forsøg eller direkte litteratur. Samtidig taler opioidernes kendte risici ved migræne (medicinoverforbrugshovedpine, kronificering, afhængighed, serotonerge interaktioner med triptaner) imod anvendelse.

**For at komme videre kræves:**
- Produktresumé med advarsler, kontraindikationer og godkendt indikation (manglende data blokerer sikkerhedsscreening)
- Data om virkningsmekanisme (MOA), f.eks. fra DrugBank
- Prækliniske eller kliniske data, der direkte undersøger tapentadol ved migræne
- Vurdering af, om fordelene kan opveje risikoen sammenlignet med etablerede migrænebehandlinger

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Nucynta (tapentadol hydrochloride) prescribing information, Collegium Pharmaceutical, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80938c30-9fe3-4c7d-9d9c-5476638cfb2d) |
| 2026-12-01 | „markedsført som Palexia (filmovertrukne tabletter)“ → findes bl.a. som Palexia (filmovertrukne tabletter og depottabletter) | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

