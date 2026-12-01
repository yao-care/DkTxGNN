---
layout: default
title: Susoctocog Alfa
parent: Kun modelforudsigelse (L5)
nav_order: 785
evidence_level: L5
indication_count: 8
monitor_inn: "Susoctocog alfa"
predicted_indications: ["primary release disorder of platelets", "pseudo-von Willebrand disease", "Glanzmann thrombasthenia", "Scott syndrome", "bleeding diathesis due to a collagen receptor defect", "hemorrhagic disorder due to a constitutional thrombocytopenia", "congenital factor XIII deficiency", "adenosine deaminase deficiency"]
last_modified_at: 2026-11-24
---

# Susoctocog Alfa
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **8** stk.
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

## Susoctocog alfa: Primær frigivelsesforstyrrelse af blodplader
{: .text-alpha }

## Resumé

Susoctocog alfa er et rekombinant faktor VIII-præparat, der i vidensgrafen er registreret med **erhvervet hæmofili** som oprindeligt anvendelsesområde.
TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **primær frigørelsesforstyrrelse af blodplader**.
Der er **ingen kliniske forsøg og ingen publikationer** i de data, der er indsamlet til denne rapport, så forudsigelsen er ren modelinferens.

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindeligt anvendelsesområde | Erhvervet hæmofili (relation registreret i vidensgrafen; godkendelsesteksten i den lokale registrering er tom) |
| Forudsagt nyt anvendelsesområde | Primær frigørelsesforstyrrelse af blodplader |
| TxGNN-forudsigelsesscore | 0,9994 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

<!-- review:begin dk-lic-20261201r-susoctocog_alfa-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Antal godkendelser / 1 national markedsføringstilladelse" Rækken var en ekstra, modelskrevet række med et fast antal, som ikke følger Lægemiddelstyrelsens ugentlige data; den er fjernet (gennemgang 2026-12-01). Aktuelle antal og status vedligeholdes af programmet i rækkerne »Markedsstatus i Danmark« og »Antal markedsføringstilladelser« i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201r-susoctocog_alfa-1 -->

## Hvorfor er forudsigelsen (ikke) rimelig?

Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Susoctocog Alfa (uofficiel oversættelse): »Koagulationsfaktor VIII, eksogent protein«. Engelsk originaltekst: "Coagulation factor VIII exogenous protein" ([ChEMBL CHEMBL5315075 (susoctocog alfa): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL5315075), CC BY-SA 3.0; hentet 2026-11-19). Susoctocog alfa er et rekombinant faktor VIII med porcin sekvens og deleteret B-domæne, som kan omgå hæmmende antistoffer mod humant faktor VIII.

Primære frigørelsesforstyrrelser af blodplader skyldes defekter i blodpladernes granulesekretion eller signalering, ikke mangel på faktor VIII. Sammenhængen med faktor VIII-substitution er derfor i bedste fald indirekte. Forudsigelsen stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens, og den har ingen klinisk eller litteraturmæssig støtte.

### Øvrige forudsigelser fra modellen

Modellen peger også på nedenstående tilstande. Ingen af dem har kliniske forsøg eller publikationer, og alle er vurderet til evidensniveau L5 med anbefalingen Hold.

| Rang | Sygdom | Score | Vurdering af mekanistisk sammenhæng |
|------|------|------|------|
| 2 | Pseudo-von Willebrands sygdom | 0,9993 | Primær defekt i GPIb alfa/VWF-aksen, ikke i faktor VIII |
| 3 | Glanzmanns trombasteni | 0,9988 | Mangel på GPIIb/IIIa; faktor VIII er ikke begrænsende |
| 4 | Scotts syndrom | 0,9960 | Teoretisk forbindelse via tenase-komplekset, men defekten ligger i membranen |
| 5 | Blødningstendens pga. kollagenreceptordefekt | 0,9917 | Defekt opstrøms for koagulationskaskaden |
| 6 | Hæmoragisk forstyrrelse pga. konstitutionel trombocytopeni | 0,9917 | Skyldes lavt antal eller nedsat funktion af blodplader |
| 7 | Medfødt faktor XIII-mangel | 0,9915 | Biologisk tættest på, men faktor VIII erstatter ikke faktor XIII |
| 8 | Adenosindeaminase-mangel | 0,9904 | Stofskiftebetinget immundefekt uden relation til hæmostase; sandsynligvis en artefakt |

## Klinisk evidens fra forsøg

Der er aktuelt ingen relaterede kliniske forsøg registreret.

## Litteraturevidens

Der er aktuelt ingen relateret litteratur tilgængelig.

## Information om markedet i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28105462314 | Obizur | pulver og solvens til injektionsvæske, opløsning | Susoctocog alfa | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

## Sikkerhedsmæssige overvejelser

Der henvises til det godkendte produktresumé (SmPC) for sikkerhedsoplysninger. Der blev ikke fundet registrerede lægemiddelinteraktioner i de data, der er indsamlet til denne rapport.

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende baseret på modellen (evidensniveau L5), uden kliniske forsøg eller publikationer. Der er ingen plausibel mekanistisk sammenhæng mellem faktor VIII-substitution og blodpladefunktionsforstyrrelser.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA) fra DrugBank
- Produktresumé med advarsler og kontraindikationer fra Lægemiddelstyrelsen, som er forudsætning for sikkerhedsscreening
- Præklinisk eller mekanistisk dokumentation for, at faktor VIII kan påvirke blodpladefrigørelse
- En systematisk litteratur- og forsøgsgennemgang målrettet de forudsagte sygdomme

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde (revideret 2026-11-20; tidligere version gemt i loggen) | [ChEMBL CHEMBL5315075 (susoctocog alfa): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL5315075) |
| 2026-12-01 | Ekstra række „Antal godkendelser: 1 national markedsføringstilladelse“ i Hurtigt overblik fjernet (antal vedligeholdes af programmet) | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

