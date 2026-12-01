---
layout: default
title: Inotersen
parent: Kun modelforudsigelse (L5)
nav_order: 436
evidence_level: L5
indication_count: 10
monitor_inn: "Inotersen"
predicted_indications: ["acute intermittent porphyria", "appendicitis", "IgG4-related pachymeningitis", "IgG4-related retroperitoneal fibrosis", "non-infectious meningitis", "peritonitis", "infectious meningitis", "IgG4-related mediastinitis", "IgG4-related aortitis", "eosinophilic angiocentric fibrosis"]
last_modified_at: 2026-11-24
description: "Inotersen: forudsagt ny indikation Akut intermitterende porfyri (evidensniveau L5). Oprindelig indikation: Ikke angivet i de data, der er indsamlet til denne rapport"
---

# Inotersen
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

## Inotersen: Fra indikation i Danmark til akut intermitterende porfyri
{: .text-alpha }

## Resumé i én sætning

Inotersen er et antisense-oligonukleotid, der nedsætter produktionen af transthyretin (TTR) i leveren. Den danske licenstekst indeholder ingen registreret indikation. TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **akut intermitterende porfyri**, men der er **0 kliniske forsøg** og kun **1 oversigtsartikel** af generel karakter. Forudsigelsen er derfor primært beregnet af modellen og ikke understøttet af direkte studier.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de data, der er indsamlet til denne rapport (licensteksten er tom) |
| Forudsagt ny indikation | Akut intermitterende porfyri |
| TxGNN-forudsigelsesscore | 0,9992 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Inotersen (uofficiel oversættelse): »Antisense-hæmmer af transthyretin-mRNA«. Engelsk originaltekst: "Transthyretin mRNA antisense inhibitor" ([ChEMBL CHEMBL4297537 (inotersen sodium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4297537), CC BY-SA 3.0; hentet 2026-12-01). Inotersen er dog kendt som et 2'-O-methoxyethyl-antisense-oligonukleotid, der via RNase H nedbryder TTR-mRNA i leveren og dermed reducerer dannelsen af TTR-protein.

Akut intermitterende porfyri skyldes mangel på porfobilinogendeaminase (HMBS) med overproduktion af ALAS1 i leveren. Neuropatien ved sygdommen ligner klinisk den ved hereditær TTR-polyneuropati, og det er den eneste oplagte forbindelse. Der er ingen dokumentation for, at nedsættelse af TTR påvirker hæmsyntesen. Det relevante antisense/RNAi-præcedens ved denne sygdom rammer ALAS1 (givosiran), ikke TTR.

Den høje score skyldes sandsynligvis fælles neuropati og nærhed i genetiske sygdomsnetværk snarere end en reel mekanisme. Forudsigelsen bør derfor betragtes som svagt underbygget.

Evidensniveauet er L5, fordi ingen af de anførte studier undersøger akut intermitterende porfyri direkte.

---

## Klinisk forsøgsevidens

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [30847674](https://pubmed.ncbi.nlm.nih.gov/30847674/) | 2019 | Oversigtsartikel | Neurological Sciences | Gennemgang af genetiske neuromuskulære sygdomme og nye behandlinger af perifere neuropatier, herunder antisense- og RNA-rettede terapier ved hereditær TTR-amyloidose. Undersøger ikke akut intermitterende porfyri direkte. |

---

## Information om markedet i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106032117 | Tegsedi | injektionsvæske, opløsning i fyldt injektionssprøjte | Inotersen | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

Indehaver: Akcea Therapeutics Ireland ltd. Antal tilladelser: 1 (enkeltstofpræparat, gyldig).

---

## Sikkerhedsovervejelser

- **Kontraindikationer registreret i vidensgrafen (ikke mærkningstekst):** trombocytopeni og glomerulonefritis. Det er relationer fra vidensgrafen og ikke bekræftede kontraindikationer fra produktresuméet.
- **Lægemiddelinteraktioner:** Der er fundet 100 registrerede interaktioner. Blandt dem med niveauet *Major* er:
  - amphotericin B (inkl. lipidkompleks, kolesterylsulfat og liposomal form)
  - aminoglykosider (kanamycin, neomycin, streptomycin)
  - vancomycin
  - polymyxin B
  - acetylsalicylsyre
  - mesalazin, balsalazid, olsalazin og sulfasalazin
  - iothalaminsyre

  Interaktioner af niveauet *Moderate* omfatter bl.a. dexfenfluramin, fenfluramin, exenatid, naltrexon og sibutramin.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige oplysninger om advarsler og kontraindikationer.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger kun på modellens netværksnærhed. Der er ingen kliniske forsøg og ingen litteratur, der undersøger akut intermitterende porfyri, og der er ingen plausibel mekanistisk forbindelse mellem TTR-nedsættelse og hæmsyntesen. Samtidig indebærer inotersen risiko for trombocytopeni og glomerulonefritis.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme og dokumentation for en eventuel forbindelse mellem TTR og hæmsyntese
- Den godkendte indikationstekst og sikkerhedsoplysninger (advarsler og kontraindikationer) fra produktresuméet
- Prækliniske data i relevante modeller af akut intermitterende porfyri, før kliniske overvejelser er relevante
- Sammenligning med etablerede ALAS1-rettede behandlinger

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra databasen ChEMBL | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [ChEMBL CHEMBL4297537 (inotersen sodium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4297537) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

