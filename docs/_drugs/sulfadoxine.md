---
layout: default
title: Sulfadoxine
parent: Kun modelforudsigelse (L5)
nav_order: 779
evidence_level: L5
indication_count: 1
last_modified_at: 2026-12-07
description: "Sulfadoxine: forudsagt ny indikation Gout (urinsyregigt) (evidensniveau L5). Oprindelig indikation: Ingen godkendt indikationstekst i de data…"
monitor_inn: "sulfadoxine"
predicted_indications: ["gout"]
---

# Sulfadoxine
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

## Sulfadoxin: Fra malariabehandling til urinsyregigt (gout)
{: .text-alpha }

## Resumé

Sulfadoxin er et langtidsvirkende sulfonamid, der anvendes som antimikrobielt middel (typisk sammen med pyrimethamin mod malaria). I Lægemiddelstyrelsens data indgår det i dyrelægemidler (bl.a. Borgal Vet.).
TxGNN-modellen forudsiger, at det kan være effektivt mod **urinsyregigt (gout)**, men der er **0 kliniske forsøg** og **0 publikationer**, som understøtter denne retning. Forudsigelsen bygger udelukkende på modellen.

<!-- review:begin dk-lic-20261201s-sulfadoxine-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "I Danmark er det kun registreret i et dyrelægemiddel (Borgal Vet.)." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-sulfadoxine-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ingen godkendt indikationstekst i de data, der er indsamlet til denne rapport (det danske produkt er et dyrelægemiddel) |
| Forudsagt ny indikation | Gout (urinsyregigt) |
| TxGNN-forudsigelsesscore | 0,9910 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Kun godkendt som veterinærlægemiddel |
| Antal markedsføringstilladelser | 0 (gyldige: 0) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse (ikke) rimelig?

Der foreligger på nuværende tidspunkt ingen detaljerede data om sulfadoxins virkningsmekanisme i de data, der er indsamlet til denne rapport. Sulfadoxin er kendt som et sulfonamid, der hæmmer dihydropteroatsyntase i folatsyntesen hos følsomme organismer.

Gout skyldes derimod hyperurikæmi og krystalinduceret inflammation fra mononatriumuratkrystaller. Der er ingen etableret mekanistisk sammenhæng mellem sulfadoxin og gout. Den høje score (0,9910) kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Det er ikke understøttet af direkte farmakologiske data.

Sulfonamider kan desuden give overfølsomhedsreaktioner, og der er risiko for svære hudreaktioner (Stevens-Johnsons syndrom, toksisk epidermal nekrolyse). Det taler imod empirisk brug ved en inflammatorisk tilstand som gout.

---

## Klinisk evidens fra forsøg

Der er på nuværende tidspunkt ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er på nuværende tidspunkt ingen relateret litteratur tilgængelig.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler indeholder ingen markedsføringstilladelser til humane lægemidler med dette aktive stof.

Dataene indeholder 3 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet).

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Kontraindikationer fra vidensgrafen (ikke fra produktresumé):** Vidensgrafen (PrimeKG) angiver kontraindikationsrelationer til bl.a. epilepsi, porfyri (arvelig porfyri og forstyrrelser i porfyrinstofskiftet), nyresygdom, leversygdom, galdeblæresygdom, trombocytopeni, neutropeni, agranulocytose, anæmi (herunder makrocytær anæmi og folatmangelanæmi), G6PD-mangel, glykogenlagringssygdom, cystinuri, galaktosæmi og pyoureter.
- **Lægemiddelinteraktioner:** Der er identificeret 51 interaktioner. Blandt de viste er alle af moderat sværhedsgrad, hovedsageligt:
  - Antidiabetika: sulfonylurinstoffer (chlorpropamid, glimepirid, glipizid, glibenclamid/glyburid, tolazamid), glinider (repaglinid, nateglinid) og mange insulinpræparater (aspart, degludec, detemir, glargin, glulisin, lispro, humant insulin m.fl.). Der er risiko for forstærket blodsukkersænkning.
  - Andre: naltrexon og picosulfat.
- Sulfonamider kan give svære hudreaktioner (Stevens-Johnsons syndrom, toksisk epidermal nekrolyse).

Oplysninger om advarsler og kontraindikationer fra et godkendt produktresumé er ikke tilgængelige. Det danske produkt er desuden et dyrelægemiddel, så human sikkerhedsinformation bør hentes fra relevante humane produktresuméer.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er alene baseret på TxGNN-modellen (deep learning) (evidensniveau L5) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Der er ingen kliniske forsøg, litteratur eller en plausibel mekanistisk forklaring. Sikkerhedsprofilen (overfølsomhed, svære hudreaktioner og mange kontraindikationer) taler imod videre anvendelse.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA), f.eks. fra DrugBank
- Produktresumé med advarsler og kontraindikationer (blokerende hul for sikkerhedsscreening)
- Præklinisk eller mekanistisk evidens for en effekt på urinsyreniveau eller gigtinflammation
- Vurdering af administrationsvej og lægemiddelform
- Sammenligning med eksisterende, veldokumenterede gigtbehandlinger

<!-- review:begin dk-lic-20261201s-sulfadoxine-2 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Vurdering af administrationsvej og lægemiddelform, da det eneste danske produkt er et dyrelægemiddel til injektion" Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-sulfadoxine-2 -->

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „kun registreret i et dyrelægemiddel“ → „indgår i dyrelægemidler“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | „da det eneste danske produkt er et dyrelægemiddel“ → forudsætningen fjernet | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

