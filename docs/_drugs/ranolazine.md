---
layout: default
title: Ranolazine
parent: Kun modelforudsigelse (L5)
nav_order: 704
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Ranolazine: forudsagt ny indikation Nefrogent syndrom med uhensigtsmæssig antidiurese (NSIAD) (evidensniveau L5). Oprindelig indikation: Ikke tilgængelig i de sammenstillede data (ranolazin er kendt …"
monitor_inn: "ranolazine"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis"]
---

# Ranolazine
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

## Ranolazin: Fra angina pectoris til nefrogent syndrom med uhensigtsmæssig antidiurese (NSIAD)
{: .text-alpha }

## Sammenfatning i én sætning

Ranolazin er et lægemiddel mod kroniske hjertekramper (angina pectoris), der i Danmark er markedsført som depottabletter. Den originale godkendte indikationstekst er ikke tilgængelig i de data, der er sammenstillet til denne rapport. TxGNN-modellen forudsiger, at ranolazin kan have effekt ved **nefrogent syndrom med uhensigtsmæssig antidiurese (NSIAD)**, men der er **0 kliniske forsøg** og **0 publikationer**, der understøtter denne retning, og der er ikke påvist nogen farmakologisk sammenhæng.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Original indikation | Ikke tilgængelig i de sammenstillede data (ranolazin er kendt som middel mod kronisk angina pectoris) |
| Forudsagt ny indikation | Nefrogent syndrom med uhensigtsmæssig antidiurese (NSIAD) |
| TxGNN-forudsigelsesscore | 0,9965 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 6 af 6) |
| Antal markedsføringstilladelser | 6 (gyldige: 6) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse (ikke) rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Ranolazine (uofficiel oversættelse): »Virkningsmekanismen for ranolazins antianginøse virkninger er ikke fastlagt. Ranolazin har anti-iskæmiske og antianginøse virkninger, som ikke afhænger af reduktioner i hjertefrekvens eller blodtryk. Det påvirker ikke frekvens-tryk-produktet, et mål for myokardiets arbejde, ved maksimal belastning.« Engelsk originaltekst: "The mechanism of action of ranolazine's antianginal effects has not been determined. Ranolazine has anti-ischemic and antianginal effects that do not depend upon reductions in heart rate or blood pressure. It does not affect the rate-pressure product, a measure of myocardial work, at maximal exercise." ([DailyMed: Aspruzyo Sprinkle (ranolazine) prescribing information, SUN PHARMACEUTICAL INDUSTRIES, INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd9f81e4-50da-4551-aed5-559d304df42e), version af 2025-01-29; hentet 2026-11-19). Ud fra almen farmakologisk viden hæmmer ranolazin den sene natriumstrøm (INa) i hjertemusklen og i mindre grad hERG-kaliumstrømmen (IKr), og det påvirker myokardiets metabolisme. Disse egenskaber forklarer den antianginale effekt.

NSIAD skyldes aktiverende mutationer i vasopressin V2-receptoren (AVPR2, fx R137C/R137L) eller i nogle tilfælde aktiverende varianter i GNAS. Disse medfører konstitutiv receptorsignalering og vandretention uafhængigt af vasopressin. Ranolazin har ingen kendt effekt på V2-receptorsignalering, cAMP-dannelse eller aquaporin-2-transport.

Den meget høje TxGNN-score er en modelafledt forudsigelse. Den afspejler sandsynligvis nærhed i netværket via fælles ionkanal- eller nyretransportknuder og er ikke understøttet af en farmakologisk begrundelse. At mekanismedata mangler, svækker desuden fortolkningen. Forudsigelsen bør derfor betragtes som en hypotese uden mekanistisk grundlag.

---

## Klinisk evidens

Der er for øjeblikket ikke registreret relevante kliniske forsøg.

---

## Litteraturevidens

Der foreligger for øjeblikket ingen relevant litteratur.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106970823 | Labigat | depottabletter | Ranolazin | Gyldig |
| 28106970923 | Labigat | depottabletter | Ranolazin | Gyldig |
| 28106971023 | Labigat | depottabletter | Ranolazin | Gyldig |
| 28104043006 | Ranexa | depottabletter | Ranolazin | Gyldig |
| 28104043106 | Ranexa | depottabletter | Ranolazin | Gyldig |

Tabellen viser 5 af 6 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

**Kontraindikationer/sygdomme registreret i vidensgrafen (TxGNN/PrimeKG, ikke produktresuméets tekst):**
- Langt QT-syndrom, herunder familiært langt QT-syndrom
- Torsades de pointes
- Nyresygdom
- Pyoureter
- Levercirrose

**Lægemiddelinteraktioner:** I alt 253 registrerede interaktioner. Eksempler:
- **Alvorlige (Major):** aprepitant, dexamethason, clarithromycin, dolasetron, eliglustat
- **Moderate:** famotidin, metformin, loperamid, bisacodyl, budesonid, canagliflozin, dapagliflozin, empagliflozin, picosulfat, polyethylenglycol med elektrolytter, natriumsulfat
- **Milde (Minor):** bupropion, lorcaserin, cimetidin

**Øvrige forhold:** Ranolazin forlænger QT-intervallet, har omfattende CYP3A/P-gp-interaktioner og kræver dosisjustering ved nedsat nyrefunktion. Hyponatriæmi hos patienter med NSIAD kan give yderligere arytmirisiko via elektrolytforstyrrelser.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger, da advarsler og kontraindikationer fra produktresuméet ikke er indgået i de sammenstillede data.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger udelukkende på en modelscore (L5) uden kliniske forsøg, uden litteratur og uden en plausibel mekanistisk sammenhæng med V2-receptorsignalering. Sikkerhedsprofilen (QT-forlængelse, mange interaktioner, nyrepåvirkning) taler yderligere for forsigtighed.

**For at komme videre kræves:**
- Hentning og gennemgang af produktresuméet fra Lægemiddelstyrelsen (advarsler, kontraindikationer og godkendt indikation)
- Data om ranolazins virkningsmekanisme (fx fra DrugBank)
- Præklinisk eller mekanistisk dokumentation for en eventuel effekt på AVPR2/GNAS-drevet signalering
- Litteratur- og forsøgssøgning efter evidens for ranolazin ved NSIAD
- Vurdering af QT- og elektrolytrisiko hos patienter med hyponatriæmi, samt af interaktioner og nyrefunktion, før en eventuel udforskning

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Aspruzyo Sprinkle (ranolazine) prescribing information, SUN PHARMACEUTICAL INDUSTRIES, INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd9f81e4-50da-4551-aed5-559d304df42e) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

