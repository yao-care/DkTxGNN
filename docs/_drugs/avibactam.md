---
layout: default
title: Avibactam
parent: Kun modelforudsigelse (L5)
nav_order: 90
evidence_level: L5
indication_count: 4
monitor_inn: "avibactam"
predicted_indications: ["ureter tuberculosis", "urinary schistosomiasis", "polyclonal hyperviscosity syndrome", "hyperamylasemia"]
last_modified_at: 2026-11-24
description: "Avibactam: forudsagt ny indikation Ureter-tuberkulose (evidensniveau L5). Oprindelig indikation: Pyelonefritis"
---

# Avibactam
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **4** stk.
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

## Avibactam: Fra pyelonefritis til ureter-tuberkulose
{: .text-alpha }

## Resumé

Avibactam er en beta-lactamase-hæmmer. TxGNN-modellen (deep learning) forudsiger, at stoffet kan have effekt ved **ureter-tuberkulose** (tuberkulose i urlederen). Forudsigelsen og scoren kommer fra TxGNN-modellen og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Der er **ingen kliniske forsøg og ingen publikationer** i de data, der er indsamlet til denne rapport, så forudsigelsen er rent beregningsbaseret.

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Pyelonefritis (relation registreret i vidensgrafen; indikationsteksten i de danske tilladelser er ikke angivet i de indsamlede data) |
| Forudsagt ny indikation | Ureter-tuberkulose |
| TxGNN-forudsigelsesscore | 0,9911 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 2 af 2) |
| Antal markedsføringstilladelser | 2 (gyldige: 2) |
| Anbefalet beslutning | Hold |

<!-- review:begin dk-lic-20261201r-avibactam-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Antal tilladelser / 2 markedsføringstilladelser" Rækken var en ekstra, modelskrevet række med et fast antal, som ikke følger Lægemiddelstyrelsens ugentlige data; den er fjernet (gennemgang 2026-12-01). Aktuelle antal og status vedligeholdes af programmet i rækkerne »Markedsstatus i Danmark« og »Antal markedsføringstilladelser« i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201r-avibactam-1 -->

## Hvorfor er forudsigelsen rimelig?

Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Avibactam (uofficiel oversættelse): »Hæmmer af bakteriel beta-laktamase TEM«. Engelsk originaltekst: "Bacterial beta-lactamase TEM inhibitor" ([ChEMBL CHEMBL2107817 (avibactam sodium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2107817), CC BY-SA 3.0; hentet 2026-12-01). Generelt er avibactam en beta-lactamase-hæmmer (diazabicyclooctan), der ikke selv er et beta-lactam. Den genopretter virkningen af partner-beta-lactamer, f.eks. ceftazidim, mod bakterier med Ambler-klasse A-, C- og nogle D-enzymer.

Der er et muligt biologisk holdepunkt: *Mycobacterium tuberculosis* danner et kromosomkodet klasse A-beta-lactamase (BlaC), som avibactam i laboratorieforsøg har kunnet hæmme. Urinvejene er desuden anatomisk i tråd med avibactams kendte brug ved komplicerede urinvejsinfektioner.

Der er dog vigtige forbehold. Avibactam har ingen egen aktivitet mod mykobakterier og skulle bruges sammen med et partner-beta-lactam (f.eks. et carbapenem) i et regime med flere lægemidler. Den høje score er alene en modelberegning og er ikke understøttet af kliniske data i dette datagrundlag.

De øvrige forudsagte indikationer (urinær schistosomiasis, polyklonalt hyperviskositetssyndrom og hyperamylasæmi) har samme evidensniveau (L5) og anbefalingen Hold. Mekanistisk er de svagt begrundede: for urinær schistosomiasis er der kun en indirekte rolle ved sekundære bakterielle urinvejsinfektioner, og for de to øvrige er der ikke identificeret nogen plausibel mekanisme.

## Klinisk evidens fra forsøg

Der er for øjeblikket ingen relaterede kliniske forsøg registreret.

## Litteraturevidens

Der er for øjeblikket ingen relateret litteratur tilgængelig.

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28107028323 | Emblaveo | pulver til koncentrat til infusionsvæske, opløsning | Avibactamnatrium, AZTREONAM | Gyldig |
| 28105600015 | Zavicefta | pulver til koncentrat til infusionsvæske, opløsning | Avibactamnatrium, CEFTAZIDIM | Gyldig |

Tabellen viser alle 2 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

Tilladelserne er registreret i Lægemiddelstyrelsens data og er kombinationspræparater (avibactam med ceftazidim henholdsvis aztreonam). Begge findes kun som intravenøs infusion.

<!-- review:begin dk-lic-20261112-avibactam-1 -->

> **Rettelse ved gennemgang (2026-11-12)**: Oprindeligt stod der: "og er registreret som præparater med avibactam som enkeltstof i datagrundlaget" Ifølge Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05, feltet AktiveSubstanser): Zavicefta og Emblaveo er kombinationspræparater. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261112-avibactam-1 -->

<!-- review:begin dk-lic-20261201s-avibactam-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Begge tilladelser er gyldige" Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-avibactam-1 -->

## Sikkerhedsovervejelser

Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger. Der er ikke fundet data om interaktioner i de indsamlede data.

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger udelukkende på en modelscore uden kliniske forsøg eller publikationer, der undersøger ureter-tuberkulose direkte. Avibactam har ingen egen antimykobakteriel aktivitet, og evidensniveauet er derfor L5.

**For at komme videre kræves følgende:**
- Gennemgang af produktresuméer for indikationer, advarsler og kontraindikationer for de to danske tilladelser
- Data om virkningsmekanisme og laboratoriedata (BlaC-hæmning) i kombination med relevante partner-beta-lactamer mod *M. tuberculosis*
- Prækliniske eller kliniske studier, der direkte undersøger ureter-tuberkulose
- Vurdering af egnede partnerlægemidler og af, hvordan avibactam kan indgå i et tuberkuloseregime

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-12 | Enkeltstof/kombination rettet | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | „Begge tilladelser er gyldige“ → „Tilladelserne er registreret i Lægemiddelstyrelsens data“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | Ekstra række „Antal tilladelser: 2 markedsføringstilladelser“ i Hurtigt overblik fjernet (antal vedligeholdes af programmet) | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra databasen ChEMBL | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [ChEMBL CHEMBL2107817 (avibactam sodium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2107817) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

