---
layout: default
title: Etravirine
parent: Kun modelforudsigelse (L5)
nav_order: 339
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "etravirine"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "fibroma of prostate", "Brenner tumor", "benign reproductive system neoplasm", "benign prostate phyllodes tumor", "obsolete familial combined hyperlipidemia"]
description: "Etravirine: forudsagt ny indikation Feline acquired immunodeficiency syndrome (evidensniveau L5). I Danmark, markedsføringstilladelser: 3 (gyldige: 3)"
---

# Etravirine
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **8** stk.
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

## Etravirine: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## Resumé i én sætning

Etravirin er en non-nukleosid revers transkriptase-hæmmer (NNRTI), som oprindeligt anvendes til behandling af **HIV-infektion og AIDS**.
TxGNN-modellen forudsiger, at lægemidlet kan have effekt på **felint erhvervet immundefektsyndrom** (kattens AIDS-lignende sygdom).
Der er dog **ingen kliniske forsøg** og **ingen publikationer**, der direkte understøtter denne forudsigelse. Den hviler udelukkende på modelforudsigelse.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Feline acquired immunodeficiency syndrome |
| TxGNN-forudsigelsesscore | 0.9998 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 3 af 3) |
| Antal markedsføringstilladelser | 3 (gyldige: 3) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen rimelig?

Etravirin hæmmer HIV-1's revers transkriptase og forhindrer dermed virussets omdannelse af RNA til DNA. Ifølge afsnittene »Mechanism of Action« og »Microbiology« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Etravirine (uofficiel oversættelse): »Etravirin er et antiretroviralt lægemiddel. […] Etravirin er en NNRTI af HIV-1. Etravirin bindes direkte til revers transkriptase (RT) og blokerer de RNA-afhængige og DNA-afhængige DNA-polymeraseaktiviteter ved at forårsage en forstyrrelse af enzymets katalytiske site. Etravirin hæmmer ikke de humane DNA-polymeraser α, β og γ.« Engelsk originaltekst: "Etravirine is an antiretroviral drug. […] Etravirine is an NNRTI of HIV-1. Etravirine binds directly to reverse transcriptase (RT) and blocks the RNA-dependent and DNA-dependent DNA polymerase activities by causing a disruption of the enzyme's catalytic site. Etravirine does not inhibit the human DNA polymerases α, β, and γ." ([DailyMed: Intelence (etravirine) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a9cbc29-9f15-4b24-8d86-206b82887f3d), version af 2023-08-15; hentet 2026-11-19).

Felint immundefektvirus (FIV) er ligesom HIV et lentivirus, og forbindelsen mellem de to sygdomme er den sandsynlige forklaring på den høje score. Den høje score afspejler sandsynligvis primært nærhed til HIV/AIDS i videnbasens netværk.

Mekanismen er imidlertid svag: FIV's revers transkriptase er generelt mindre følsom over for NNRTI'er. Forbindelsen er derfor kun plausibel på grund af ligheden mellem lentivirus. Indikationen er desuden veterinær og er ikke et humant behandlingsbehov.

**Andre forudsagte indikationer** (i rækkefølge efter score) har samme eller svagere støtte:
- **Simian immundefektvirusinfektion** (L4): kun ét indirekte preklinisk studie (PMID 26529558). SIV er, som HIV-2, naturligt resistent over for mange NNRTI'er.
- **AIDS-relateret kompleks** og **kongenit HIV** (L4): ligger inden for den eksisterende HIV-indikation og er derfor ikke ægte repurposing. For kongenit HIV foreligger en case-rapport om etravirin under graviditet (PMID 20587860), som er relevant for sikkerhedsvurdering, men ikke for behandling af infektion hos spædbørn.
- Benigne tumorer (prostatafibrom, Brennertumor, benigne reproduktive neoplasmer, benign prostata-phyllodes-tumor), en neuroudviklingsforstyrrelse og en forældet diagnose for familiær kombineret hyperlipidæmi: ingen plausibel mekanisme og ingen evidens. Forudsigelserne stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

---

## Evidens fra kliniske forsøg

Der er aktuelt ikke registreret relaterede kliniske forsøg for den forudsagte indikation.

---

## Evidens fra litteraturen

For den primære forudsigelse (felint erhvervet immundefektsyndrom) foreligger der ingen litteratur. Nedenfor er den litteratur, der er fundet for de øvrige forudsagte indikationer, og den er alene indirekte evidens.

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [20587860](https://pubmed.ncbi.nlm.nih.gov/20587860/) | 2010 | Case-serie/observationel | Antiviral Therapy | To tilfælde med brug af darunavir og etravirin, med eller uden raltegravir, hos gravide med omfattende behandlingserfaring (kongenit HIV) |
| [19290032](https://pubmed.ncbi.nlm.nih.gov/19290032/) | 2009 | Kohorte | AIDS Reviews | Risikofaktorer for gastrointestinale bivirkninger hos HIV-patienter, behandlede og ubehandlede (AIDS-relateret kompleks) |
| [27067022](https://pubmed.ncbi.nlm.nih.gov/27067022/) | 2016 | In vitro/resistensstudie | AIDS Research and Human Retroviruses | Nye mutationer (L228I og Y232H) i HIV-1 CRF08_BC giver NNRTI-resistens i kombinationsmønster (AIDS-relateret kompleks) |
| [26529558](https://pubmed.ncbi.nlm.nih.gov/26529558/) | 2015 | Præklinisk/in vitro | Molecular Pharmaceutics | Nanopartikelbaserede antiretrovirale kombinationer og synergistisk hæmning af HIV-overførsel (SIV-infektion; indirekte) |

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28104197907 | Intelence | tabletter | Etravirin | Gyldig |
| 28104753210 | Intelence | tabletter | Etravirin | Gyldig |
| 28104975911 | Intelence | tabletter | Etravirin | Gyldig |

Tabellen viser alle 3 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

Indehaver: Janssen-Cilag International NV. Status: gyldig. Administrationsvej: oral.

---

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner**: Der er identificeret 245 mulige interaktioner. Blandt de fundne er der overvejende interaktioner af moderat grad, fx med:
  - Protonpumpehæmmere: omeprazol, rabeprazol
  - Kortikosteroider: hydrocortison, dexamethason, betamethason, triamcinolon
  - Antidiabetika: pioglitazon, glimepirid, chlorpropamid, saxagliptin, linagliptin
  - Clarithromycin, metronidazol, cimetidin, aprepitant, dronabinol, eliglustat, naldemedin, naloxegol
  - Ranitidin er en interaktion af mindre betydning.
- **Kontraindikationer fra videngrafen** (ikke fra produktresuméet): kronisk hepatitis C-virusinfektion, hepatitis C-virusinfektion, kronisk hepatitis B-virusinfektion, perifer nervesygdom og perifer neuropati. Disse skal fortolkes med forsigtighed, da de ikke stammer fra den godkendte produktinformation.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige oplysninger om advarsler og kontraindikationer.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Den forudsagte indikation, felint erhvervet immundefektsyndrom, er kun understøttet af en modelforudsigelse (L5) uden kliniske forsøg eller litteratur. Mekanismen er svag, da FIV's revers transkriptase er mindre følsom over for NNRTI'er, og indikationen er veterinær uden humant behandlingsbehov. Ingen af de øvrige forudsagte indikationer har tilstrækkelig evidens til at ændre beslutningen.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA) fra DrugBank
- Advarsler og kontraindikationer fra det danske produktresumé (SmPC) fra Lægemiddelstyrelsen, som mangler og blokerer sikkerhedsscreening
- Direkte prækliniske data (fx enzymhæmning eller cellebaseret aktivitet mod FIV) før yderligere vurdering
- Afklaring af, om en veterinær indikation overhovedet er relevant for en humanmedicinsk repurposing-vurdering

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Intelence (etravirine) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a9cbc29-9f15-4b24-8d86-206b82887f3d) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

