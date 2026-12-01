---
layout: default
title: Clenbuterol
parent: Kun modelforudsigelse (L5)
nav_order: 204
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Clenbuterol: forudsagt ny indikation Migrænelidelse (migraine disorder) (evidensniveau L5). Oprindelig indikation: Ikke angivet i de tilgængelige data (indikationsteksten for den dansk…"
monitor_inn: "clenbuterol"
predicted_indications: ["migraine disorder", "migraine with brainstem aura"]
---

# Clenbuterol
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **2** stk.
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

## Clenbuterol: Fra original indikation til migrænelidelse
{: .text-alpha }

## Resumé i én sætning

Clenbuterol er en beta-2-adrenerg agonist, og i Danmark er der registreret ét veterinært sirupspræparat (Dilaterol Vet.) med clenbuterol som eneste aktive stof. TxGNN-modellen forudsiger, at stoffet kan have effekt på **migrænelidelse** (migraine disorder), men der er **ingen kliniske forsøg** og **ingen publikationer**, der understøtter denne retning. Forudsigelsen hviler udelukkende på modellens score.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Original indikation | Ikke angivet i de tilgængelige data (indikationsteksten for den danske autorisation er tom) |
| Forudsagt ny indikation | Migrænelidelse (migraine disorder) |
| TxGNN-forudsigelsesscore | 0,9919 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Kun godkendt som veterinærlægemiddel |
| Antal markedsføringstilladelser | 0 (gyldige: 0) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Der foreligger på nuværende tidspunkt ikke detaljerede data om clenbuterols virkningsmekanisme i de data, der er indsamlet til denne rapport. Det er kendt, at clenbuterol er en beta-2-adrenerg agonist, men den originale indikation er ikke dokumenteret i datagrundlaget, så sammenhængen mellem original og ny indikation kan ikke vurderes.

En mulig mekanistisk kobling kunne være modulering af adrenerg signalering og cAMP-veje i den neurovaskulære tonus. Dette er imidlertid spekulativt. Beta-agonister er ikke en etableret migrænebehandling, og beta-blokkere, som har den modsatte farmakologi, bruges som profylakse mod migræne. Virkningsretningen er derfor uklar og kan i værste fald være kontraproduktiv.

Den næsthøjest rangerede forudsigelse, **migræne med hjernestammeaura** (score 0,9904), er en undertype af migræne. Scoren stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens, og udgør derfor ikke uafhængig evidens. Der er heller ingen specifik mekanistisk begrundelse for hjernestammeaura. Systemisk beta-2-agonisme kan desuden give kardiovaskulære sikkerhedsbekymringer i en population med mulig karinvolvering.

---

## Evidens fra kliniske forsøg

Der er på nuværende tidspunkt ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er på nuværende tidspunkt ingen relateret litteratur tilgængelig.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler indeholder ingen markedsføringstilladelser til humane lægemidler med dette aktive stof.

Dataene indeholder 4 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet).

<!-- licenses:end -->

Produktet er et enkeltstofpræparat (fremstillet af Le Vet Beheer B.V.) med gyldig status. Præparatnavnet indikerer, at det er et veterinærlægemiddel.

---

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner:** Der blev ikke fundet registrerede interaktioner i de data, der er indsamlet til denne rapport.

Der foreligger ikke data om advarsler og kontraindikationer. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen understøttes kun af en høj TxGNN-score uden kliniske forsøg, litteratur eller en dokumenteret virkningsmekanisme. Virkningsretningen er uklar, da beta-blokkere, ikke beta-agonister, anvendes til migræneprofylakse. Lægemiddelstyrelsens data indeholder veterinære clenbuterolpræparater (se markedsinformationen).

<!-- review:begin dk-lic-20261201s-clenbuterol-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Det eneste danske præparat ser ud til at være til veterinær brug." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-clenbuterol-1 -->

**For at komme videre kræves følgende:**
- Hent og gennemgå produktresuméet for advarsler og kontraindikationer (blokerende datamangel for sikkerhedsscreening)
- Indhent data om virkningsmekanisme fra DrugBank
- Afklar clenbuterols originale indikation og om humane lægemidler er tilgængelige
- Gennemfør en systematisk litteratursøgning om beta-2-agonister og migræne, herunder kardiovaskulær sikkerhed
- Vurdér administrationsvej og lægemiddelform i forhold til en human migræneindikation

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „Det eneste danske præparat er veterinært“ → „dataene indeholder veterinære præparater“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

