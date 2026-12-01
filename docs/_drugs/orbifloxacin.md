---
layout: default
title: Orbifloxacin
parent: Kun modelforudsigelse (L5)
nav_order: 611
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Orbifloxacin: forudsagt ny indikation Hjertesygdom (heart disease) (evidensniveau L5). Oprindelig indikation: Ikke angivet i de registrerede data"
monitor_inn: "orbifloxacin"
predicted_indications: ["heart disease", "Laubry-Pezzi syndrome", "Pierre Robin syndrome associated with a chromosomal anomaly", "genetic syndromic Pierre Robin syndrome", "partial deletion of the long arm of chromosome 7", "orofacial clefting syndrome", "pulmonary valve disease", "disorder of fucoglycosan synthesis", "mitral valve disease", "Jeune syndrome situs inversus"]
---

# Orbifloxacin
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

## Orbifloxacin: Fra bakteriel infektion (dyrlægemiddel) til hjertesygdom
{: .text-alpha }

## Opsummering i en sætning

Orbifloxacin er et fluorquinolon-antibiotikum til dyr, som i Lægemiddelstyrelsens data findes som øredråber til veterinær brug (Posatex). TxGNN-modellen forudsiger, at det kan have effekt på **hjertesygdom**, men der findes **ingen kliniske forsøg** og **ingen relevant litteratur** til støtte for denne retning. Forudsigelsen er alene baseret på en grafbaseret model.

<!-- review:begin dk-lic-20261201s-orbifloxacin-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Orbifloxacin er et fluorquinolon-antibiotikum til dyr, som i Danmark er registreret som øredråber til veterinær brug (Posatex)." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-orbifloxacin-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de registrerede data (veterinært antibakterielt middel; registreret som øredråber) |
| Forudsagt ny indikation | Hjertesygdom (heart disease) |
| TxGNN-forudsigelsesscore | 0,9994 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Kun godkendt som veterinærlægemiddel |
| Antal markedsføringstilladelser | 0 (gyldige: 0) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Der foreligger på nuværende tidspunkt ingen detaljerede data om virkningsmekanismen i de data, der er indsamlet til rapporten. Orbifloxacin er et veterinært fluorquinolon, som kendes for at hæmme bakterielt DNA-gyrase og topoisomerase IV. Denne antibakterielle virkning har ingen kendt biologisk forbindelse til hjertesygdom.

Den høje score (0,9994) stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Der er ikke identificeret et mekanistisk link mellem antibakteriel aktivitet og hjertesygdom. Desuden er fluorquinoloner kendt for kardiale sikkerhedsproblemer, bl.a. QT-forlængelse, hvilket taler imod en sådan anvendelse.

De øvrige forudsigelser i top 10 (bl.a. Laubry-Pezzi syndrom, Pierre Robin-syndrom, klapsygdomme i pulmonal- og mitralklap, orofacial spaltedannelse, delvis deletion af kromosom 7's lange arm, Jeune-syndrom med situs inversus og forstyrrelse i fucoglycan-syntese) er alle strukturelle, genetiske eller udviklingsmæssige tilstande. Et antibakterielt middel har ingen plausibel sygdomsmodificerende rolle ved disse.

---

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

For den primære forudsigelse (hjertesygdom) er der ingen relateret litteratur.

For den ottende forudsigelse (forstyrrelse i fucoglycan-syntese) er der to publikationer, men de er prækliniske dyrestudier uden relevans for sygdommen:

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [22029792](https://pubmed.ncbi.nlm.nih.gov/22029792/) | 2011 | Præklinisk farmakokinetisk dyrestudie | British Poultry Science | Farmakokinetik af orbifloxacin hos raske og Pasteurella multocida-inficerede ænder; højere serumkoncentrationer hos syge end raske dyr |
| [40883777](https://pubmed.ncbi.nlm.nih.gov/40883777/) | 2025 | Præklinisk PK/PD-studie | BMC Veterinary Research | PK/PD-indekser og målekspositioner for orbifloxacin mod Staphylococcus aureus i en muse-lårinfektionsmodel |

---

## Information om det danske marked

<!-- licenses:begin -->

Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler indeholder ingen markedsføringstilladelser til humane lægemidler med dette aktive stof.

Dataene indeholder 1 tilladelse til et veterinærlægemiddel (ATC-kode Q eller »Vet.« i navnet).

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner**: Der blev ikke fundet interaktionsdata for stoffet.
- Fluorquinoloner som klasse er forbundet med kardiale sikkerhedsbekymringer (QT-forlængelse), hvilket er særligt relevant ved en hjerteindikation.

Der henvises i øvrigt til det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende modelbaseret (L5) uden kliniske forsøg, uden relevant litteratur og uden et identificeret mekanistisk link. Fluorquinolonernes kendte kardiale risici taler desuden imod anvendelse ved hjertesygdom. Lægemiddelstyrelsens data indeholder orbifloxacin som veterinært lægemiddel til øret.

<!-- review:begin dk-lic-20261201s-orbifloxacin-2 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Det eneste registrerede produkt i Danmark er et veterinært lægemiddel til øret." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-orbifloxacin-2 -->

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA), f.eks. fra DrugBank
- Advarsler og kontraindikationer fra produktresuméet hos Lægemiddelstyrelsen
- Det oprindelige godkendte indikationsområde for Posatex
- En plausibel biologisk hypotese og prækliniske data, der forbinder stoffet med hjertesygdom, før yderligere vurdering overvejes
- Vurdering af ruteegnethed (veterinær øredråbeformulering vs. systemisk behandling), som endnu ikke er foretaget

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „registreret som øredråber til veterinær brug“ → „findes i Lægemiddelstyrelsens data som …“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | „Det eneste registrerede produkt er veterinært“ → „dataene indeholder orbifloxacin som veterinært lægemiddel“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

