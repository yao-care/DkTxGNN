---
layout: default
title: Procaine
parent: Moderat evidens (L3-L4)
nav_order: 687
evidence_level: L4
indication_count: 10
last_modified_at: 2026-11-24
description: "Procaine: forudsagt ny indikation Methæmoglobinæmi (evidensniveau L4). Oprindelig indikation: Ikke oplyst i de data…"
monitor_inn: "procaine"
predicted_indications: ["methemoglobinemia", "methemoglobinemia, alpha type", "Tourette syndrome", "anaphylaxis", "methemoglobin reductase deficiency", "hyperthyroidism", "fibromyalgia", "tendinitis", "myositis fibrosa", "idiopathic granulomatous myositis"]
---

# Procaine
{: .fs-9 }

Evidensniveau: **L4** | Forudsagte indikationer: **10** stk.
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

## Procain: Fra lokalbedøvelse til methæmoglobinæmi (en forudsigelse, der bør afvises)
{: .text-alpha }

## Resumé i én sætning

Procain er et lokalbedøvelsesmiddel af estertypen, som i Danmark er registreret i flere lægemidler, men hvor de tilgængelige data ikke angiver en godkendt indikation.
TxGNN-modellen forudsiger, at det kan have effekt ved **methæmoglobinæmi**, men den tilgængelige litteratur (**0 kliniske forsøg** og **5 publikationer**) beskriver procain som en **årsag** til tilstanden og ikke som en behandling.
Forudsigelsen understøttes derfor ikke, og den bør ikke forfølges i sin nuværende form.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke oplyst i de data, der er indsamlet til denne rapport (procain er en lokalbedøvelse) |
| Forudsagt ny indikation | Methæmoglobinæmi |
| TxGNN-forudsigelsesscore | 0,9950 |
| Evidensniveau | L4 |
| Markedsstatus i Danmark | Kun godkendt som veterinærlægemiddel |
| Antal markedsføringstilladelser | 0 (gyldige: 0) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse (ikke) rimelig?

Der foreligger på nuværende tidspunkt ingen detaljerede data om procains virkningsmekanisme. Ud fra almen viden er procain en lokalbedøvelse af estertypen (et derivat af para-aminobenzoesyre), der blokerer natriumkanaler og dermed hæmmer smerteledning i nerver.

Den høje score kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Litteraturen viser det modsatte: Et casestudie fra 1970 og en undersøgelse fra 1987 beskriver, at intravenøst procain kan **fremkalde** methæmoglobinæmi. Aromatiske aminer kan via deres metabolitter oxidere hæmoglobin. Anvendelse ved denne tilstand ville derfor i princippet være kontraindiceret.

Også de øvrige forudsigelser med høj score (methæmoglobinæmi af alfa-type og methæmoglobinreduktase-mangel) er mekanistisk usandsynlige af samme grund. Patienter med enzymmangel er særligt følsomme over for oxidant-induceret methæmoglobinæmi.

---

## Evidens fra kliniske forsøg

Der er på nuværende tidspunkt ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [5529388](https://pubmed.ncbi.nlm.nih.gov/5529388/) | 1970 | Case report | Acta physiologica latino americana | Methæmoglobinæmi som følge af intravenøst procain |
| [3691245](https://pubmed.ncbi.nlm.nih.gov/3691245/) | 1987 | Klinisk observationsstudie | Zhonghua wai ke za zhi | Effekt af intravenøs procainanæstesi på methæmoglobinniveauer |
| [14246695](https://pubmed.ncbi.nlm.nih.gov/14246695/) | 1965 | Case report | Lancet | Methæmoglobinæmi efter lignocain (beslægtet lokalbedøvelse) |
| [6705717](https://pubmed.ncbi.nlm.nih.gov/6705717/) | 1984 | Oversigtsartikel | Drugs | Rationel brug af lokalbedøvelsesmidler |
| [5644303](https://pubmed.ncbi.nlm.nih.gov/5644303/) | 1968 | Farmakokinetisk studie | Am J Obstet Gynecol | Passage af procain og para-aminobenzoesyre over den humane placenta |

Ingen af publikationerne viser en terapeutisk effekt af procain ved methæmoglobinæmi.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler indeholder ingen markedsføringstilladelser til humane lægemidler med dette aktive stof.

Dataene indeholder 16 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet).

<!-- licenses:end -->

Dataene indeholder veterinærlægemidler med procain, de fleste med procainbenzylpenicillin; antal og status står ovenfor.

<!-- review:begin dk-lic-20261124b-procaine-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Seks tilladelser er gyldige i alt; de fem vigtigste er vist ovenfor. Flere af produkterne er til veterinær brug." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05): Der er ingen humane tilladelser med procain på Lægemiddelstyrelsens lister; alle tilladelser i dataene er veterinære, og der vises ingen tabel. Markedsstatus og antallet af veterinære tilladelser vedligeholdes af programmet i Hurtigt overblik og under markedsinformationen. Opdateret 2026-12-01: faste antal og statusser for tilladelserne er fjernet; aktuel status står i Hurtigt overblik og i tabellen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261124b-procaine-1 -->

---

## Sikkerhedsovervejelser

- **Kontraindikationer (fra vidensgrafen, ikke fra produktresuméet):** langt QT-syndrom, torsades de pointes, nyresygdom, leversygdom, trombocytopeni, systemisk lupus erythematosus, kaliummangel, hypotension, myasthenia gravis, butyrylcholinesterasemangel, hjerte-kar-sygdom, atrioventrikulær blok, agranulocytose og neutropeni (herunder medfødte former).
- **Lægemiddelinteraktioner:** 18 interaktioner er registreret. Den vigtigste er **alvorlig (Major)** interaktion med salpetersyrling (nitrit). Moderate interaktioner omfatter sulfasalazin samt andre lokalbedøvelsesmidler (lidocain, benzocain, cocain, tetracain, oxybuprocain, cinchocain). Mindre interaktioner omfatter laronidase, hyaluronidase og doxorubicin (også liposomal).
- **Allergi og overfølsomhed:** Litteraturen beskriver allergiske og pseudoallergiske reaktioner på procain og procainpenicillin, herunder Hoignés syndrom, anafylaktisk shock og kontaktdermatitis.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Øvrige forudsigelser (til orientering)

| Forudsagt indikation | Score | Evidensniveau | Vurdering |
|------|------|------|------|
| Senebetændelse (tendinitis) | 0,9920 | L5 | Mest relevant: et nyere klinisk studie (2022) af procainbaseret neuralterapi ved supraspinatustendinopati; evidensen er begrænset og heterogen |
| Fibromyalgi | 0,9923 | L5 | Kun ældre, ukontrollerede rapporter (1950'erne-1960'erne); hypotesegenererende |
| Hyperthyroidisme | 0,9925 | L4 | Kun historisk, lavkvalitets litteratur |
| Anafylaksi | 0,9929 | L4 | Litteraturen peger på en sikkerhedsrisiko |
| Tourettes syndrom, myositis fibrosa, idiopatisk granulomatøs myositis | – | L5 | Alene modelforudsigelse |

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Den primære forudsigelse (methæmoglobinæmi) er ikke understøttet: Litteraturen viser, at procain kan fremkalde tilstanden, og der findes ingen kliniske forsøg. Anvendelse ville udgøre en sikkerhedsrisiko.

**For at komme videre kræves følgende:**
- Hentning af produktresuméer fra Lægemiddelstyrelsen (advarsler, kontraindikationer og godkendte indikationer mangler i de indsamlede data)
- Data om virkningsmekanisme (MOA) fra DrugBank
- Hvis der ønskes en retning at forfølge, bør de smertebaserede forudsigelser (tendinitis, fibromyalgi) vurderes i stedet, med en systematisk litteraturgennemgang og eventuelt et kontrolleret studie

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | Seks tilladelser er gyldige i alt; de fem vigtigste er vist ovenfor. Flere af produkterne er til veterinær brug. | Rettet (revideret 2026-12-01; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

