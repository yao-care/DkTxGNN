---
layout: default
title: Metoclopramide
parent: Kun modelforudsigelse (L5)
nav_order: 542
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "metoclopramide"
predicted_indications: ["gastroduodenitis", "peptic ulcer perforation"]
description: "Metoclopramide: forudsagt ny indikation Gastroduodenitis (evidensniveau L5). I Danmark, markedsføringstilladelser: 11 (gyldige: 11)"
---

# Metoclopramide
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

## Metoclopramide: Gastroduodenitis
{: .text-alpha }

## Resumé

Metoclopramid er et prokinetisk middel, som oprindeligt bruges ved gastroøsofageal reflukssygdom og øsofagitis.
TxGNN-modellen forudsiger, at det kan have effekt ved **gastroduodenitis**,
men evidensen er svag: der er **1 klinisk forsøg** (indirekte relevans) og kun **få relevante publikationer**, som primært handler om endoskopisk visualisering og ikke om sårheling.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Gastroduodenitis |
| TxGNN-forudsigelsesscore | 0.9990 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 11 af 11) |
| Antal markedsføringstilladelser | 11 (gyldige: 11) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Metoclopramide (uofficiel oversættelse): »Metoclopramid stimulerer motiliteten i den øvre del af mave-tarm-kanalen uden at stimulere ventrikel-, galde- eller pankreassekretionen. Den nøjagtige virkningsmekanisme for metoclopramid ved behandling af gastroøsofageal refluks og akut og recidiverende diabetisk gastroparese er ikke fuldt fastlagt.« Engelsk originaltekst: "Metoclopramide stimulates motility of the upper gastrointestinal tract without stimulating gastric, biliary, or pancreatic secretions. The exact mechanism of action of metoclopramide in the treatment of gastroesophageal reflux and acute and recurrent diabetic gastroparesis has not been fully established." ([DailyMed: Reglan (metoclopramide hydrochloride) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de55c133-eb08-4a35-91a2-5dc093027397), version af 2026-02-09; hentet 2026-11-19). Ud fra den kendte farmakologi er metoclopramid en dopamin D2-antagonist og 5-HT4-agonist, som øger mavesækkens tømning og motiliteten i den øvre mave-tarm-kanal.

Den oprindelige indikation (reflux og øsofagitis) og gastroduodenitis hører begge til de øvre gastrointestinale sygdomme. Scoren kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Metoclopramid har dog hverken syrehæmmende eller slimhindebeskyttende effekt og adresserer ikke sygdommens patofysiologi (syre, *H. pylori*, NSAID-skade).

Den eneste kliniske sammenhæng er brug som prokinetisk præmedicinering før endoskopi ved øvre GI-blødning. Her er målet bedre visualisering, ikke behandling af såret. Et enkelt dyreforsøg (rotter, 1989) antyder en sårbeskyttende effekt, men det kan ikke overføres direkte til mennesker.

Samme billede gælder for de øvrige forudsigelser (gastroduodenitis, peptisk mavesår, gastrojejunalt sår, perforeret mavesår): evidensen er enten indirekte eller helt fraværende. Ved perforeret mavesår er der ingen plausibel mekanisme, og prokinetisk stimulation er generelt uønsket.

---

## Klinisk evidens

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedresultater |
|---------|------|------|------|---------|
| [NCT05746377](https://clinicaltrials.gov/study/NCT05746377) | Fase 4 | Ukendt | 60 | Dobbeltblindet randomiseret forsøg med metoclopramid som præmedicinering ved øvre GI-blødning; undersøger behov for gentagen endoskopi og visualisering, ikke sårheling |

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [42259699](https://pubmed.ncbi.nlm.nih.gov/42259699/) | 2026 | RCT | Rev Gastroenterol Mex | Højdosis metoclopramid vs. placebo til visualisering ved endoskopi ved akut øvre GI-blødning; effekten er omdiskuteret |
| [38059896](https://pubmed.ncbi.nlm.nih.gov/38059896/) | 2024 | RCT (dobbeltblindet) | Am J Gastroenterol | Intravenøs metoclopramid til gastrisk visualisering ved aktiv øvre GI-blødning |
| [42127996](https://pubmed.ncbi.nlm.nih.gov/42127996/) | 2026 | Retningslinje | Endoscopy | ESGE-retningslinje om endoskopisk håndtering af blødende mavesår; relevans for metoclopramid sandsynligvis begrænset til præ-endoskopisk brug |
| [786607](https://pubmed.ncbi.nlm.nih.gov/786607/) | 1976 | Review | Drugs | Farmakologi og klinisk brug af metoclopramid, herunder lettelse af akut endoskopi ved øvre GI-blødning |
| [6336644](https://pubmed.ncbi.nlm.nih.gov/6336644/) | 1983 | Review | Ann Intern Med | Farmakologi og kliniske anvendelser af metoclopramid |
| [8095331](https://pubmed.ncbi.nlm.nih.gov/8095331/) | 1993 | Review | Postgrad Med | Behandlingsstrategier ved refraktære peptiske læsioner og refluksøsofagitis |
| [2730234](https://pubmed.ncbi.nlm.nih.gov/2730234/) | 1989 | Dyreforsøg | Arch Int Pharmacodyn Ther | Sårbeskyttende og antisekretorisk effekt af metoclopramid hos rotter |
| [7886398](https://pubmed.ncbi.nlm.nih.gov/7886398/) | 1994 | Klinisk fysiologisk studie | Scand J Gastroenterol | Effekt af cisaprid og metoclopramid på antroduodenal motilitet hos mennesker |
| [12825960](https://pubmed.ncbi.nlm.nih.gov/12825960/) | 2003 | Review | Drugs | Diabetisk gastroparese |
| [15259526](https://pubmed.ncbi.nlm.nih.gov/15259526/) | 2004 | Review | Am Fam Physician | Evaluering og behandling af non-ulcus dyspepsi |

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28105682815 | Metoclopramide "Accord" | tabletter | METOCLOPRAMIDHYDROCHLORID | Gyldig |
| 28106960823 | Metoclopramide "G.L. Pharma" | injektionsvæske, opløsning | Metoclopramidhydrochloridmonohydrat | Gyldig |
| 28107021323 | Metoclopramide "Medical Valley" | filmovertrukne tabletter | Metoclopramidhydrochloridmonohydrat | Gyldig |
| 28107195924 | Metoclopramide "Noridem" | injektionsvæske, opløsning | Metoclopramidhydrochloridmonohydrat | Gyldig |
| 28105221113 | Metoclopramide "Orifarm" | tabletter | METOCLOPRAMIDHYDROCHLORID | Gyldig |

Tabellen viser 5 af 11 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

Dataene indeholder desuden 5 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet), som ikke er medtaget i tabellen eller i antallet ovenfor.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

Advarsler og kontraindikationer fra produktresuméet var ikke tilgængelige i de indsamlede data. Følgende er hentet fra videnbasen og drug-interaktionsdatabasen og bør ikke betragtes som mærkningstekst.

- **Sygdomme, hvor videnbasen angiver kontraindikation:** epilepsi, hypertension, fæokromocytom/paragangliom, porfyri, Parkinsons sygdom og parkinsonisme, tardiv dyskinesi, dystoni, malignt neuroleptikasyndrom, aktivt mavesår, levercirrose, nedsat nyrefunktion, angst- og neurotiske lidelser, methæmoglobinæmi (reduktasemangel) samt visse tumorer (bl.a. binyre, hjerte, tyndtarm).
- **Lægemiddelinteraktioner:** 903 interaktioner er registreret. Blandt de viste er **tramadol** og **amisulprid** klassificeret som alvorlige (Major). Mange øvrige er moderate, bl.a. opioider (fentanyl, codein, dihydrocodein), alkohol, alprazolam, amitriptylin, amantadin og sederende antihistaminer.

Bemærk, at "aktivt mavesår" optræder blandt kontraindikationerne i videnbasen, hvilket i sig selv taler imod en ny indikation i denne retning og bør afklares mod produktresuméet.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Den høje TxGNN-score kommer fra TxGNN-modellen (deep learning) og afspejler sandsynligvis ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens eller en reel terapeutisk effekt på gastroduodenitis. Der findes ingen kliniske data for sårheling, mekanismen mangler, og det eneste kliniske spor (visualisering før endoskopi) er en procedureunderstøttende brug, ikke behandling.

**For at komme videre kræves:**
- Produktresumé fra Lægemiddelstyrelsen med advarsler og kontraindikationer (blokerende datamangel for sikkerhedsscreening)
- Data om virkningsmekanisme (f.eks. fra DrugBank)
- Kontrollerede studier med sårheling som endepunkt, hvis hypotesen skal forfølges
- Afklaring af, om anvendelsen før endoskopi ved øvre GI-blødning bør vurderes som en separat, procedurerelateret indikation

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Reglan (metoclopramide hydrochloride) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de55c133-eb08-4a35-91a2-5dc093027397) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

