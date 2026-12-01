---
layout: default
title: Mebendazole
parent: Kun modelforudsigelse (L5)
nav_order: 523
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Mebendazole: forudsagt ny indikation Akne (evidensniveau L5). Oprindelig indikation: Enterobiasis (trådorm), askaridiasis (spolorm)…"
monitor_inn: "mebendazole"
predicted_indications: ["acne (disease)"]
---

# Mebendazole
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **1** stk.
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

## Mebendazol: Fra enterobiasis, askaridiasis og trikuriasis til akne
{: .text-alpha }

## Resumé i én sætning

Mebendazol er et ormemiddel, der oprindeligt bruges til behandling af parasitinfektioner i tarmen (trådorm, spolorm og piskeorm). TxGNN-modellen forudsiger, at lægemidlet muligvis kan være effektivt mod **akne**, men der findes i dag **0 registrerede kliniske forsøg** og **1 publikation** (en case-rapport uden direkte sammenhæng med aknebehandling). Forudsigelsen er derfor udelukkende baseret på en computermodel.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Enterobiasis (trådorm), askaridiasis (spolorm), trikuriasis (piskeorm) (Den danske produkttekst indeholder ingen angivet indikationstekst) |
| Forudsagt ny indikation | Akne |
| TxGNN-forudsigelsesscore | 0,9920 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 9 af 9) |
| Antal markedsføringstilladelser | 9 (gyldige: 9) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittene »Mechanism of Action« og »Microbiology« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Mebendazole (uofficiel oversættelse): »Mebendazol, et benzimidazol, er et anthelmintikum. […] Mebendazol griber ind i den cellulære tubulindannelse hos helminten og forårsager ultrastrukturelle degenerative forandringer i dens tarm. Som følge heraf forstyrres dens glucoseoptagelse samt fordøjelses- og reproduktionsfunktionerne, hvilket fører til immobilisering, hæmning af ægproduktionen og død af helminten.« Engelsk originaltekst: "Mebendazole, a benzimidazole, is an anthelmintic. […] Mebendazole interferes with cellular tubulin formation in the helminth and causes ultrastructural degenerative changes in its intestine. As a result, its glucose uptake and the digestive and reproductive functions are disrupted, leading to immobilization, inhibition of egg production and death of the helminth." ([DailyMed: Vermox (mebendazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a720c424-517a-461b-8e13-6c37caf8aa3f), version af 2021-10-05; hentet 2026-11-19). Mebendazol er generelt kendt som en hæmmer af tubulinpolymerisering hos orme, men dette er ikke understøttet af de foreliggende data og skal verificeres i andre kilder.

Der er ikke dokumenteret en plausibel mekanistisk sammenhæng mellem mebendazol og akne. De indsamlede data viser ingen antiinflammatorisk, antibakteriel, talgregulerende eller anti-*Cutibacterium acnes*-effekt. Den oprindelige indikation (tarmparasitter) og akne (en kronisk inflammatorisk hudlidelse i talgkirtlerne) er klinisk og patofysiologisk meget forskellige.

Den høje score (0,9920) stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, og ikke biologisk evidens. Scoren er ikke i sig selv et bevis for effekt og bør tolkes med stor forsigtighed.

---

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Evidens fra litteraturen

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [7072899](https://pubmed.ncbi.nlm.nih.gov/7072899/) | 1982 | Case-rapport | The American Journal of Tropical Medicine and Hygiene | Rapport om et tilfælde af human proliferativ sparganose i Venezuela, hvor patienten bl.a. havde akne-lignende hudlæsioner. Omhandler ikke mebendazol som behandling af akne. |

Den eneste identificerede publikation er en case-rapport om en parasitinfektion. Akne-lignende læsioner er blot et symptom hos patienten, og artiklen understøtter ikke en effekt af mebendazol på akne.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28100993478 | Vermox | oral suspension | MEBENDAZOL | Gyldig |
| 28105817716 | Vermox | oral suspension | MEBENDAZOL | Gyldig |
| 28107132224 | Vermox | oral suspension | MEBENDAZOL | Gyldig |
| 28107375325 | Vermox | oral suspension | MEBENDAZOL | Gyldig |
| 28107549526 | Vermox | oral suspension | MEBENDAZOL | Gyldig |

Tabellen viser 5 af 9 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Kontraindikationer (fra vidensgraf, ikke fra produktresumé):** Vidensgrafen angiver leversygdom og galdeblæresygdom som sygdomme med kontraindikationsrelation. Dette er ikke hentet fra godkendt produkttekst og bør verificeres i produktresuméet.
- **Lægemiddelinteraktioner:** Der er identificeret 15 interaktionsregistreringer (kilde: DDInter). Hovedparten er af moderat sværhedsgrad:
  - **Moderat:** metronidazol, carbamazepin, phenobarbital, phenytoin, fosphenytoin, primidon, ritonavir, jod-131 og jod-123
  - **Mindre:** cimetidin

Da data fra produktresuméet (advarsler og kontraindikationer) mangler, henvises der til det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende baseret på en computermodel (evidensniveau L5), og der findes hverken kliniske forsøg, relevant litteratur eller en dokumenteret mekanistisk sammenhæng, der understøtter mebendazol til akne. Manglende sikkerhedsdata fra produktresuméet forhindrer desuden en egentlig sikkerhedsvurdering.

**For at komme videre kræves følgende:**
- Hentning og gennemgang af produktresuméet fra Lægemiddelstyrelsen (advarsler, kontraindikationer, særligt vedr. lever- og galdeblæresygdom)
- Detaljerede data om virkningsmekanisme (f.eks. fra DrugBank) og en vurdering af, om der er en biologisk rimelig forbindelse til akne
- Præklinisk litteratursøgning (f.eks. effekt på inflammation, talgproduktion og *C. acnes*)
- Vurdering af administrationsvej: mebendazol er markedsført som oral suspension, og en eventuel topisk eller anden formulering til akne er ikke vurderet
- Ved fortsat interesse: eksplorative laboratorie- eller små pilotstudier, før der overvejes kliniske forsøg

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Vermox (mebendazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a720c424-517a-461b-8e13-6c37caf8aa3f) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

