---
layout: default
title: Rocuronium
parent: Kun modelforudsigelse (L5)
nav_order: 732
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Rocuronium: forudsagt ny indikation Migræne (migraine disorder) (evidensniveau L5). Oprindelig indikation: Ikke angivet i de data…"
monitor_inn: "rocuronium"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "cauda equina syndrome", "atrophoderma vermiculata", "ulerythema ophryogenesis", "obsolete neurogenic bladder (disease)", "irritable bowel syndrome", "sciatic neuropathy", "headache disorder"]
---

# Rocuronium
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **9** stk.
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

## Rocuronium: Fra neuromuskulær blokade til migræne
{: .text-alpha }

## Resumé i én sætning

Rocuronium er et ikke-depolariserende neuromuskulært blokerende middel, som er godkendt i Danmark som injektionsvæske. Det bruges typisk som hjælpemiddel ved anæstesi. TxGNN-modellen forudsiger, at det kan have effekt ved **migræne**, men denne forudsigelse understøttes kun af **1 klinisk studie** uden relevans for indikationen og **ingen publikationer** om migræne. Forudsigelsen skal derfor betragtes som rent modelbaseret.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de data, der er indsamlet til denne rapport (godkendt indikationstekst for det danske produkt er tom) |
| Forudsagt ny indikation | Migræne (migraine disorder) |
| TxGNN-forudsigelsesscore | 0,9990 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 4 af 5) |
| Antal markedsføringstilladelser | 5 (gyldige: 4) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse (ikke) rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Rocuronium (uofficiel oversættelse): »Rocuroniumbromid injektionsvæske er et non-depolariserende neuromuskulært blokerende middel med en hurtig til intermediær indsættende virkning afhængigt af dosis og en intermediær virkningsvarighed. Det virker ved at konkurrere om kolinerge receptorer i den motoriske endeplade.« Engelsk originaltekst: "Rocuronium bromide injection is a nondepolarizing neuromuscular blocking agent with a rapid to intermediate onset depending on dose and intermediate duration. It acts by competing for cholinergic receptors at the motor end-plate." ([DailyMed: rocuronium bromide prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a18fce42-0f3d-4354-845e-57c37ac3a147), version af 2026-10-01; hentet 2026-11-19). Rocuronium er dog kendt som en kompetitiv antagonist ved nikotinerge acetylcholinreceptorer på den motoriske endeplade, hvilket hæmmer neuromuskulær transmission i skeletmuskulatur.

Der kendes ingen mekanisme, hvorved dette kan påvirke migrænens patofysiologi, f.eks. CGRP-signalering, trigeminovaskulær aktivering eller cortical spreading depression. Den høje TxGNN-score kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

Botulinumtoksin, som også hæmmer neuromuskulær transmission, bruges ved kronisk migræne. Det virker imidlertid via præsynaptisk hæmning af acetylcholinfrigivelse og modulering af nociceptorer, og denne effekt kan ikke overføres til en postsynaptisk blokker som rocuronium.

Øvrige forudsigelser i modellen (migræne med hjernestammeaura, cauda equina-syndrom, irritabel tyktarm, iskiasneuropati, hovedpine m.fl.) mangler ligeledes plausibel mekanisme og dokumentation.

---

## Klinisk evidens

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedresultater |
|---------|------|------|------|---------|
| [NCT01431326](https://clinicaltrials.gov/study/NCT01431326) | Ikke relevant (N/A) | Afsluttet | 3520 | Farmakokinetikstudie af underbelyste lægemidler givet til børn som standardbehandling. Ikke designet til at undersøge effekt ved migræne; rocuronium indgår kun som anæstesihjælpemiddel. Ingen indikationsspecifik evidens. |

---

## Litteraturevidens

Der foreligger ingen litteratur om rocuronium ved migræne. Den eneste litteratur, der er knyttet til den nærtstående forudsigelse "hovedpine", er anført nedenfor og er ikke evidens for terapeutisk effekt.

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [23812022](https://pubmed.ncbi.nlm.nih.gov/23812022/) | 2014 | Klinisk studie | The Journal of ECT | Sammenligning af succinylcholin og rocuronium-sugammadex med hensyn til myalgi og hovedpine efter elektrokonvulsiv behandling. Hovedpine er her en bivirkning, ikke et behandlingsmål. |
| [24196089](https://pubmed.ncbi.nlm.nih.gov/24196089/) | 2013 | Case report | Pediatric Emergency Care | Hurtig sekvensintubation hos et barn med forhøjet intrakranielt tryk og aspirationsrisiko. Ingen relevans for migræne. |

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28104140607 | Rocuronium "Fresenius Kabi" | injektions-/infusionsvæske, opløsning | ROCURONIUMBROMID | Gyldig |
| 28104140507 | Rocuronium "Hameln" | injektions-/infusionsvæske, opløsning | ROCURONIUMBROMID | Gyldig |
| 28106746622 | Rocuronium bromide "Aguettant" | injektionsvæske, opløsning i fyldt injektionssprøjte | ROCURONIUMBROMID | Gyldig |
| 28107194624 | Rocuronium bromide "Noridem" | injektions-/infusionsvæske, opløsning | ROCURONIUMBROMID | Gyldig |
| 28106623721 | Rocuronium bromide "Accord" | injektionsvæske, opløsning i fyldt injektionssprøjte | ROCURONIUMBROMID | Afregistreret |

Tabellen viser alle 5 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsmæssige overvejelser

Der er ikke tilgængelige data om advarsler eller kontraindikationer fra produktresuméet. Der er heller ikke registreret kontraindikationer i vidensgrafen.

**Lægemiddelinteraktioner:** Der er identificeret i alt 114 interaktioner, hvoraf et udvalg er vist her:

- **Alvorlige (Major):** paromomycin, kanamycin, neomycin
- **Moderate:** doxycyclin, tetracyclin, minocyclin, vancomycin, amphotericin B, magnesiumsulfat, magnesiumchlorid, mannitol, metoclopramid, hydrocortison, dexamethason, betamethason, triamcinolon, prednison, neomycin (topisk)
- **Milde (Minor):** ranitidin

Derudover bør godkendt produktresumé (SmPC) konsulteres for fuldstændige sikkerhedsoplysninger. Systemisk neuromuskulær blokade medfører risiko for respirationslammelse og kræver kontrolleret anvendelse med mulighed for ventilation.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende modelbaseret (evidensniveau L5) og mangler både biologisk rationale og klinisk dokumentation. Det eneste tilknyttede studie er et generelt farmakokinetikstudie uden relation til migræne. En systemisk neuromuskulær blokker vil desuden indebære uacceptabel risiko for respirationslammelse ved en kronisk, ikke-livstruende tilstand.

**For at komme videre kræves:**
- Data om virkningsmekanisme (MOA) fra DrugBank
- Produktresumé (SmPC) med advarsler og kontraindikationer fra Lægemiddelstyrelsen
- Prækliniske eller mekanistiske data, som kan understøtte en sammenhæng med migræne
- Afklaring af, om der findes et realistisk administrationsrationale, da lægemidlet kun foreligger som injektion

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: rocuronium bromide prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a18fce42-0f3d-4354-845e-57c37ac3a147) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

