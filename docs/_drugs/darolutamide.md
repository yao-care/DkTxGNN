---
layout: default
title: Darolutamide
parent: Kun modelforudsigelse (L5)
nav_order: 239
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Darolutamide: forudsagt ny indikation Homozygot familiær hyperkolesterolæmi (evidensniveau L5). Oprindelig indikation: Ikke tilgængelig i de indsamlede data (godkendelsesteksten er tom)"
monitor_inn: "darolutamide"
predicted_indications: ["homozygous familial hypercholesterolemia", "multiple endocrine neoplasia", "HIV infectious disease"]
---

# Darolutamide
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

## Darolutamid: Fra godkendt indikation til homozygot familiær hyperkolesterolæmi
{: .text-alpha }

## Resumé i én sætning

Darolutamid er en non-steroid androgenreceptor-antagonist, der i Lægemiddelstyrelsens data findes som NUBEQA, men de data, der er indsamlet til denne rapport, indeholder ingen tekst om den godkendte indikation.
TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **homozygot familiær hyperkolesterolæmi**.
Forudsigelsen er kun modelbaseret: der er **0 kliniske forsøg** og **0 publikationer**, som understøtter den.

<!-- review:begin dk-lic-20261201s-darolutamide-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "der markedsføres i Danmark som NUBEQA," Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-darolutamide-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke tilgængelig i de indsamlede data (godkendelsesteksten er tom) |
| Forudsagt ny indikation | Homozygot familiær hyperkolesterolæmi |
| TxGNN-forudsigelsesscore | 0,9911 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen rimelig?

Der foreligger på nuværende tidspunkt ingen detaljerede data om virkningsmekanismen i de indsamlede data. Darolutamid er kendt som en non-steroid androgenreceptor-antagonist, som blokerer androgensignalering.

Homozygot familiær hyperkolesterolæmi skyldes defekter i LDL-receptorvejen (LDLR, APOB, PCSK9, LDLRAP1). Der er ikke påvist nogen mekanistisk sammenhæng mellem androgenreceptorblokade og denne sygdom. En eventuel kobling, f.eks. via androgeners indflydelse på lipidstofskiftet, er spekulativ og understøttes ikke af de foreliggende data.

Den høje score (0,9911) afspejler derfor alene en mønstergenkendelse i modellen og bør ikke tolkes som klinisk belæg.

---

## Dokumentation fra kliniske forsøg

Der er for øjeblikket ingen relaterede kliniske forsøg registreret for denne indikation.

---

## Litteraturevidens

Der er for øjeblikket ingen relateret litteratur tilgængelig.

---

## Oplysninger om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106240519 | NUBEQA | filmovertrukne tabletter | Darolutamid | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

Interaktionsdata er tilgængelige: i alt **224 registrerede lægemiddelinteraktioner**. Eksempler på interaktioner klassificeret som **store (Major)**:

- Dexamethason
- Eluxadolin
- Rosuvastatin

Eksempler på **moderate** interaktioner: clarithromycin, empagliflozin, glibenclamid, repaglinid, rifaximin, simvastatin, sulfasalazin, cobicistat, deferasirox og eltrombopag.

Bemærk, at rosuvastatin og simvastatin er statiner, som ville være relevante ved en lipidsænkende anvendelse. Det taler for særlig forsigtighed ved en eventuel udforskning inden for denne indikation.

For advarsler og kontraindikationer henvises til den godkendte produktresumé (SmPC).

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger udelukkende på modellen (evidensniveau L5), uden kliniske forsøg, litteratur eller en påvist mekanistisk sammenhæng. Samtidig er der mange registrerede lægemiddelinteraktioner, herunder med statiner.

**For at komme videre kræves:**
- Data om virkningsmekanisme (MOA) og en begrundet hypotese for en sammenhæng mellem androgenreceptorblokade og LDL-receptorvejen
- Prækliniske eller observationelle data om darolutamids effekt på lipidprofil
- Indhentning og gennemgang af produktresuméet fra Lægemiddelstyrelsen (advarsler, kontraindikationer og godkendt indikation)
- Vurdering af interaktioner med statiner og andre lipidsænkende midler

---

## Andre forudsagte indikationer (til information)

| Rang | Forudsagt indikation | TxGNN-score | Evidensniveau | Anbefaling |
|------|------|------|------|------|
| 2 | Multipel endokrin neoplasi | 0,9906 | L5 | Forskningsspørgsmål |
| 3 | HIV-infektionssygdom | 0,9904 | L5 | Hold |

For multipel endokrin neoplasi er der fundet to forsøg (NCT07795177, fase 2, endnu ikke rekrutterende; NCT03878524, fase 1, afsluttet tidligt med 2 deltagere). Begge er vurderet som kun indirekte relevante, da de handler om prostatakræft og præcisionsonkologi og ikke er specifikke for sygdommen. For HIV er der ingen kendt antiviral aktivitet og ingen understøttende data.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „markedsføres i Danmark som NUBEQA“ → „findes i Lægemiddelstyrelsens data som NUBEQA“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

