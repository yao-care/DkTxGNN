---
layout: default
title: Larotrectinib
parent: Kun modelforudsigelse (L5)
nav_order: 481
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Larotrectinib: forudsagt ny indikation Multipel endokrin neoplasi (evidensniveau L5). Oprindelig indikation: Ikke angivet i de tilgængelige data (godkendt indikationstekst er tom)"
monitor_inn: "larotrectinib"
predicted_indications: ["multiple endocrine neoplasia", "HER2 positive breast carcinoma"]
---

# Larotrectinib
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

## Larotrectinib: Fra en tumor-agnostisk NTRK-indikation til multipel endokrin neoplasi
{: .text-alpha }

## Resumé i én sætning

Larotrectinib er en selektiv TRK-hæmmer (NTRK1/2/3), som er markedsført i Danmark under navnet Vitrakvi. Der foreligger dog ingen godkendt indikationstekst i de data, der er indsamlet til denne rapport. TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **multipel endokrin neoplasi**, men evidensen er svag: **1 klinisk forsøg** (en bred, tumor-agnostisk basket-undersøgelse) og **2 publikationer** (en oversigtsartikel og en mekanistisk undersøgelse) understøtter retningen kun indirekte.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de tilgængelige data (godkendt indikationstekst er tom) |
| Forudsagt ny indikation | Multipel endokrin neoplasi |
| TxGNN-forudsigelsesscore | 0,9924 |
| Evidensniveau | L5 (jf. de indsamlede data; kun indirekte evidens, reelt tæt på L5 for denne specifikke indikation) |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 3 af 3) |
| Antal markedsføringstilladelser | 3 (gyldige: 3) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Larotrectinib (uofficiel oversættelse): »Larotrectinib er en hæmmer af tropomyosinreceptorkinaserne (TRK) TRKA, TRKB og TRKC. I et bredt panel af assays med oprensede enzymer hæmmede larotrectinib TRKA, TRKB og TRKC med IC 50 -værdier mellem 5-11 nM. Én anden kinase, TNK2, blev hæmmet ved en ca. 100 gange højere koncentration.« Engelsk originaltekst: "Larotrectinib is an inhibitor of the tropomyosin receptor kinases (TRK), TRKA, TRKB, and TRKC. In a broad panel of purified enzyme assays, larotrectinib inhibited TRKA, TRKB, and TRKC with IC 50 values between 5-11 nM. One other kinase TNK2 was inhibited at approximately 100-fold higher concentration." ([DailyMed: Vitrakvi (larotrectinib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0c8ca614-58b2-4aa4-83d3-0387a8f782fd), version af 2026-05-22; hentet 2026-11-19). Larotrectinib er dog kendt som en selektiv hæmmer af TRK-kinaserne (NTRK1/2/3), og dets effekt er knyttet til tumorer med NTRK-genfusioner.

Multipel endokrin neoplasi (især MEN2) drives hovedsageligt af aktiverende kimbaneforandringer i RET-genet, ikke af NTRK-fusioner. Der er derfor ingen direkte mekanistisk overlapning. Koblingen er indirekte: Litteraturen omtaler kinasehæmmere ved RET-drevet skjoldbruskkirtelkræft (fx medullært thyreoideakarcinom ved MEN2) og resistensmekanismer over for selektiv RET-hæmning, hvor omgåelsessignalering via andre receptortyrosinkinaser muligvis kan involvere TRK-veje.

Den høje TxGNN-score er en beregningsmæssig forudsigelse og kan ikke erstatte klinisk evidens. Larotrectinib kan forventes at gavne en sjælden undergruppe med påvist NTRK-fusion.

---

## Klinisk evidens

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedfund |
|---------|------|------|------|---------|
| [NCT02465060](https://clinicaltrials.gov/study/NCT02465060) | Fase 2 | Aktiv, ikke rekrutterende | 6.452 | NCI-MATCH: stor tumor-agnostisk basket-undersøgelse, hvor behandling styres af genetisk testning ved avancerede solide tumorer, lymfomer og myelomer. Ikke specifik for multipel endokrin neoplasi, og det fremgår ikke, at MEN-patienter blev behandlet med larotrectinib. Kun indirekte støtte, afhængig af forekomst af NTRK-fusion. |

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [31322645](https://pubmed.ncbi.nlm.nih.gov/31322645/) | 2019 | Oversigtsartikel | Endocrine Reviews | Gennemgang af målrettet behandling med kinasehæmmere ved avanceret skjoldbruskkirtelkræft, herunder mutationsspecifikke indikationer. |
| [38438731](https://pubmed.ncbi.nlm.nih.gov/38438731/) | 2024 | Prækliniske/mekanistiske data | NPJ Precision Oncology | Resistensmekanismer uden for målet over for selektiv RET-hæmning (selpercatinib/pralsetinib) ved RET-drevet kræft, herunder et tilfælde af metastatisk medullært thyreoideakarcinom. |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106339418 | VITRAKVI | kapsler, hårde | Larotrectinibsulfat | Gyldig |
| 28106159018 | VITRAKVI | kapsler, hårde | Larotrectinibsulfat | Gyldig |
| 28106339219 | VITRAKVI | oral opløsning | Larotrectinibsulfat | Gyldig |

Tabellen viser alle 3 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Cytotoksicitet

Larotrectinib er et målrettet kræftlægemiddel (kinasehæmmer), ikke et konventionelt cytotoksisk kemoterapeutikum.

| Punkt | Indhold |
|------|------|
| Cytotoksicitetsklassifikation | Målrettet behandling (TRK-kinasehæmmer) |
| Risiko for myelosuppression | Se produktresuméet (SmPC) |
| Emetogenicitetsklassifikation | Se produktresuméet (SmPC) |
| Monitoreringspunkter | Se produktresuméet (SmPC), typisk blodtal samt lever- og nyrefunktion |
| Håndteringsbeskyttelse | Se produktresuméet (SmPC) |

Se afsnittet om advarsler og forsigtighedsregler i produktresuméet (SmPC).

---

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner**: Interaktionsopslaget identificerede i alt **548 potentielle interaktioner**. Blandt de viste er én klassificeret som **alvorlig (Major)**: **clarithromycin**. Flere er klassificeret som moderate, fx hydrocortison, dexamethason, betamethason, budesonid, triamcinolon, omeprazol, cimetidin, aprepitant, pioglitazon, saxagliptin, naltrexon, cisaprid og clotrimazol. Naloxegol er klassificeret som mindre (Minor).

For advarsler og kontraindikationer henvises til det godkendte produktresumé (SmPC).

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Der er ingen direkte klinisk evidens for larotrectinib ved multipel endokrin neoplasi. Sygdommen drives primært af RET, ikke NTRK, og den eneste understøttelse er et bredt basket-forsøg og indirekte litteratur. Den høje TxGNN-score er kun en beregningsmæssig forudsigelse.

**For at komme videre kræves følgende:**
- Hentning og gennemgang af produktresuméet fra Lægemiddelstyrelsen (advarsler, kontraindikationer og godkendt indikation mangler)
- Data om virkningsmekanisme (MOA)
- Afklaring af, om der findes MEN-patienter med påvist NTRK-fusion, og eventuelle data fra NCI-MATCH-undergrupper
- Vurdering mod etablerede RET-hæmmere (selpercatinib, pralsetinib) som mere relevante behandlingsmuligheder
- Klinisk sikkerhedsvurdering af interaktioner, især med stærke CYP3A4-hæmmere som clarithromycin

---

## Supplerende forudsigelse (rang 2): HER2-positiv brystkræft

TxGNN forudsiger også en score på 0,9914 for **HER2-positivt brystkarcinom**, men evidensen er endnu svagere (evidensniveau L4, anbefaling: **Hold**). Der er ingen registrerede kliniske forsøg. Litteraturen omfatter en case-rapport om sekretorisk brystkarcinom (ETV6-NTRK3-fusion, [PMID 42147998](https://pubmed.ncbi.nlm.nih.gov/42147998/)), som er en særskilt, overvejende HER2-negativ undertype, samt en prækliniske undersøgelse af TrkA/JAK2-co-hæmning med entrectinib og pacritinib ([PMID 38852701](https://pubmed.ncbi.nlm.nih.gov/38852701/)). Intet tyder på, at larotrectinib virker på HER2-drevne tumorer uden NTRK-fusion.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Vitrakvi (larotrectinib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0c8ca614-58b2-4aa4-83d3-0387a8f782fd) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

