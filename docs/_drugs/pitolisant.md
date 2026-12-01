---
layout: default
title: Pitolisant
parent: Kun modelforudsigelse (L5)
nav_order: 668
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Pitolisant: forudsagt ny indikation Insomni (evidensniveau L5). Oprindelig indikation: Narkolepsi (med eller uden katapleksi)"
monitor_inn: "PITOLISANT"
predicted_indications: ["insomnia (disease)", "attention deficit-hyperactivity disorder", "faciodigitogenital syndrome"]
---

# Pitolisant
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **3** stk.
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

## Pitolisant: Fra narkolepsi til insomni
{: .text-alpha }

## Et-sætnings-resumé

Pitolisant er en selektiv histamin H3-receptor-antagonist/invers agonist, oprindeligt anvendt til behandling af narkolepsi (med eller uden katapleksi).
TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **insomni**, men der er **0 registrerede kliniske forsøg** og **10 publikationer**, som alle handler om narkolepsi og obstruktiv søvnapnø og ikke om behandling af insomni.
Forudsigelsen bør derfor betragtes som et modelartefakt og ikke som et reelt terapeutisk signal.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Narkolepsi (med eller uden katapleksi) |
| Forudsagt ny indikation | Insomni |
| TxGNN-forudsigelsesscore | 0,9971 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 4 af 4) |
| Antal markedsføringstilladelser | 4 (gyldige: 4) |
| Anbefalet beslutning | Hold |

*Bemærk: Den godkendte indikationstekst for det danske produkt indgik ikke i de indsamlede data. Den oprindelige indikation er derfor hentet fra litteraturen og den tilgængelige viden om lægemidlet.*

---

## Hvorfor er denne forudsigelse (ikke) rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Pitolisant (uofficiel oversættelse): »Virkningsmekanismen for pitolisant ved udtalt søvnighed i dagtiden (EDS) eller kataplexi hos patienter på 6 år og derover med narkolepsi er uklar. Virkningen kan dog medieres gennem dets aktivitet som antagonist/invers agonist ved histamin-3 (H3)-receptorer.« Engelsk originaltekst: "The mechanism of action of pitolisant in excessive daytime sleepiness (EDS) or cataplexy in patients 6 years and older with narcolepsy is unclear. However, its efficacy could be mediated through its activity as an antagonist/inverse agonist at histamine-3 (H3) receptors." ([DailyMed: Wakix (pitolisant hydrochloride) prescribing information, Harmony Biosciences, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8daa5562-824e-476c-9652-26ceef3d4b0e), version af 2026-02-13; hentet 2026-11-19). Ud fra litteraturen er pitolisant en histamin H3-receptor-antagonist/invers agonist, som øger histaminerg neurotransmission i hjernen og dermed fremmer vågenhed.

Denne farmakologiske retning er stik modsat det, der kræves ved insomni. Insomni er en hyperarousal-lidelse, hvor et vågenhedsfremmende middel forventeligt vil forværre symptomerne. Insomni er faktisk en kendt bivirkning ved pitolisant. Den høje score (0,9971) stammer fra TxGNN-modellen (deep learning) og afspejler sandsynligvis ligheder, som modellen har lært mellem beslægtede sygdomme (insomni ligger tæt på narkolepsi), ikke et reelt behandlingssignal eller biologisk evidens.

Til sammenligning er to andre forudsigelser nævnt i datasættet:
- **ADHD (score 0,9936)**: H3-blokade øger frigivelsen af histamin, acetylcholin, noradrenalin og dopamin i præfrontal cortex, hvilket giver en plausibel mekanisme for bedre opmærksomhed. Evidensen er dog kun indirekte (reviews og præklinisk farmakologi), uden registrerede forsøg og uden ADHD-specifikke kliniske data for pitolisant. Evidensniveau L4, vurderet som forskningsspørgsmål.
- **Faciodigitogenitalt syndrom (score 0,9929)**: Ingen mekanistisk sammenhæng. Sygdommen skyldes FGD1-mutationer og påvirkning af Rho GTPase-signalering og kan ikke rimeligt moduleres af H3-antagonisme. Evidensniveau L5.

---

## Evidens fra kliniske forsøg

Der er aktuelt ingen relaterede kliniske forsøg registreret for insomni.

---

## Litteraturevidens

Nedenstående publikationer blev fundet, men ingen af dem undersøger pitolisant ved insomni.

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [36931805](https://pubmed.ncbi.nlm.nih.gov/36931805/) | 2023 | RCT (fase 3) | The Lancet Neurology | Sikkerhed og effekt af pitolisant hos børn ≥6 år med narkolepsi med eller uden katapleksi (placebokontrolleret) |
| [33121980](https://pubmed.ncbi.nlm.nih.gov/33121980/) | 2021 | RCT | Chest | Pitolisant ved resterende overdreven dagssøvnighed hos OSA-patienter i CPAP-behandling (ikke insomni) |
| [31917607](https://pubmed.ncbi.nlm.nih.gov/31917607/) | 2020 | RCT | Am J Respir Crit Care Med | Pitolisant mod dagssøvnighed ved obstruktiv søvnapnø hos patienter, der afviser CPAP (ikke insomni) |
| [36169322](https://pubmed.ncbi.nlm.nih.gov/36169322/) | 2022 | Kohorte (virkelige data) | Revista de Neurologia | WAKE-studiet: pitolisant ved type 1-narkolepsi uden respons på tidligere behandling |
| [41588264](https://pubmed.ncbi.nlm.nih.gov/41588264/) | 2026 | Kohorte (virkelige data) | Neurological Sciences | Virkelige data fra Kina: effekt og sikkerhed hos 40 børn med narkolepsi |
| [30214155](https://pubmed.ncbi.nlm.nih.gov/30214155/) | 2018 | Review | Drug Des Devel Ther | Profil af pitolisant ved narkolepsi: udvikling og plads i behandlingen |
| [34521328](https://pubmed.ncbi.nlm.nih.gov/34521328/) | 2022 | Review | Curr Neuropharmacol | Ændringer i det histaminerge system ved neuropsykiatriske lidelser og behandlingsmæssige konsekvenser |
| [34225942](https://pubmed.ncbi.nlm.nih.gov/34225942/) | 2021 | Review | Handb Clin Neurol | Histaminreceptorer, agonister og antagonister ved sundhed og sygdom |
| [42525367](https://pubmed.ncbi.nlm.nih.gov/42525367/) | 2026 | Review | Neurology and Therapy | Nuværende og kommende behandlinger af søvnforstyrrelser hos børn |
| [22356925](https://pubmed.ncbi.nlm.nih.gov/22356925/) | 2012 | Review | Clin Neuropharmacol | Pitolisant som alternativt stimulerende middel ved narkolepsi-katapleksi hos teenagere |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106364319 | Ozawade | filmovertrukne tabletter | Pitolisanthydrochlorid | Gyldig |
| 28106364219 | Ozawade | filmovertrukne tabletter | Pitolisanthydrochlorid | Gyldig |
| 28105769616 | Wakix | filmovertrukne tabletter | Pitolisant | Gyldig |
| 28105769516 | Wakix | filmovertrukne tabletter | Pitolisant | Gyldig |

Tabellen viser alle 4 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

**Lægemiddelinteraktioner:** Der blev identificeret 100 mulige interaktioner. Blandt de gennemgåede er følgende klassificeret som **alvorlige (Major)**:
- Bupropion
- Dolasetron

Blandt de **moderate** interaktioner er bl.a.: famotidin, cimetidin, hydrocortison, dexamethason, betamethason, budesonid, triamcinolon, metformin, loperamid, morphin, acetylsalicylsyre, clarithromycin, eliglustat, empagliflozin, methylnaltrexon, bisacodyl, picosulfat og polyethylenglycol (3350 med elektrolytter).

**Bemærk vedrørende insomni:** Insomni er en kendt bivirkning ved pitolisant, hvilket taler direkte imod anvendelse ved denne lidelse.

Yderligere information om advarsler og kontraindikationer findes i det godkendte produktresumé (SmPC).

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Pitolisant virker vågenhedsfremmende, og insomni er en kendt bivirkning, så en forudsigelse om effekt ved insomni er farmakologisk modstridende. Der findes ingen kliniske forsøg og ingen litteratur om insomni, og den høje score skyldes sandsynligvis grafnærhed. Evidensniveauet er L4.

**For at komme videre kræves følgende:**
- Produktresumé (SmPC) fra Lægemiddelstyrelsen med advarsler, kontraindikationer og godkendt indikationstekst
- Detaljerede data om virkningsmekanismen (MOA) fra DrugBank
- Hvis ADHD ønskes undersøgt som alternativ: præklinisk og eksplorativ klinisk dokumentation specifikt for pitolisant ved ADHD
- Faciodigitogenitalt syndrom bør ikke prioriteres uden en mekanistisk hypotese

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Wakix (pitolisant hydrochloride) prescribing information, Harmony Biosciences, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8daa5562-824e-476c-9652-26ceef3d4b0e) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

