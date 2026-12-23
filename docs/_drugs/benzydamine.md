---
layout: default
title: Benzydamine
parent: Kun modelforudsigelse (L5)
nav_order: 106
evidence_level: L5
indication_count: 1
last_modified_at: 2026-12-23
description: "Benzydamine: forudsagt ny indikation Benign prostatahyperplasi (evidensniveau L5). Oprindelig indikation: Ikke angivet i de indsamlede data (godkendelsernes indikationstekst e…"
monitor_inn: "benzydamine"
predicted_indications: ["benign prostatic hyperplasia (disease)"]
---

# Benzydamine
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

## Benzydamin: Fra lokal behandling af smerte og betændelse i mund og hals til benign prostatahyperplasi
{: .text-alpha }

## Opsummering i en sætning

Benzydamin er et lokalt virkende, NSAID-lignende stof, som i Danmark markedsføres som mundskyllevæske og mundhulespray. De data, der er indsamlet til denne rapport, indeholder dog ingen godkendt indikationstekst.
TxGNN-modellen forudsiger, at stoffet kan have effekt ved **benign prostatahyperplasi (BPH)**, men der er **0 kliniske forsøg** og **0 publikationer**, der understøtter denne retning. Forudsigelsen hviler udelukkende på modellens score.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de indsamlede data (godkendelsernes indikationstekst er tom) |
| Forudsagt ny indikation | Benign prostatahyperplasi |
| TxGNN-forudsigelsesscore | 0.9926 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 10 af 11) |
| Antal markedsføringstilladelser | 11 (gyldige: 10) |
| Anbefalet beslutning | Hold |

---

## Hvorfor kan forudsigelsen være rimelig?

Der foreligger i øjeblikket ingen detaljerede data om benzydamins virkningsmekanisme. Den eneste støtte for forudsigelsen er en meget høj score fra TxGNN-modellen (deep learning) (0.9926), som kan afspejle ligheder, modellen har lært mellem beslægtede sygdomme, og ikke biologisk evidens.

Benzydamin beskrives som et lokalt virkende, NSAID-lignende stof med antiinflammatoriske, smertestillende og lokalbedøvende egenskaber. Det kan muligvis hæmme pro-inflammatoriske cytokiner (f.eks. TNF-alfa og IL-1beta) og stabilisere cellemembraner. Kronisk inflammation i prostata antages at spille en rolle ved BPH og lavere urinvejssymptomer, så en antiinflammatorisk virkning er teoretisk tænkelig.

Dette er imidlertid **spekulativt** og understøttes ikke af evidens i de foreliggende data. Det er desuden uafklaret, om de nuværende formuleringer (mundskyllevæske og mundhulespray) kan give relevant eksponering i prostata sammenlignet med systemisk dosering.

---

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der foreligger i øjeblikket ingen relateret litteratur.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28101253286 | Andolex | mundskyllevæske | Benzydaminhydrochlorid | Gyldig |
| 28105631815 | Bertolix | mundhulespray, opløsning | Benzydaminhydrochlorid | Gyldig |
| 28105631315 | Coldyx Citron | sugetabletter | Benzydaminhydrochlorid | Gyldig |
| 28105631415 | Coldyx Honning-Appelsin | sugetabletter | Benzydaminhydrochlorid | Gyldig |
| 28104596509 | Zyx appelsin & honning | sugetabletter | Benzydaminhydrochlorid | Gyldig |

Tabellen viser 5 af 11 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

Andolex er et enkeltstofprodukt, Septabene et kombinationsprodukt; antal og status for tilladelserne står i Hurtigt overblik og i tabellen under markedsinformationen.

<!-- review:begin dk-lic-20261112-benzydamine-1 -->

> **Rettelse ved gennemgang (2026-11-12)**: Oprindeligt stod der: "Begge tilladelser er gyldige nationale tilladelser for enkeltstofprodukter." Ifølge Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05, feltet AktiveSubstanser): Septabene indeholder flere aktive stoffer. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261112-benzydamine-1 -->

---

## Sikkerhedsovervejelser

Der er ikke fundet oplysninger om advarsler, kontraindikationer eller lægemiddelinteraktioner i de indsamlede data. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger kun på en høj modelscore uden kliniske forsøg, litteratur eller dokumenteret mekanisme (evidensniveau L5). Desuden er de markedsførte formuleringer lokale til mund og svælg, hvilket giver uafklarede spørgsmål om eksponering i prostata.

**For at komme videre kræves følgende:**
- Hentning og gennemgang af produktresuméer fra Lægemiddelstyrelsen (advarsler, kontraindikationer, godkendte indikationer)
- Data om virkningsmekanisme (MOA), fx fra DrugBank
- Præklinisk eller mekanistisk dokumentation for en effekt på prostatainflammation eller BPH
- Farmakokinetisk vurdering af, om relevant vævseksponering i prostata kan opnås, og hvilken administrationsvej der i så fald kræves
- Litteratur- og forsøgssøgning, der kan afklare, om der findes relevant evidens

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-12 | Enkeltstof/kombination rettet | Rettet (revideret 2026-11-24; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

