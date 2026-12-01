---
layout: default
title: Tiletamine
parent: Kun modelforudsigelse (L5)
nav_order: 830
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Tiletamine: forudsagt ny indikation Insomni (evidensniveau L5). Oprindelig indikation: Ingen godkendt indikationstekst registreret i de data…"
monitor_inn: "tiletamine"
predicted_indications: ["insomnia (disease)"]
---

# Tiletamine
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **1** stk.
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

## Tiletamin: Fra veterinær anæstesi til insomni
{: .text-alpha }

## Resumé i få sætninger

Tiletamin er et dissociativt anæstetikum, som i Lægemiddelstyrelsens data findes som veterinærlægemiddel (Zoletil 100 Vet.). Det anvendes i fast kombination med zolazepam.
TxGNN-modellen forudsiger, at det kan have effekt på **insomni**, men der er **ingen kliniske forsøg** og **ingen publikationer**, der understøtter denne retning. Forudsigelsen er derfor alene modelbaseret.

<!-- review:begin dk-lic-20261201s-tiletamine-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "som i Danmark kun er markedsført til veterinær brug (Zoletil 100 Vet.)." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-tiletamine-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ingen godkendt indikationstekst registreret i de data, der er indsamlet til denne rapport (veterinært anæstesipræparat) |
| Forudsagt ny indikation | Insomni |
| TxGNN-forudsigelsesscore | 0,9983 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Kun godkendt som veterinærlægemiddel |
| Antal markedsføringstilladelser | 0 (gyldige: 0) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Der foreligger på nuværende tidspunkt ingen detaljerede data om virkningsmekanismen. Baseret på kendt information er tiletamin en NMDA-receptorantagonist, som er beslægtet med ketamin og phencyclidin. Stoffet anvendes som veterinært anæstetikum i kombination med zolazepam, et benzodiazepinlignende stof.

<!-- review:begin dk-lic-20261201s-tiletamine-2 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Stoffet er kun markedsført som veterinært anæstetikum i kombination med zolazepam," Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-tiletamine-2 -->

Et muligt link til insomni går via CNS-depression og påvirkning af glutamaterg signalering, som kan påvirke søvnarkitekturen. Det mekanistiske grundlag er dog svagt og potentielt modstridende: NMDA-antagonister giver typisk dissociation, psykotomimetiske effekter og forstyrret søvn snarere end pålidelig søvnforbedring. Hvis der er et sedativt-hypnotisk signal, vil det desuden mere sandsynligt kunne tilskrives zolazepam end tiletamin.

Den meget høje score (0,9983) er udelukkende en modelforudsigelse og understøttes ikke af kliniske eller litteraturmæssige data i det foreliggende materiale.

---

## Kliniske forsøg

Der er for øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er for øjeblikket ingen relateret litteratur tilgængelig.

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler indeholder ingen markedsføringstilladelser til humane lægemidler med dette aktive stof.

Dataene indeholder 2 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet).

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

Der er ikke fundet interaktioner i de data, der er indsamlet til denne rapport, og der foreligger ingen oplysninger om kontraindikationer fra vidensgrafen. Se i øvrigt det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger kun på en modelscore (evidensniveau L5) uden kliniske forsøg eller publikationer. Det mekanistiske grundlag er svagt, da NMDA-antagonister typisk forstyrrer søvn, og produktet er et veterinærlægemiddel.

<!-- review:begin dk-lic-20261201s-tiletamine-3 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "og produktet er kun godkendt til veterinær brug." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-tiletamine-3 -->

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA), f.eks. fra DrugBank
- Sikkerhedsoplysninger (advarsler og kontraindikationer) fra produktresuméet hos Lægemiddelstyrelsen, hvilket er en blokerende datamangel
- Prækliniske eller kliniske data, der undersøger tiletamin (adskilt fra zolazepam) i relation til søvn
- Vurdering af, om humane formuleringer og administrationsveje er relevante, da der kun findes et veterinært injektionspræparat

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „kun markedsført til veterinær brug“ → „findes som veterinærlægemiddel“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | „kun markedsført som veterinært anæstetikum“ → „anvendes som veterinært anæstetikum“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | „kun godkendt til veterinær brug“ → „er et veterinærlægemiddel“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

