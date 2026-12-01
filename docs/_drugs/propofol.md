---
layout: default
title: Propofol
parent: Høj evidens (L1-L2)
nav_order: 691
evidence_level: L2
indication_count: 5
last_modified_at: 2026-11-24
description: "Propofol: forudsagt ny indikation Migræne (migraine disorder) (evidensniveau L2). Oprindelig indikation: Ikke angivet i de indsamlede data (godkendelsesteksten er tom). Propo…"
monitor_inn: "PROPOFOL"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "Prinzmetal angina", "nephrogenic syndrome of inappropriate antidiuresis", "Tourette syndrome"]
---

# Propofol
{: .fs-9 }

Evidensniveau: **L2** | Forudsagte indikationer: **5** stk.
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

## Propofol: Fra generel anæstesi til migræne
{: .text-alpha }

## Resumé i en sætning

Propofol er et intravenøst narkosemiddel, der anvendes til bedøvelse og sedation. TxGNN-modellen forudsiger, at det kan have effekt ved **migræne** (migraine disorder), og dette understøttes af **3 kliniske forsøg** og **20 publikationer**, heriblandt flere randomiserede studier og systematiske reviews fra akutafdelinger.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de indsamlede data (godkendelsesteksten er tom). Propofol er kendt som intravenøst anæstesi- og sedationsmiddel. |
| Forudsagt ny indikation | Migræne (migraine disorder) |
| TxGNN-forudsigelsesscore | 0,9969 |
| Evidensniveau | L2 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 11 af 11) |
| Antal markedsføringstilladelser | 11 (gyldige: 11) |
| Anbefalet beslutning | Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger) |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Propofol (uofficiel oversættelse): »Virkningsmekanismen er, som for alle generelle anæstetika, dårligt forstået. Propofol menes dog at frembringe sine sederende/anæstetiske virkninger ved positiv modulering af den hæmmende funktion af neurotransmitteren GABA via de ligandstyrede GABA A -receptorer.« Engelsk originaltekst: "The mechanism of action, like all general anesthetics, is poorly understood. However, propofol is thought to produce its sedative/anesthetic effects by the positive modulation of the inhibitory function of the neurotransmitter GABA through the ligand-gated GABA A receptors." ([DailyMed: Diprivan (propofol) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e3105799-a4b6-f3f4-e6e2-b2b29bbdb538), version af 2025-09-11; hentet 2026-11-19). Ud fra den kendte farmakologi er propofol en positiv allosterisk modulator af GABA-A-receptoren. Den øgede GABA-erge hæmning kan dæmpe smertesignaler i det trigeminovaskulære system og den kortikale hyperexcitabilitet, som man mener spiller en rolle ved migræne.

Prækliniske data peger i samme retning: et derivat, propofolhemisuccinat, hæmmer kortikal spreading depression, som er den neurofysiologiske forklaring på migrænens aura (PMID 22390898). Det giver en plausibel mekanisme for en afkortende (abortiv) effekt ved refraktær migræne.

Forholdet mellem den oprindelige brug (anæstesi/sedation) og migræne er derfor primært mekanistisk og ikke baseret på ensartet indikation. Anvendelsen ved migræne sker i subanæstetiske lavdoser, typisk på akutafdelinger, hvor førstevalgsbehandling ikke har virket.

---

## Klinisk evidens

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedfund |
|---------|------|------|------|---------|
| [NCT01604785](https://clinicaltrials.gov/study/NCT01604785) | Fase 2/3 | Afsluttet | 74 | Lavdosis propofol som abortiv behandling af migræne hos børn på akutafdeling |
| [NCT02485418](https://clinicaltrials.gov/study/NCT02485418) | Ikke angivet (NA) | Afsluttet | 40 | Lavdosis propofolinfusion ved pædiatrisk migræne; undersøger effekt, sikre doser og effektens varighed |
| [NCT02492295](https://clinicaltrials.gov/study/NCT02492295) | Ikke angivet (NA) | Afbrudt | 12 | Lavdosis propofol hos voksne med svær refraktær migræne på akutafdeling; for lille til at vurdere effekt |

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [33070469](https://pubmed.ncbi.nlm.nih.gov/33070469/) | 2021 | RCT | Emerg Med Australas | Dobbeltblindet sammenligning af propofol og placebo ved akut migræne hos voksne på akutafdeling |
| [29456086](https://pubmed.ncbi.nlm.nih.gov/29456086/) | 2018 | RCT | J Emerg Med | Lavdosis propofol ved pædiatrisk migræne; potentielt kortere indlæggelsestid |
| [32705801](https://pubmed.ncbi.nlm.nih.gov/32705801/) | 2020 | Pilot-RCT | Emerg Med Australas | Propofol i sedationsdosis versus standardbehandling ved migræne på akutafdeling |
| [35573713](https://pubmed.ncbi.nlm.nih.gov/35573713/) | 2022 | RCT | Arch Acad Emerg Med | Sumatriptan plus propofol versus sumatriptan alene ved akut migræne |
| [35402989](https://pubmed.ncbi.nlm.nih.gov/35402989/) | 2022 | RCT | Arch Acad Emerg Med | Propofol plus granisetron versus propofol plus metoclopramid ved akut migræne |
| [31621134](https://pubmed.ncbi.nlm.nih.gov/31621134/) | 2020 | Systematisk review | Acad Emerg Med | Gennemgang af sikkerhed og effekt af propofol ved akut migræne på akutafdeling; begrænset evidens |
| [26790849](https://pubmed.ncbi.nlm.nih.gov/26790849/) | 2016 | Systematisk review | Headache | Kvalitativ gennemgang af akutbehandling af pædiatrisk migræne |
| [41321235](https://pubmed.ncbi.nlm.nih.gov/41321235/) | 2026 | Retningslinje | Headache | Opdatering af American Headache Societys retningslinje for parenteral akutbehandling af migræne |
| [39364614](https://pubmed.ncbi.nlm.nih.gov/39364614/) | 2024 | Systematisk review/netværksanalyse | Headache | Sammenligning af parenterale midler til at reducere tilbagefald efter akut migræne |
| [27454834](https://pubmed.ncbi.nlm.nih.gov/27454834/) | 2016 | Oversigtsartikel | Expert Rev Neurother | Propofol i subanæstetiske doser ved refraktær migræne |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28104629609 | Profast | injektions-/infusionsvæske, emulsion | Propofol | Gyldig |
| 28104629709 | Profast | injektions-/infusionsvæske, emulsion | Propofol | Gyldig |
| 28106567521 | Propofol "2care4" | injektions-/infusionsvæske, emulsion | Propofol | Gyldig |
| 28103114099 | Propofol "B. Braun" | injektions-/infusionsvæske, emulsion | Propofol | Gyldig |
| 28103294001 | Propofol "B. Braun" | injektions-/infusionsvæske, emulsion | Propofol | Gyldig |

Tabellen viser 5 af 11 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

Dataene indeholder desuden 5 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet), som ikke er medtaget i tabellen eller i antallet ovenfor.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Mulige kontraindikationer fra vidensgrafen (ikke produktresumétekst)**: Vidensgrafen (PrimeKG) markerer sygdomsrelationer for epilepsi, hypotension, respirationssvigt, intrakraniel arteriosklerose, arvelige lipidstofskifteforstyrrelser og familiær hyperlipidæmi. Disse skal verificeres mod produktresuméet.
- **Lægemiddelinteraktioner**: Der er identificeret 100 mulige interaktioner. Langt de fleste er af moderat grad, fx med morfin, opium, ondansetron, granisetron, dolasetron, clarithromycin, levofloxacin, cisapride, famotidin, loperamid og flere afføringsmidler. Interaktionen med metronidazol er af mindre grad.
- **Andre signaler**: To kasuistikker beskriver koronarspasme udløst eller afsløret under anæstesi med propofol, hvilket er et muligt sikkerhedssignal.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige oplysninger om advarsler og kontraindikationer, da disse ikke er tilgængelige i de indsamlede data.

---

## Øvrige forudsagte indikationer (kort)

| Forudsagt indikation | Score | Evidensniveau | Anbefaling |
|------|------|------|------|
| Migræne med hjernestammeaura | 0,9958 | L5 | Forskningsspørgsmål (evidensen er lånt fra migræne generelt) |
| Prinzmetal-angina | 0,9923 | L5 | Hold (kun kasuistikker om udløst koronarspasme, snarere et sikkerhedssignal) |
| Nefrogent syndrom med uhensigtsmæssig antidiurese | 0,9920 | L5 | Hold (ingen studier eller kendt mekanisme) |
| Tourettes syndrom | 0,9903 | L4 | Hold (propofol er kun anvendt som sedativum ved dyb hjernestimulation) |

---

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails**

**Begrundelse:**
Der foreligger et afsluttet fase 2/3-forsøg, flere RCT'er og systematiske reviews fra akutafdelinger samt en plausibel GABA-erg mekanisme, hvilket giver evidensniveau L2. Evidensen er dog overvejende fra små studier, hvoraf kun ét er registreret som fase 2/3, og propofol kræver intravenøs administration under overvågning.

**For at komme videre kræves:**
- Gennemgang af det danske produktresumé for advarsler og kontraindikationer (disse mangler i de indsamlede data)
- Afklaring af virkningsmekanisme (MOA) fra DrugBank
- Større, veldesignede fase 3-forsøg med fastlagte dosis- og overvågningsprotokoller
- Vurdering af administrationsvej og setting (akutafdeling med monitorering) og tilgængelighed i Danmark
- Særlig sikkerhedsvurdering hos patienter med hypotension, respirationsproblemer, epilepsi og koronar vasospasme

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Diprivan (propofol) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e3105799-a4b6-f3f4-e6e2-b2b29bbdb538) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

