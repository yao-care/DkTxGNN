---
layout: default
title: Volanesorsen
parent: Kun modelforudsigelse (L5)
nav_order: 891
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Volanesorsen: forudsagt ny indikation Megaloblastær anæmi (evidensniveau L5). Oprindelig indikation: Ikke oplyst i de indsamlede data"
monitor_inn: "volanesorsen"
predicted_indications: ["megaloblastic anemia (disease)", "sclerosing cholangitis", "sickle cell disease and related diseases", "sickle cell-hemoglobin E disease syndrome", "sickle cell-hemoglobin d disease syndrome", "sickle cell-beta-thalassemia disease syndrome", "sickle cell-hemoglobin c disease syndrome", "hereditary persistence of fetal hemoglobin-sickle cell disease syndrome", "meningococcal infection", "paroxysmal nocturnal hemoglobinuria"]
---

# Volanesorsen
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

## Volanesorsen: Fra manglende registreret indikation til megaloblastær anæmi
{: .text-alpha }

## Sammenfatning i få sætninger

Volanesorsen er et antisense-oligonukleotid, der er rettet mod apolipoprotein C-III (APOC3) og findes i Lægemiddelstyrelsens data som Waylivra. En godkendt indikationstekst er ikke tilgængelig i de data, der er indsamlet til denne rapport.
TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **megaloblastær anæmi**, men der er **0 kliniske forsøg** og **0 publikationer**, som understøtter denne retning. Forudsigelsen er udelukkende modelbaseret.

<!-- review:begin dk-lic-20261201s-volanesorsen-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "og markedsføres i Danmark som Waylivra." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-volanesorsen-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke oplyst i de indsamlede data |
| Forudsagt ny indikation | Megaloblastær anæmi |
| TxGNN-forudsigelsesscore | 1,0000 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Der foreligger ingen detaljerede data om virkningsmekanismen i de data, der er indsamlet til denne rapport. Ud fra kendt viden er volanesorsen et antisense-oligonukleotid, der binder APOC3-mRNA og dermed nedsætter dannelsen af APOC3. Formålet er at sænke triglycerider.

Megaloblastær anæmi skyldes derimod mangel på vitamin B12 eller folat og nedsat DNA-syntese. Der er ingen kendt mekanistisk forbindelse mellem APOC3-hæmning og disse mekanismer. Den meget høje score er en grafbaseret forudsigelse uden støtte i kliniske data eller litteratur og afspejler sandsynligvis netværksartefakter.

De øvrige forudsigelser i rangordenen er heller ikke mekanistisk understøttet: seglcellesygdom og undertyper heraf, sklerosende kolangitis, meningokokinfektion og paroksysmal nær hæmoglobinuri. Flere seglcelle-undertyper har næsten identiske scorer, hvilket tyder på, at scoren er nedarvet fra ontologiens struktur og ikke udgør uafhængigt signal. Alle ligger på evidensniveau L5 med anbefalingen Hold.

---

## Klinisk evidens

Der er på nuværende tidspunkt ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er på nuværende tidspunkt ingen relateret litteratur tilgængelig.

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28105996917 | Waylivra | injektionsvæske, opløsning i fyldt injektionssprøjte | Volanesorsennatrium | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

Indehaver: Akcea Therapeutics Ireland Ltd.

---

## Sikkerhedsovervejelser

- **Kontraindikationer fra vidensgraf:** I TxGNN-vidensgrafen (PrimeKG) er der en kontraindikationsrelation mellem volanesorsen og **trombocytopeni**. Dette stammer fra vidensgrafen og ikke fra produktresuméets tekst, og det bør verificeres mod det godkendte produktresumé.

Det anbefales i øvrigt at konsultere det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende modelbaseret (L5) uden kliniske forsøg eller litteratur og uden plausibel mekanistisk forbindelse. Desuden er der en vidensgrafregistreret kontraindikation (trombocytopeni), som er relevant ved en anæmipopulation.

**For at komme videre kræves følgende:**
- Hentning og gennemgang af produktresuméet fra Lægemiddelstyrelsen (advarsler, kontraindikationer og godkendt indikation)
- Detaljerede data om virkningsmekanisme (MOA) fra DrugBank
- Systematisk litteratur- og forsøgssøgning for at afklare, om der findes biologisk rationale
- Vurdering af trombocytopenirisikoen, før en eventuel anvendelse overvejes

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „markedsføres i Danmark som Waylivra“ → „findes i Lægemiddelstyrelsens data som Waylivra“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

