---
layout: default
title: Mepolizumab
parent: Kun modelforudsigelse (L5)
nav_order: 530
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Mepolizumab"
predicted_indications: ["thrombocytopenia due to immune destruction", "primary release disorder of platelets", "pseudo-von Willebrand disease", "autoimmune thrombocytopenic", "Glanzmann thrombasthenia"]
description: "Mepolizumab: forudsagt ny indikation Trombocytopeni forårsaget af immunmedieret destruktion (thrombocytopenia due to immune destruction) (evidensniveau L5). Oprindelig indikation: Ikke registreret i …"
---

# Mepolizumab
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **5** stk.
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

## Mepolizumab: Trombocytopeni forårsaget af immunmedieret destruktion (thrombocytopenia due to immune destruction)
{: .text-alpha }

## Resumé i en sætning

Mepolizumab er et antistof mod interleukin-5 (IL-5), som i videnskabelige videnbaser er knyttet til eosinofil pneumoni og pulmonal eosinofili.
TxGNN-modellen forudsiger, at det kan have effekt ved **trombocytopeni forårsaget af immunmedieret destruktion**.
Evidensen er meget svag: **0 kliniske forsøg** og **1 publikation** (en enkelt case report).

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Trombocytopeni forårsaget af immunmedieret destruktion (thrombocytopenia due to immune destruction) |
| TxGNN-prædiktionsscore | 0.9966 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 4 af 4) |
| Antal markedsføringstilladelser | 4 (gyldige: 4) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Mepolizumab (uofficiel oversættelse): »Mepolizumab er en IL-5-antagonist (IgG1 kappa). IL-5 er det vigtigste cytokin, der er ansvarligt for eosinofilers vækst og differentiering, rekruttering, aktivering og overlevelse. Mepolizumab bindes til IL-5 med en dissociationskonstant på 100 pM og hæmmer IL-5's bioaktivitet ved at blokere dets binding til alfakæden i IL-5-receptorkomplekset, som udtrykkes på eosinofilernes celleoverflade.« Engelsk originaltekst: "Mepolizumab is an IL-5 antagonist (IgG1 kappa). IL-5 is the major cytokine responsible for the growth and differentiation, recruitment, activation, and survival of eosinophils. Mepolizumab binds to IL-5 with a dissociation constant of 100 pM, inhibiting the bioactivity of IL-5 by blocking its binding to the alpha chain of the IL-5 receptor complex expressed on the eosinophil cell surface." ([DailyMed: Nucala (mepolizumab) prescribing information, GlaxoSmithKline LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fefb887c-e4ac-431e-8893-e9d1a5a63fea), version af 2025-08-06; hentet 2026-11-19). Mepolizumab er dog kendt som et monoklonalt anti-IL-5-antistof, der nedsætter antallet af eosinofile granulocytter. Det er den biologiske baggrund for den oprindelige anvendelse ved eosinofile lungesygdomme.

Den eneste støtte for den nye indikation er en case report fra 2018. Her forsvandt en steroidresistent hypereosinofil immunforstyrrelse under behandling med mepolizumab sammen med anden behandling, og en samtidig trombotisk mikroangiopati blev bedre. Det antyder en mulig, indirekte sammenhæng, hvor eosinofildrevet immundysregulering bidrager til immunmedierede cytopenier.

Der er imidlertid ingen etableret mekanisme, der forbinder IL-5-blokade med antistofmedieret nedbrydning af blodplader. Den høje score (0,9966) er en beregnet forudsigelse og ikke klinisk validering.

Modellen foreslog også andre blodpladerelaterede tilstande, men de har endnu svagere støtte:
- **Primær frigivelsesforstyrrelse af blodplader** (score 0,9961): kun et review fra 2010 om hypereosinofilt syndrom, som ikke omhandler blodpladesygdomme.
- **Pseudo-von Willebrand sygdom** (0.9944), **autoimmun trombocytopeni** (0.9933) og **Glanzmanns trombasteni** (0.9928): ingen forsøg eller litteratur, og ingen plausibel rolle for IL-5-hæmning.

---

## Evidens fra kliniske forsøg

Der er for øjeblikket ikke registreret relaterede kliniske forsøg.

---

## Evidens fra litteraturen

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [28648630](https://pubmed.ncbi.nlm.nih.gov/28648630/) | 2018 | Case report | Blood Cells, Molecules & Diseases | Steroidresistent hypereosinofil immunforstyrrelse forsvandt med mepolizumab og samtidig behandling, og en blandet trombotisk mikroangiopati blev bedre. |

Til den næstmest forudsagte tilstand (primær frigivelsesforstyrrelse af blodplader) findes kun et review fra 2010 om behandling af hypereosinofilt syndrom, herunder mepolizumab ([20565230](https://pubmed.ncbi.nlm.nih.gov/20565230/)). Det omhandler ikke blodpladesygdomme direkte.

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106177118 | Nucala | injektionsvæske, opløsning i fyldt injektionssprøjte | Mepolizumab | Gyldig |
| 28106619921 | Nucala | injektionsvæske, opløsning i fyldt injektionssprøjte | Mepolizumab | Gyldig |
| 28106317819 | Nucala | injektionsvæske, opløsning i fyldt pen | Mepolizumab | Gyldig |
| 28105526714 | Nucala | pulver til injektionsvæske, opløsning | Mepolizumab | Gyldig |

Tabellen viser alle 4 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger. Der blev ikke fundet interaktioner i de data, der er indsamlet til denne rapport.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Støtten består af en enkelt case report og en computerbaseret forudsigelse uden kliniske forsøg. Der er ingen kendt mekanisme, der forbinder IL-5-hæmning med immunmedieret trombocytopeni.

**For at komme videre kræves:**
- Data om virkningsmekanismen (MOA) fra DrugBank
- Sikkerhedsoplysninger (advarsler og kontraindikationer) fra produktresuméet hos Lægemiddelstyrelsen
- Præklinisk eller mekanistisk evidens for, at eosinofiler eller IL-5 spiller en rolle ved immunmedieret trombocytopeni
- Systematisk litteratursøgning og, hvis den er positiv, kontrollerede kliniske studier i veldefinerede patientgrupper

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Nucala (mepolizumab) prescribing information, GlaxoSmithKline LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fefb887c-e4ac-431e-8893-e9d1a5a63fea) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

