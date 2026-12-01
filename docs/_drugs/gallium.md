---
noindex: true
sitemap: false
layout: default
title: Gallium
parent: Kun modelforudsigelse (L5)
nav_order: 383
evidence_level: L5
indication_count: 0
last_modified_at: 2026-11-24
predicted_indications: []
---

# Gallium
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **0** stk.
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

## Gallium: Utilstrækkelige data til fuldstændig vurdering af lægemiddelnyt brug
{: .text-alpha }

## Sammenfatning i én sætning

Gallium er et metaliselement, hvis farmaceutiske forbindelser (f.eks. gallium nitrat) historisk er blevet undersøgt i onkologi- og infektionssygdomskontekster.
Denne evidenspakke indeholder dog **ingen TxGNN-forudsagte indikationer**, **ingen regulatoriske registreringer i Danmark** og **ingen sikkerhedsdata** — hvilket gør det umuligt at gennemføre en fuldstændig vurdering af lægemiddelnyt brug på nuværende tidspunkt.
En fuldstændig datagennemgang og -korrektion er påkrævet, før denne kandidat kan vurderes.

---

## Hurtig oversigt

| Punkt | Indhold |
|-------|---------|
| Oprindelig indikation | Ingen data tilgængelig |
| Forudsagt ny indikation | Ingen prognosdata tilgængelig |
| TxGNN prognosescore | N/A |
| Bevisniveau | L5 (modelprognosedata fraværende — ingen understøttende studier kan hentes) |
| Markedsstatus i Danmark | Ikke markedsført (ingen tilladelse registreret) |
| Antal markedsføringstilladelser | 0 (gyldige: 0) |
| Anbefalet beslutning | **Afvent** |

---

## Hvorfor er denne prognose rimelig?

Der er ingen virkningsmekanismedata tilgængelig i denne evidenspakke. En DrugBank-forespørgsel blev registreret (forespørgsels-ID 2, status: `success`, antal resultater: 1), men intet MOA-felt blev udfyldt fra den. Dette er en kritisk mangel, fordi hele den mekanistiske begrundelse for enhver hypotese om lægemiddelnyt brug afhænger af at forstå, hvordan galliumforbindelser udøver deres biologiske virkninger.

Baseret på generel farmakologisk viden er galliumforbindelser (såsom gallium nitrat) kendt for at forstyrre jernstofskiftet — gallium(III) efterligner jern(III) og forstyrrer jernafhængige cellulære processer. Dette har været grundlaget for dens undersøgelse i hyperkalcæmi ved malignitet (via hæmning af knoglenedbrydning) og i antimikrobielle og antitumor-kontekster. Imidlertid **bekræftes intet af ovenstående af dataene i denne evidenspakke**, og ingen forudsagt indikation fra TxGNN er til stede for vurdering.

Fordi `predicted_indications` arrayet er tomt, er det ikke muligt at vurdere, hvorvidt der eksisterer en mekanistisk forbindelse mellem en kendt indikation og en kandidat for en ny. Intet beretningsafsnit om kliniske forsøg eller litteratur kan genereres fra dette datasæt.

---

## Markeredsinformation for Danmark

<!-- licenses:begin -->

Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler indeholder ingen markedsføringstilladelser til humane lægemidler med dette aktive stof.

<!-- licenses:end -->

> Bemærk: Gallium nitrat (Ganite®) har godkendelse i USA til hyperkalcæmi ved malignitet, men ingen tilsvarende EU/EMA eller national dansk godkendelse blev identificeret i dette datasæt.

---

## Sikkerhedshensyn

Der er ingen sikkerhedsdata tilgængelig i denne evidenspakke. Alle felter under `key_warnings` og `contraindications` er markeret som datamangel, og forespørgslen om lægemiddel-lægemiddel-vekselvirkning (DDI) returnerede ingen resultater.

> Se venligst det godkendte produktresumé (eller tilsvarende regulatoriske dokumenter) for sikkerhedsinformation, før nogen klinisk brug overvejes.

---

## Konklusion og næste trin

**Beslutning: Afvent**

<!-- review:begin dk-lic-20261201s-gallium-2 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Lægemidlet er ikke i øjeblikket tilgængeligt på det danske marked i nogen form." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-gallium-2 -->

**Begrundelse:**
Status for markedsføringstilladelser til gallium står i Hurtig oversigt og under markedsinformationen.

<!-- review:begin dk-lic-20261201s-gallium-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Ingen markedsføringstilladelser er registreret for Gallium hos Lægemiddelstyrelsen." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-gallium-1 -->

Evidenspakken for Gallium er ikke brugbar i sin nuværende form — det forudsagte indikations array er tomt, og alle sikkerhedsfelter mangler. Der er ingen TxGNN-output til vurdering, og ingen evidensbasis (kliniske forsøg eller litteratur) var knyttet til nogen indikation.

<!-- review:begin dk-lic-20261201s-gallium-3 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Evidenspakken for Gallium er ikke brugbar i sin nuværende form — det forudsagte indikations array er tomt, ingen regulatorisk godkendelse eksisterer i Danmark, og alle sikkerhedsfelter mangler." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-gallium-3 -->

**For at fortsætte er følgende nødvendigt:**

1. **Kør TxGNN-pipeline igen** for Gallium — bekræft det korrekte DrugBank-ID og verificer, at forudsagte indikationer bliver genereret og gemt korrekt. DrugBank-forespørgslen returnerede 1 resultat, men intet DrugBank-ID blev udfyldt i `drug.drugbank_id` feltet; denne kortlægningsfejl har sandsynligvis forårsaget, at prognosepipelinen mislykkedes.
2. **Løs datamangel for virkningsmekanisme (DG002)** — hent fuld virkningsmekanisme fra DrugBank API ved hjælp af det korrekte DrugBank forbindelses-ID.
3. **Hent sikkerhedsdata (DG001)** — indhent advarsler og kontraindikationer fra det relevante produktresumé eller tilsvarende kilde; for EU-brug skal EMA's produktdatabase tjekkes.
4. **Bekræft lægemiddelidentitet** — "GALLIUM" er tvetydigt (element vs. specifik salt såsom gallium nitrat, gallium maltolat, gallium citrat). Kandidat-ID'et skal specificere den nøjagtige forbindelse og saltform, før nogen vurdering kan fortsætte.
5. **Kontroller EMA/nationale godkendelsesdatabaser** — bekræft, hvorvidt nogen galliumforbindelse har en centraliseret eller gensidigt anerkendt godkendelse, der er gyldig i Danmark.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „Ingen markedsføringstilladelser registreret“ → henvisning til oversigten | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | „ikke tilgængeligt på det danske marked“ → fjernet | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | „ingen regulatorisk godkendelse eksisterer i Danmark“ → leddet fjernet | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

