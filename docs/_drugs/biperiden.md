---
layout: default
title: Biperiden
parent: Kun modelforudsigelse (L5)
nav_order: 120
evidence_level: L5
indication_count: 10
last_modified_at: 2026-12-23
description: "Biperiden: forudsagt ny indikation Rasmussen subakut encephalitis (evidensniveau L5). Oprindelig indikation: Parkinsons sygdom og beslægtede parkinsonistiske lidelser"
monitor_inn: "biperiden"
predicted_indications: ["Rasmussen subacute encephalitis", "myelitis", "PLA2G6-associated neurodegeneration", "transaldolase deficiency", "fructose-1,6-bisphosphatase deficiency", "progressive supranuclear palsy-corticobasal syndrome", "paralysis agitans, juvenile, of Hunt", "Lewy body dementia", "attention deficit-hyperactivity disorder", "X-linked intellectual disability-ataxia-apraxia syndrome"]
---

# Biperiden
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

## Biperiden: Fra Parkinsons sygdom til Rasmussen subakut encephalitis
{: .text-alpha }

## Opsummering

Biperiden er et antikolinergt lægemiddel, der oprindeligt anvendes til behandling af Parkinsons sygdom og beslægtede parkinsonistiske lidelser samt dystoni.
TxGNN-modellen forudsiger, at det kan være virksomt mod **Rasmussen subakut encephalitis**,
men der er **ingen kliniske forsøg** og **ingen publikationer**, der understøtter denne retning. Forudsigelsen er udelukkende beregningsbaseret.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Parkinsons sygdom og beslægtede parkinsonistiske lidelser (den danske indikationstekst er ikke tilgængelig i de indsamlede data) |
| Forudsagt ny indikation | Rasmussen subakut encephalitis |
| TxGNN-forudsigelsesscore | 0.9994 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 3 af 4) |
| Antal markedsføringstilladelser | 4 (gyldige: 3) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Der foreligger på nuværende tidspunkt ingen detaljerede data om virkningsmekanisme. Biperiden er kendt som et antikolinergt middel med præference for muskarine M1-receptorer, og dets effekt ved parkinsonisme og dystoni er veletableret.

Rasmussen encephalitis er en immunmedieret, T-celledrevet fokal hjernebetændelse med epileptiske anfald. Der er ingen oplagt mekanistisk forbindelse til biperidens antikolinerge virkning. Den høje score kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Forudsigelsen bør derfor betragtes som spekulativ.

Øvrige forudsagte indikationer i dataene (f.eks. myelitis, PLA2G6-associeret neurodegeneration, progressiv supranukleær parese-kortikobasalt syndrom) har ligeledes ingen eller kun svag støtte. For Lewy body-demens peger den eneste publikation snarere på et skadeligt potentiale, da biperiden svækker hukommelse og visuospatiale funktioner hos raske ældre.

---

## Evidens fra kliniske forsøg

Der er på nuværende tidspunkt ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er på nuværende tidspunkt ingen relateret litteratur for Rasmussen subakut encephalitis.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28100249157 | Akineton | injektionsvæske, opløsning | BIPERIDENLACTAT | Gyldig |
| 28100231857 | Akineton | tabletter | Biperidenhydrochlorid | Gyldig |
| 28105844116 | Akineton | tabletter | Biperidenhydrochlorid | Gyldig |
| 28107379725 | Akineton | tabletter | Biperidenhydrochlorid | Afregistreret |

Tabellen viser alle 4 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

Producent: Laboratorio Farmaceutico S.I.T. Status: gyldig. Administrationsvej: oral.

---

## Sikkerhedsovervejelser

Produktresuméets advarsler og kontraindikationer er ikke tilgængelige i de indsamlede data. Følgende oplysninger stammer fra lægemiddelinteraktionsdatabaser og er ikke baseret på produktresuméets tekst.

- **Sygdomme, hvor vidensgrafen angiver kontraindikation** (udvalg): snævervinklet/lukketvinklet glaukom, godartet prostataforstørrelse, paralytisk ileus, myasthenia gravis, achalasi, colitis ulcerosa og inflammatorisk tarmsygdom, Clostridium difficile-colitis, hjerte-ledningssygdom, koronarsygdom, hypertension og hypotension, svær KOL samt lever-, nyre- og galdeblæresygdom.
- **Lægemiddelinteraktioner**: i alt 82 registrerede interaktioner.
  - **Major**: kaliumchlorid og kaliumcitrat.
  - **Moderate** (udvalg): andre antikolinergika (atropin, hyoscyamin, dicyclomin, glycopyrronium, propantelin, clidinium, mepenzolat, methscopolamin), opioider (morfin, opium, loperamid, eluxadolin), metoclopramid, dronabinol, nabilon og pramlintid.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen for Rasmussen subakut encephalitis hviler udelukkende på modelberegning (evidensniveau L5) uden kliniske forsøg, litteratur eller en plausibel mekanistisk forbindelse. Det antikolinerge middel adresserer ikke den immunmedierede sygdomsproces.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA) og en reel mekanistisk begrundelse for Rasmussen encephalitis
- Præklinisk eller klinisk evidens for effekt, herunder en systematisk litteratursøgning
- Produktresuméets advarsler og kontraindikationer fra Lægemiddelstyrelsen, som er en forudsætning for sikkerhedsscreening
- Vurdering af biperidens bivirkningsprofil hos patienter med epilepsi og kognitive symptomer
- Overvejelse af, om andre forudsagte indikationer med bedre klinisk rationale (f.eks. symptomatisk behandling af dystoni ved PLA2G6-associeret neurodegeneration) er mere relevante at undersøge
## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

