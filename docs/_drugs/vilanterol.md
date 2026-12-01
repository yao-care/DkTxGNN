---
layout: default
title: Vilanterol
parent: Kun modelforudsigelse (L5)
nav_order: 885
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "vilanterol"
predicted_indications: ["hyperlucent lung", "tracheal stenosis", "bronchial neoplasm (disease)", "respiratory malformation", "tracheal calcification", "laryngotracheitis"]
description: "Vilanterol: forudsagt ny indikation Hyperlucent lung (evidensniveau L5). I Danmark, markedsføringstilladelser: 4 (gyldige: 4)"
---

# Vilanterol
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **6** stk.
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

## Vilanterol: Hyperlucent lung
{: .text-alpha }

## Opsummering i én sætning

Vilanterol er en langtidsvirkende beta2-agonist, som oprindeligt anvendes til behandling af kronisk obstruktiv lungesygdom (KOL) og astma.
TxGNN-modellen (deep learning) forudsiger, at det kan være effektivt ved **hyperlucent lunge**.
Forudsigelsen understøttes af **28 kliniske forsøg** og **20 publikationer** i de data, der er indsamlet til denne rapport.

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Hyperlucent lung |
| TxGNN-forudsigelsesscore | 0.9972 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 4 af 4) |
| Antal markedsføringstilladelser | 4 (gyldige: 4) |
| Anbefalet beslutning | Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger) |

## Hvorfor er forudsigelsen rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for fluticasone furoate and vilanterol (kombinationspræparat med Vilanterol) (uofficiel oversættelse): »De farmakologiske virkninger af beta 2 -adrenerge agonister, herunder vilanterol, kan i det mindste delvis tilskrives stimulering af intracellulær adenylcyclase, det enzym, der katalyserer omdannelsen af adenosintriphosphat (ATP) til cyklisk 3′,5′-adenosinmonophosphat (cyklisk AMP).« Engelsk originaltekst: "The pharmacologic effects of beta 2 -adrenergic agonist drugs, including vilanterol, are at least in part attributable to stimulation of intracellular adenyl cyclase, the enzyme that catalyzes the conversion of adenosine triphosphate (ATP) to cyclic-3′,5′-adenosine monophosphate (cyclic AMP)." ([DailyMed: fluticasone furoate and vilanterol prescribing information, Prasco Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3a761487-c300-451a-8537-3196c00c11b5), version af 2024-11-21; hentet 2026-11-19). Vilanterol er dog kendt som en langtidsvirkende beta2-adrenoceptoragonist, som afslapper de glatte muskler i luftvejene via cAMP-medieret bronkodilatation og har en effekt, der varer 24 timer, hvilket muliggør dosering én gang dagligt.

De øvrige forudsagte indikationer (rang 2-10, bl.a. interstitielt emfysem, trakealstenose, medfødt lobært emfysem og laryngotracheitis) har enten ingen kliniske data eller kun indirekte data. Der er ingen oplagt mekanistisk begrundelse for bronkodilatation ved strukturelle eller infektiøse tilstande. Disse vurderes som **Hold**. For bronkialneoplasi (rang 6) vedrører evidensen perioperativ behandling af KOL hos lungekræftpatienter, ikke selve tumoren.

## Kliniske forsøg

Et udvalg af de mest relevante forsøg (der er i alt 28 i datagrundlaget):

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedresultater |
|---------|------|------|------|---------|
| [NCT03162055](https://clinicaltrials.gov/study/NCT03162055) | Fase 3 | Afsluttet | 1119 | Glycopyrronium/formoterol versus umeclidinium/vilanterol over 24 uger ved moderat til meget svær KOL |
| [NCT01134042](https://clinicaltrials.gov/study/NCT01134042) | Fase 3 | Afsluttet | 587 | Fluticasonfuroat/vilanterol versus fluticasonfuroat alene ved vedvarende astma (24 uger) |
| [NCT01686633](https://clinicaltrials.gov/study/NCT01686633) | Fase 3 | Afsluttet | 1040 | FF/VI 200/25 og 100/25 mcg versus FF 100 mcg ved moderat til svær vedvarende astma |
| [NCT02094937](https://clinicaltrials.gov/study/NCT02094937) | Fase 3 | Afsluttet | 430 | Nedtrapning fra FF/VI hos japanske patienter med velkontrolleret astma |
| [NCT01706198](https://clinicaltrials.gov/study/NCT01706198) | Fase 3 | Afsluttet | 4233 | Åbent 12-måneders effektivitetsstudie af FF/VI mod sædvanlig vedligeholdelsesbehandling ved astma |
| [NCT02301975](https://clinicaltrials.gov/study/NCT02301975) | Fase 3 | Afsluttet | 1526 | FF/VI én gang dagligt versus fluticasonpropionat/salmeterol to gange dagligt ved astma (non-inferioritet) |
| [NCT01342913](https://clinicaltrials.gov/study/NCT01342913) | Fase 3 | Afsluttet | 528 | 24-timers lungefunktion for FF/VI versus salmeterol/fluticasonpropionat ved KOL |
| [NCT01777334](https://clinicaltrials.gov/study/NCT01777334) | Fase 3 | Afsluttet | 905 | Umeclidinium/vilanterol versus tiotropium over 24 uger ved KOL |
| [NCT02487446](https://clinicaltrials.gov/study/NCT02487446) | Fase 3 | Afsluttet | 357 | Indacaterol/glycopyrronium versus umeclidinium/vilanterol ved KOL |
| [NCT05062304](https://clinicaltrials.gov/study/NCT05062304) | Ikke angivet | Afsluttet | 17281 | Replikation af IMPACT-studiet: tripelterapi (FF/UMEC/VI) versus dual terapi ved KOL |

Nogle forsøg er trukket tilbage uden deltagere (f.eks. NCT04671355, NCT01435902, NCT02731846) og bidrager ikke med evidens.

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [29668352](https://pubmed.ncbi.nlm.nih.gov/29668352/) | 2018 | RCT | N Engl J Med | Enkelt-inhalator tripelterapi versus dual terapi ved KOL (IMPACT) |
| [28375647](https://pubmed.ncbi.nlm.nih.gov/28375647/) | 2017 | RCT | Am J Respir Crit Care Med | FULFIL: tripelterapi én gang dagligt ved KOL |
| [32162970](https://pubmed.ncbi.nlm.nih.gov/32162970/) | 2020 | RCT | Am J Respir Crit Care Med | Reduktion i samlet dødelighed med FF/UMEC/VI ved KOL |
| [32918892](https://pubmed.ncbi.nlm.nih.gov/32918892/) | 2021 | RCT | Lancet Respir Med | CAPTAIN: FF/UMEC/VI versus FF/VI ved utilstrækkeligt kontrolleret astma |
| [35849317](https://pubmed.ncbi.nlm.nih.gov/35849317/) | 2022 | Netværks-metaanalyse | Adv Ther | FF/UMEC/VI sammenlignet med andre terapier ved KOL |
| [39696097](https://pubmed.ncbi.nlm.nih.gov/39696097/) | 2024 | Systematisk review og metaanalyse | BMC Pulm Med | Umeclidinium/vilanterol versus andre bronkodilatatorer ved KOL |
| [39797646](https://pubmed.ncbi.nlm.nih.gov/39797646/) | 2024 | Kohortestudie | BMJ | Sammenligning af to enkelt-inhalator tripelterapier i klinisk praksis |
| [28956463](https://pubmed.ncbi.nlm.nih.gov/28956463/) | 2017 | Review | Expert Rev Respir Med | Fluticasonfuroat og vilanterol ved KOL |
| [23232038](https://pubmed.ncbi.nlm.nih.gov/23232038/) | 2013 | Fase 1-studie | Pulm Pharmacol Ther | Vilanterol er veltolereret og giver forlænget bronkodilatation ved astma og KOL |
| [24093504](https://pubmed.ncbi.nlm.nih.gov/24093504/) | 2014 | Grundig QT-studie | Br J Clin Pharmacol | Effekt af FF/VI på QT-intervallet hos raske forsøgspersoner |

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28105243213 | Anoro Ellipta | inhalationspulver, afdelt | Umeclidinium bromide, Vilanterol | Gyldig |
| 28105147812 | Relvar Ellipta | inhalationspulver, afdelt | Fluticasonfuroat, Vilanterol | Gyldig |
| 28105147712 | Relvar Ellipta | inhalationspulver, afdelt | Fluticasonfuroat, Vilanterol | Gyldig |
| 28105889816 | Trelegy Ellipta | inhalationspulver, afdelt | Fluticasonfuroat, Umeclidinium bromide, Vilanterol | Gyldig |

Tabellen viser alle 4 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

Antal og status for tilladelserne står i Hurtigt overblik og i tabellen under markedsinformationen; de indehaves af GlaxoSmithKline. Vilanterol markedsføres udelukkende som del af kombinationspræparater.

<!-- review:begin dk-lic-20261112-vilanterol-1 -->

> **Rettelse ved gennemgang (2026-11-24)**: Oprindeligt stod der: "Alle tre tilladelser er gyldige og indehaves af GlaxoSmithKline." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler; det tidligere antal kom fra en ældre version af dataene. De aktuelle tal står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261112-vilanterol-1 -->

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner**: Der er registreret 557 interaktioner. Eksempler på moderate interaktioner: antidiabetika (acarbose, alogliptin, dapagliflozin, empagliflozin, canagliflozin, chlorpropamid, dulaglutid, albiglutid), clarithromycin, cisaprid, dolasetron, diethylpropion samt efedrin og epinephrin. Kortikosteroider (beclomethason, betamethason, budesonid, dexamethason) har kun mindre interaktioner.

Produktresuméets (SmPC) advarsler og kontraindikationer er ikke tilgængelige i de indsamlede data og bør gennemgås i det godkendte produktresumé.

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger)**

**Begrundelse:**
Flere afsluttede fase 3-RCT'er og store studier understøtter vilanterol-holdige kombinationer ved KOL og astma, og indikationen er i praksis allerede på etiketten. Forudsigelsen udgør derfor ikke ny repurposing. De øvrige forudsagte indikationer (rang 2-10) har ingen eller kun indirekte evidens og bør afvente.

**For at gå videre kræves:**
- Gennemgang af produktresuméer for de danske tilladelser (advarsler, kontraindikationer, godkendte indikationer), da disse data mangler
- Detaljerede data om virkningsmekanisme (MOA) fra DrugBank
- Hvis en ny indikation ud over KOL/astma ønskes undersøgt, skal der indhentes målrettede data, da der ikke findes støtte for de strukturelle eller infektiøse tilstande
- Overvågningsplan for patienter med kardiovaskulær sygdom og diabetes samt ved samtidig brug af interagerende lægemidler

<!-- review:begin dk-lic-20261124b-vilanterol-1 -->

> **Rettelse ved gennemgang (2026-11-24)**: Oprindeligt stod der: "Gennemgang af produktresuméer for de tre danske tilladelser" Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05): Antallet er fjernet fra opgaven; der er flere end tre danske tilladelser. Antal og status for tilladelserne vedligeholdes af programmet i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261124b-vilanterol-1 -->

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-24 | Alle tre tilladelser er gyldige og indehaves af GlaxoSmithKline. | Rettet (revideret 2026-11-24; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: fluticasone furoate and vilanterol prescribing information, Prasco Laboratories](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3a761487-c300-451a-8537-3196c00c11b5) |
| 2026-11-24 | Gennemgang af produktresuméer for de tre danske tilladelser | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

