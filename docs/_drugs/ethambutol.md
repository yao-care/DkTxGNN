---
layout: default
title: Ethambutol
parent: Kun modelforudsigelse (L5)
nav_order: 331
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Ethambutol: forudsagt ny indikation Epiglottitis (evidensniveau L5). Oprindelig indikation: Pulmonal tuberkulose"
monitor_inn: "ethambutol"
predicted_indications: ["epiglottitis", "laryngitis", "meningococcal infection", "peritonitis", "infectious otitis media"]
---

# Ethambutol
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

## Ethambutol: Fra pulmonal tuberkulose til epiglottitis
{: .text-alpha }

## Resumé i én sætning

Ethambutol er et førstevalgsmiddel mod tuberkulose og bruges oprindeligt til behandling af lungetuberkulose.
TxGNN-modellen forudsiger, at det kan have effekt mod **epiglottitis**, men der er **ingen registrerede kliniske forsøg** og kun **1 publikation** (en retrospektiv case-serie om larynxtuberkulose), så evidensen er meget svag.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Pulmonal tuberkulose |
| Forudsagt ny indikation | Epiglottitis |
| TxGNN-forudsigelsesscore | 0,9990 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 4 af 4) |
| Antal markedsføringstilladelser | 4 (gyldige: 4) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig (eller ej)?

Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Ethambutol (uofficiel oversættelse): »Arabinosyltransferase A-hæmmer«. Engelsk originaltekst: "Arabinosyltransferase A inhibitor" ([ChEMBL CHEMBL3140361 (ethambutol hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3140361), CC BY-SA 3.0; hentet 2026-12-01). Ethambutol er dog kendt som et antituberkuløst middel, der hæmmer mykobakteriers arabinosyltransferaser (embB) og dermed forstyrrer syntesen af arabinogalactan i cellevæggen.

Den eneste tilknyttede litteratur handler om larynxtuberkulose, som kan involvere epiglottis. Koblingen afspejler dermed tuberkuløs infektion i de øvre luftveje og ikke typisk akut epiglottitis, som oftest skyldes *Haemophilus influenzae* eller andre bakterier, som ethambutol ikke forventes at virke mod. Den høje TxGNN-score stammer sandsynligvis fra det fælles tuberkulose-relaterede netværk og er ikke uafhængig evidens.

---

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [2806495](https://pubmed.ncbi.nlm.nih.gov/2806495/) | 1989 | Case-serie (retrospektiv) | Eur Respir J | 41 tilfælde af larynxtuberkulose (1975–1985); epiglottis var et af de hyppigst angrebne steder. Patienterne blev behandlet med bl.a. isoniazid, rifampicin og ethambutol. |

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28101818896 | Myambutol | tabletter | Ethambutolhydrochlorid | Gyldig |
| 28106464020 | Rifampar | filmovertrukne tabletter | Ethambutolhydrochlorid, ISONIAZID, PYRAZINAMIDUM, RIFAMPICIN | Gyldig |
| 28103451402 | Rimstar | filmovertrukne tabletter | Ethambutolhydrochlorid, ISONIAZID, PYRAZINAMIDUM, RIFAMPICIN | Gyldig |
| 28106186618 | Rimstar | filmovertrukne tabletter | Ethambutolhydrochlorid, ISONIAZID, PYRAZINAMIDUM, RIFAMPICIN | Gyldig |

Tabellen viser alle 4 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Cytotoksicitet

Ethambutol er et antibakterielt middel og ikke et antineoplastisk lægemiddel. Afsnittet er derfor udeladt.

---

## Sikkerhedsovervejelser

**Sygdomme, hvor lægemidlet er markeret som kontraindiceret i videnskabsgrafen (ikke fra produktresuméet):** nyresygdom, pyoureter, urinsyregigt, diabetisk retinopati, diabetisk grå stær og optisk neuritis.

**Lægemiddelinteraktioner:** 134 interaktioner er identificeret. Eksempler på moderate interaktioner:
- Metronidazol
- Picosulfat
- Naltrexon
- Rosuvastatin
- Simvastatin
- Tinidazol
- Aluminiumhydroxid

Der er desuden interaktioner med ukendt sværhedsgrad, bl.a. med protonpumpehæmmere (omeprazol, pantoprazol, lansoprazol), kortikosteroider (prednison, prednisolon, hydrocortison), vancomycin, morfin og sulfasalazin.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige oplysninger om advarsler og kontraindikationer.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Der findes ingen kliniske forsøg, og den eneste litteratur beskriver tuberkuløs involvering af larynx/epiglottis, hvilket er en manifestation af den eksisterende tuberkuloseindikation og ikke en ny indikation. Ethambutol forventes ikke at have effekt mod almindelig bakteriel epiglottitis.

**For at komme videre kræves følgende:**
- Detaljerede data om virkningsmekanisme (MOA)
- Advarsler og kontraindikationer fra produktresuméet fra Lægemiddelstyrelsen (manglende, og blokerende for sikkerhedsscreening)
- Præklinisk eller klinisk dokumentation for aktivitet mod ikke-mykobakterielle årsager til epiglottitis
- Vurdering af, om de øvrige forudsagte indikationer (laryngitis, meningokokinfektion, peritonitis, infektiøs otitis media) overhovedet udgør reelle nye indikationer. Ingen af dem har pt. støtte ud over tuberkulose-relateret litteratur eller ren modelforudsigelse.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra databasen ChEMBL | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [ChEMBL CHEMBL3140361 (ethambutol hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3140361) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

