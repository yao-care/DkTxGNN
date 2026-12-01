---
layout: default
title: Abaloparatide
parent: Kun modelforudsigelse (L5)
nav_order: 12
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Abaloparatide: forudsagt ny indikation Non-syndromisk esofagusmisdannelse (evidensniveau L5). Oprindelig indikation: Osteoporose (anabol knogleeffekt via PTH1-receptoren). Indikationstek…"
monitor_inn: "abaloparatide"
predicted_indications: ["non-syndromic esophageal malformation", "esophageal disease", "amenorrhea (disease)", "esophageal ulcer"]
---

# Abaloparatide
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **4** stk.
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

## Abaloparatid: Fra osteoporose til non-syndromisk esofagusmisdannelse
{: .text-alpha }

## Resumé i én sætning

Abaloparatid er et PTHrP(1-34)-analog, som i Lægemiddelstyrelsens data findes under navnet Eladynos. Lægemidlet anvendes til behandling af osteoporose hos voksne. TxGNN-modellen forudsiger, at det kan have effekt på **non-syndromisk esofagusmisdannelse**, men der er **ingen kliniske forsøg** og **ingen publikationer**, der understøtter denne retning. Forudsigelsen hviler udelukkende på modellen.

<!-- review:begin dk-lic-20261201s-abaloparatide-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Abaloparatid er et PTHrP(1-34)-analog, som er markedsført i Danmark under navnet Eladynos." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-abaloparatide-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Osteoporose (anabol knogleeffekt via PTH1-receptoren). Indikationsteksten i den danske tilladelse indgår ikke i de indsamlede data. |
| Forudsagt ny indikation | Non-syndromisk esofagusmisdannelse |
| TxGNN-forudsigelsesscore | 0,9984 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

Øvrige forudsagte indikationer fra modellen (alle L5, alle Hold):

| Rang | Forudsagt indikation | TxGNN-score |
|------|------|------|
| 2 | Esofagussygdom | 0,9975 |
| 3 | Amenoré | 0,9972 |
| 4 | Esofagussår | 0,9902 |

---

## Hvorfor er denne forudsigelse rimelig?

Der foreligger på nuværende tidspunkt ikke detaljerede data om virkningsmekanismen i de data, der er indsamlet til denne rapport. Abaloparatid er kendt som et PTHrP(1-34)-analog, der aktiverer PTH1-receptoren og giver en anabol knogleeffekt. Dets virkning ved osteoporose er veldokumenteret.

Der kan ikke identificeres en plausibel mekanistisk forbindelse mellem PTH1-receptoraktivering og medfødt esofagusmisdannelse, som er en udviklingsanomali. Den meget høje score (0,9984) stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Osteoporose hos voksne og en medfødt misdannelse har desuden ingen oplagt patofysiologisk sammenhæng.

For de øvrige forudsigelser gælder tilsvarende:
- **Esofagussygdom og esofagussår:** PTH1R-signalering er ikke en etableret terapeutisk vej i esofagus. Slimhindeskader håndteres med syrehæmning og fjernelse af udløsende årsag. Det bemærkes, at andre osteoporosemidler (f.eks. orale bisfosfonater) er forbundet med bivirkninger i esofagus, hvilket er en sikkerhedsmæssig overvejelse og ikke et terapeutisk signal.
- **Amenoré:** Tilstanden skyldes typisk dysfunktion i hypothalamus-hypofyse-ovarie-aksen. Abaloparatid kunne teoretisk set adressere knogletab hos kvinder med amenoré, men det ville behandle en komplikation og ikke selve amenoréen. Lægemidlet er ikke indiceret til præmenopausale kvinder.

---

## Klinisk evidens fra forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er i øjeblikket ingen relateret litteratur tilgængelig.

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106703221 | Eladynos | injektionsvæske, opløsning i fyldt pen | Abaloparatid | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

---

## Sikkerhedsmæssige overvejelser

- **Lægemiddelinteraktioner:** Der er identificeret 3 interaktioner af moderat grad (kilde: DDInter), alle med topiske D-vitaminanaloger:
  - Calcitriol (topisk), 2 registreringer
  - Calcipotriol (topisk)

Der er ingen tilgængelige data om advarsler og kontraindikationer. Se det godkendte produktresumé (SmPC) for yderligere sikkerhedsinformation.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Alle forudsigelser er udelukkende modelbaserede (L5) uden støtte fra kliniske forsøg eller litteratur, og der er ingen plausibel mekanistisk forbindelse mellem abaloparatid og de forudsagte sygdomme. Den høje TxGNN-score alene er ikke tilstrækkelig til at gå videre.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA) fra DrugBank
- Advarsler og kontraindikationer fra produktresuméet hos Lægemiddelstyrelsen (blokerende datahul for sikkerhedsscreening)
- Den godkendte indikationstekst for Eladynos
- Præklinisk eller mekanistisk evidens, der kan underbygge en kobling mellem PTH1R-signalering og den forudsagte sygdom
- Systematisk litteratur- og forsøgssøgning for de forudsagte indikationer
- Vurdering af administrationsvej og forenelighed med den forudsagte indikation

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „markedsført i Danmark som Eladynos“ → „findes i Lægemiddelstyrelsens data som Eladynos“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

