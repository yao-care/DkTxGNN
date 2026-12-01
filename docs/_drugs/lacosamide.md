---
layout: default
title: Lacosamide
parent: Kun modelforudsigelse (L5)
nav_order: 473
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "lacosamide"
predicted_indications: ["manic bipolar affective disorder", "Tourette syndrome", "trichotillomania", "nephrogenic syndrome of inappropriate antidiuresis", "migraine disorder", "insomnia (disease)", "migraine with brainstem aura", "myofascial pain syndrome", "obsessive-compulsive disorder", "papillary conjunctivitis"]
description: "Lacosamide: forudsagt ny indikation Manic bipolar affective disorder (evidensniveau L5). I Danmark, markedsføringstilladelser: mindst 20"
---

# Lacosamide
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

## Lacosamide: Manic bipolar affective disorder
{: .text-alpha }

## Resumé

Lacosamid er et antiepileptikum, der virker på spændingsstyrede natriumkanaler. Det er markedsført i Danmark som infusionsvæske. Til dette lægemiddel er der ikke angivet en original indikation i de data, der er indsamlet til rapporten.
TxGNN-modellen forudsiger, at lægemidlet kan være virksomt ved **migræne** (rang 5 blandt de forudsagte indikationer). Evidensen består af **4 kliniske forsøg** (heraf 3 fase 3-forsøg) og **17 publikationer**, hvoraf ét nyligt publiceret randomiseret, dobbeltblindet forsøg sammenligner lacosamid med propranolol.

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Original indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Manic bipolar affective disorder |
| TxGNN-forudsigelsesscore | 0.9996 |
| Evidensniveau | L5 (se note nedenfor) |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger) |

*Note om evidensniveau:* De kliniske forsøg, der er indgået i datagrundlaget, omfatter tre fase 3-forsøg, hvoraf to er afsluttet (NCT05632133 og NCT05851781). Det tredje (NCT06243692) har ukendt status. Det ene af de afsluttede forsøg er et pilotstudie med biomarkørfokus. Evidensniveauet L1 er den klassificering, der ligger i de indsamlede data, men bør tolkes forsigtigt, da resultaterne ikke er uafhængigt bekræftet og ingen af fase 3-forsøgene er placebokontrollerede.

**Bemærk:** Den forudsagte indikation med højeste TxGNN-score er manisk bipolar lidelse (0,9996), men evidensen er svag (L3, kun retrospektive og observationelle studier). Migræne er valgt som primær indikation, fordi den har den stærkeste kliniske evidens.

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Lacosamide (uofficiel oversættelse): »Den præcise mekanisme, hvorved Lacosamid oral opløsning udøver sin antiepileptiske virkning hos mennesker, mangler endnu at blive fuldt klarlagt. Elektrofysiologiske in vitro-studier har vist, at lacosamid selektivt forstærker langsom inaktivering af spændingsafhængige natriumkanaler, hvilket resulterer i stabilisering af hyperexcitable neuronale membraner og hæmning af repetitiv neuronal fyring.« Engelsk originaltekst: "The precise mechanism by which Lacosamide oral solution exerts its antiepileptic effects in humans remains to be fully elucidated. In vitro electrophysiological studies have shown that lacosamide selectively enhances slow inactivation of voltage-gated sodium channels, resulting in stabilization of hyperexcitable neuronal membranes and inhibition of repetitive neuronal firing." ([DailyMed: Lacosamide Oral Solution (lacosamide) prescribing information, AvKARE](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b10986e-0809-b6d1-e063-6394a90a5738), version af 2026-09-09; hentet 2026-11-19). Ud fra den kendte farmakologi forstærker lacosamid den langsomme inaktivering af spændingsstyrede natriumkanaler og påvirker proteinet CRMP2. Dette kan dæmpe neuronal overeksitabilitet.

Migræne er forbundet med neuronal overeksitabilitet og kortikal spredende depolarisering. I en musemodel har lacosamid vist effekt på kortikal spredende depolarisering. Andre antiepileptika, f.eks. topiramat, anvendes allerede til migrænprofylakse. Det understøtter, at et natriumkanalaktivt antiepileptikum kan have effekt.

Derudover er det foreslået, at lacosamid via CRMP2 hæmmer frigivelsen af CGRP (calcitonin gene-related peptide) i det trigeminale system. CGRP spiller en central rolle i migræneanfald. Dette er understøttet af prækliniske data og et mindre klinisk studie af CGRP-niveauer i serum.

## Kliniske forsøg

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedresultater |
|---------|------|------|------|---------|
| [NCT05851781](https://clinicaltrials.gov/study/NCT05851781) | Fase 3 | Afsluttet | 600 | Lacosamid versus propranolol ved migræne; reduktion i månedlige hovedpinedage og andel med ≥50 % reduktion |
| [NCT06243692](https://clinicaltrials.gov/study/NCT06243692) | Fase 3 | Ukendt | 600 | Lacosamid versus topiramat ved migræne; samme effektmål; resultater ikke verificeret |
| [NCT05632133](https://clinicaltrials.gov/study/NCT05632133) | Fase 3 | Afsluttet | 200 | Randomiseret pilotstudie af lacosamids effekt på serum-CGRP hos patienter med episodisk migræne (50 mg to gange dagligt i 3 måneder sammen med ibuprofen) |
| [NCT00440518](https://clinicaltrials.gov/study/NCT00440518) | Fase 2 | Afsluttet | 218 | Multicenter, randomiseret, dobbeltblindet, placebokontrolleret studie af 100 og 300 mg/dag til migrænprofylakse; resultater er ikke opsummeret i de tilgængelige data |

## Litteratur

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [41863672](https://pubmed.ncbi.nlm.nih.gov/41863672/) | 2026 | RCT | Molecular Neurobiology | Lacosamid versus propranolol til forebyggelse af episodisk migræne, især relevant for patienter, der ikke tåler propranolol |
| [38502425](https://pubmed.ncbi.nlm.nih.gov/38502425/) | 2024 | RCT | Acta Neurologica Belgica | Effekt af lacosamid på serum-CGRP hos patienter med episodisk migræne |
| [22779776](https://pubmed.ncbi.nlm.nih.gov/22779776/) | 2013 | Systematisk review og metaanalyse | Epilepsia | Bivirkningsprofil for lacosamid i randomiserede forsøg |
| [40670944](https://pubmed.ncbi.nlm.nih.gov/40670944/) | 2025 | Præklinisk (mus) | J Headache Pain | Effekt af lacosamid på kortikal spredende depolarisering |
| [27917413](https://pubmed.ncbi.nlm.nih.gov/27917413/) | 2016 | Præklinisk | Pain Reports | (S)-lacosamid i prækliniske modeller for hovedpine via CRMP2 og CGRP |
| [22862686](https://pubmed.ncbi.nlm.nih.gov/22862686/) | 2012 | Review | Expert Opin Emerg Drugs | Nye behandlinger af kronisk og refraktær kronisk migræne |
| [35696452](https://pubmed.ncbi.nlm.nih.gov/35696452/) | 2022 | Review | Brain | SCN1A gain-of-function-spektret, herunder familiær hemiplegisk migræne |

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106894723 | Lacosamid "Opko" | filmovertrukne tabletter | Lacosamid | Gyldig |
| 28106504120 | Lacosamid "Viatris" | filmovertrukne tabletter | Lacosamid | Gyldig |
| 28106504220 | Lacosamid "Viatris" | filmovertrukne tabletter | Lacosamid | Gyldig |
| 28106504320 | Lacosamid "Viatris" | filmovertrukne tabletter | Lacosamid | Gyldig |
| 28106504020 | Lacosamid "Viatris" | filmovertrukne tabletter | Lacosamid | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

<!-- licenses:end -->

## Sikkerhedsovervejelser

- **Interaktioner:** Der er registreret 23 interaktioner. De vigtigste (grad "Major") er dolasetron og ceritinib. Interaktioner af moderat grad omfatter bl.a. clarithromycin, ketoconazol, cobicistat, chloroquin, hydroxychloroquin, mefloquin, lidocain, ethanol, fingolimod, imatinib, crizotinib, brigatinib, alectinib, idelalisib, ozanimod og pasireotid. Mange af disse er knyttet til risiko for forlænget QT-interval eller hjerterytmeforstyrrelser.
- **Mulige kontraindikationer ifølge videnbasen (ikke fra produktresuméet):** Videnbasen (PrimeKG) angiver bl.a. atrioventrikulært blok, sick sinus-syndrom, atrieflimren og -flagren, iskæmisk hjertesygdom, ortostatisk hypotension, leversygdom og galdeblæresygdom. Disse oplysninger stammer fra en computermodel og ikke fra produktresuméet, men peger på behov for opmærksomhed på hjerteledning og hjerterytme.
- **Bivirkningssignal:** Et case report beskriver neutropeni udløst af lacosamid hos en patient med bipolar lidelse (PMID 30275630).

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige oplysninger om advarsler og kontraindikationer.

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails**

**Begrundelse:**
Migræne har den stærkeste evidens blandt de forudsagte indikationer: flere fase 3-forsøg og et publiceret randomiseret, dobbeltblindet forsøg mod propranolol, understøttet af en plausibel mekanisme (natriumkanaler, CRMP2/CGRP). Evidensen hviler dog på få sammenlignende studier uden uafhængig replikation, og den placebokontrollerede fase 2-undersøgelse har ingen opsummerede resultater.

**For at komme videre kræves:**
- Hentning og vurdering af resultaterne fra NCT00440518 (fase 2, placebokontrolleret) og NCT05851781/NCT06243692
- Uafhængig replikation og et placebokontrolleret bekræftende forsøg
- Gennemgang af produktresuméet for advarsler og kontraindikationer (manglende i de indsamlede data), især vedrørende hjerteledning og hjerterytme
- Afklaring af godkendt indikation og dosering for det danske præparat (indikationstekst mangler)
- Data om virkningsmekanisme fra DrugBank
- Vurdering af, om de ikke-orale formuleringer (infusionsvæske) er relevante for profylaktisk migrænebehandling, da en oral formulering sandsynligvis er mere hensigtsmæssig; rutekompatibilitet er ikke vurderet

**Øvrige forudsagte indikationer (kort):**
- Manisk bipolar lidelse (L3, forskningsspørgsmål): kun retrospektive og små observationelle studier samt et neutropenisignal.
- Myofasciale smerter (L2, forskningsspørgsmål): ét afsluttet fase 2-forsøg (NCT00401830, fibromyalgi, n=159), men uden tilgængelige resultater.
- Tourettes syndrom, trichotillomani, nefrogent syndrom med uhensigtsmæssig antidiurese, søvnløshed, obsessiv-kompulsiv lidelse og papillær konjunktivitis: ingen understøttende evidens (Hold). For Tourettes syndrom peger litteraturen på, at antiepileptika kan fremkalde tics, hvilket er et sikkerhedssignal.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Lacosamide Oral Solution (lacosamide) prescribing information, AvKARE](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b10986e-0809-b6d1-e063-6394a90a5738) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

