---
layout: default
title: Fluconazole
parent: Kun modelforudsigelse (L5)
nav_order: 363
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Fluconazole: forudsagt ny indikation Punktformet epitelial keratokonjunktivitis (evidensniveau L5). Oprindelig indikation: Oral candidiasis, candidiasis, vulvovaginal candidiasis…"
monitor_inn: "fluconazole"
predicted_indications: ["punctate epithelial keratoconjunctivitis"]
---

# Fluconazole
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

## Fluconazol: Fra svampeinfektioner til punktformet epitelial keratokonjunktivitis
{: .text-alpha }

## Resumé i én sætning

Fluconazol er et triazol-svampemiddel, der oprindeligt anvendes til behandling af candida-infektioner (f.eks. oral, øsofageal og vulvovaginal candidiasis) og kryptokok-meningitis.
TxGNN-modellen forudsiger, at det kan have effekt mod **punktformet epitelial keratokonjunktivitis**,
men der er på nuværende tidspunkt **0 kliniske forsøg** og **0 publikationer**, der understøtter denne retning. Forudsigelsen hviler udelukkende på modellen.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Oral candidiasis, candidiasis, vulvovaginal candidiasis, øsofageal candidiasis, kryptokok-meningitis, candidæmi, dissemineret candidiasis (godkendelsesteksten for det danske produkt er ikke angivet) |
| Forudsagt ny indikation | Punktformet epitelial keratokonjunktivitis |
| TxGNN-forudsigelsesscore | 0,9924 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Fluconazole (uofficiel oversættelse): »Fluconazol er en meget selektiv hæmmer af svampens cytokrom P450-afhængige enzym lanosterol-14-α-demethylase. Dette enzym omdanner lanosterol til ergosterol. Det efterfølgende tab af normale steroler korrelerer med ophobning af 14-α-methylsteroler i svampe og kan være årsag til fluconazols fungistatiske aktivitet.« Engelsk originaltekst: "Fluconazole is a highly selective inhibitor of fungal cytochrome P450 dependent enzyme lanosterol 14-α-demethylase. This enzyme functions to convert lanosterol to ergosterol. The subsequent loss of normal sterols correlates with the accumulation of 14-α-methyl sterols in fungi and may be responsible for the fungistatic activity of fluconazole." ([DailyMed: Diflucan (fluconazole) prescribing information, Roerig](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f694c617-3383-416c-91b6-b94fda371204), version af 2026-04-02; hentet 2026-11-19). Fluconazol er dog et kendt triazol-svampemiddel, som hæmmer svampens enzym CYP51 (lanosterol 14-alfa-demethylase) og dermed blokerer syntesen af ergosterol, en vigtig bestanddel af svampens cellemembran.

Den mekanisme er kun relevant, hvis øjenbetændelsen har en svampeårsag. Punktformet epitelial keratokonjunktivitis er typisk forårsaget af virus (især adenovirus), er immunmedieret eller hænger sammen med tørre øjne eller toksisk påvirkning. En plausibel antimykotisk virkning er derfor ikke påvist.

Den høje score stammer fra TxGNN-modellen (deep learning) og afspejler muligvis ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Forudsigelsen er derfor alene en hypotese, som kræver uafhængig validering.

---

## Evidens fra kliniske forsøg

Der er på nuværende tidspunkt ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er på nuværende tidspunkt ingen relateret litteratur tilgængelig.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28107242024 | Diflucan | kapsler, hårde | FLUCONAZOL | Gyldig |
| 28101425491 | Diflucan | pulver til oral suspension | FLUCONAZOL | Gyldig |
| 28105013912 | Diflucan | pulver til oral suspension | FLUCONAZOL | Gyldig |
| 28107476525 | Fluconazol "2care4" | kapsler, hårde | FLUCONAZOL | Gyldig |
| 28107634026 | Fluconazol "Abacus Medicine" | kapsler, hårde | FLUCONAZOL | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

<!-- licenses:end -->

---

## Sikkerhedsmæssige overvejelser

- **Sygdomme, hvor fluconazol er knyttet til kontraindikation i vidensgrafen** (ikke hentet fra produktresuméet): langt QT-syndrom, familiært langt QT-syndrom, nyresygdom, pyoureter, leversygdom og galdeblæresygdom.
- **Lægemiddelinteraktioner**: Der er identificeret i alt 1.151 mulige interaktioner. Blandt de viste er den eneste med alvorlighedsgraden **Major** chlorpropamid. Mange er af moderat grad, bl.a. famotidin, rabeprazol, omeprazol, dexlansoprazol, hydrocortison, dexamethason, betamethason, triamcinolon, budesonid, aprepitant, loperamid, bisacodyl, picosulfat, polyethylenglycol og saxagliptin. Amphotericin B (inkl. lipidkompleks) og clarithromycin er af mindre grad (Minor).

Advarsler og kontraindikationer fra det godkendte produktresumé (SmPC) er ikke indhentet. Se det godkendte produktresumé for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen understøttes kun af en høj modelscore (evidensniveau L5), uden kliniske forsøg eller litteratur. Der er ingen etableret antimykotisk mekanisme for en sygdom, der typisk er viral eller immunmedieret.

**For at komme videre kræves følgende:**
- Gennemgang af produktresuméet for advarsler og kontraindikationer (nødvendigt for sikkerhedsscreening)
- Bekræftelse af virkningsmekanismen (MOA) fra DrugBank
- Systematisk litteratur- og forsøgssøgning efter fluconazol ved keratokonjunktivitis, herunder svampeætiologi
- Vurdering af administrationsvej og lægemiddelform (oral kapsel vs. lokal øjenbehandling), som endnu ikke er afklaret
- Prækliniske eller mekanistiske data, der understøtter en terapeutisk sammenhæng

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Diflucan (fluconazole) prescribing information, Roerig](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f694c617-3383-416c-91b6-b94fda371204) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

