---
layout: default
title: Misoprostol
parent: Kun modelforudsigelse (L5)
nav_order: 561
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Misoprostol: forudsagt ny indikation Amenoré (evidensniveau L5). Oprindelig indikation: Ikke angivet i de indsamlede data (godkendt indikationstekst er tom)"
monitor_inn: "MISOPROSTOL"
predicted_indications: ["amenorrhea (disease)", "atypical coarctation of aorta"]
---

# Misoprostol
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

## Misoprostol: Fra mavesår/NSAID-relaterede indikationer til amenoré
{: .text-alpha }

> Bemærk: De tilgængelige data indeholder ingen godkendt indikationstekst for det danske præparat. Titlens oprindelige indikation er derfor ikke dokumenteret i de indsamlede data (se afsnittet "Hurtigt overblik").

## Resumé

Misoprostol er et prostaglandin E1-analog, som er markedsført i Danmark som tabletter (Angusta). Den oprindelige indikation fremgår ikke af de data, der er indsamlet til denne rapport.
TxGNN-modellen (deep learning) forudsiger, at lægemidlet kan have effekt ved **amenoré** (score 0,9964), men der er **ingen registrerede kliniske forsøg** og kun **7 publikationer**, som primært handler om medicinsk abort og ikke om behandling af amenoré.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de indsamlede data (godkendt indikationstekst er tom) |
| Forudsagt ny indikation | Amenoré |
| TxGNN-forudsigelsesscore | 0,9964 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 9 af 9) |
| Antal markedsføringstilladelser | 9 (gyldige: 9) |
| Anbefalet beslutning | Hold |

Bemærk: Forudsigelsen optrådte to gange i inputtet (duplikat) og er vurderet én gang. Evidensniveauet er sat til L4 ud fra den vurdering, der ligger i de indsamlede data; der foreligger ingen afsluttede fase 2/3-forsøg for den forudsagte indikation.

---

## Hvorfor er denne forudsigelse rimelig (eller ikke)?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for diclofenac sodium and misoprostol (kombinationspræparat med Misoprostol) (uofficiel oversættelse): »Misoprostol Misoprostol er en syntetisk PGE1-analog med gastrisk antisekretoriske og slimhindebeskyttende egenskaber. Misoprostol kan øge bicarbonat- og slimproduktionen, men dette er påvist ved doser på 200 mcg og derover, som også er antisekretoriske.« Engelsk originaltekst: "Misoprostol Misoprostol is a synthetic PGE1 analog with gastric antisecretory and mucosal protective properties. Misoprostol can increase bicarbonate and mucus production, but it has been shown at doses 200 mcg and above that are also antisecretory." ([DailyMed: diclofenac sodium and misoprostol prescribing information, Mylan Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a7701e8c-4e16-4165-8b83-de2c08d5ded3), version af 2026-08-31; hentet 2026-11-19). Misoprostol er dog kendt som et syntetisk prostaglandin E1-analog, der fremkalder livmodersammentrækninger og modner livmoderhalsen.

Den fundne litteratur handler hovedsageligt om misoprostol (oftest kombineret med mifepriston) til tidlig medicinsk abort og udeblevet abort. Det vil sige håndtering af graviditetsrelateret blødning eller afbrydelse af graviditet, ikke behandling af selve amenorén. Forbindelsen til amenoré er indirekte: Amenoré (udeblevne menstruationer) indgår som inklusionskriterium (≤35 dages amenoré) i abortstudierne, men det er ikke et behandlingsmål.

Den meget høje TxGNN-score er udelukkende en computerbaseret forudsigelse. Dataene understøtter ikke en plausibel mekanisme, hvormed misoprostol skulle genoprette menstruation.

Til sammenligning blev en anden forudsigelse (atypisk coarctatio aortae, score 0,9930) også identificeret. Den har ingen kliniske forsøg eller litteratur og er kun en spekulativ hypotese baseret på, at PGE1-analoger (alprostadil) bruges til at holde ductus arteriosus åben. Misoprostol er ikke et valideret alternativ hertil, og sikkerheden (herunder uterine sammentrækninger og teratogen risiko) er ikke vurderet.

---

## Evidens fra kliniske forsøg

Der er for øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [27678099](https://pubmed.ncbi.nlm.nih.gov/27678099/) | 2017 | RCT | Reproductive Sciences | Lavdosis mifepriston + selvadministreret misoprostol til ultratidlig medicinsk abort hos 744 kvinder (amenoré ≤35 dage); effekt, sikkerhed og acceptabilitet undersøgt |
| [25394644](https://pubmed.ncbi.nlm.nih.gov/25394644/) | 2015 | RCT (dosisinterval) | Reproductive Sciences | 2500 kvinder med ultratidlig graviditet randomiseret til 5 doser mifepriston (150-50 mg) efterfulgt af 200 µg oral misoprostol; primært endepunkt var komplet abort uden kirurgi |
| [26405260](https://pubmed.ncbi.nlm.nih.gov/26405260/) | 2015 | Klinisk studie | Human Reproduction | Lavdosis mifepriston + misoprostol før forventet menstruation til forebyggelse af uønsket graviditet |
| [29974571](https://pubmed.ncbi.nlm.nih.gov/29974571/) | 2018 | Klinisk studie | J Obstet Gynaecol Res | Sikkerhed og effekt af selvadministreret misoprostol med lavdosis mifepriston ved tidlig abort |
| [1486304](https://pubmed.ncbi.nlm.nih.gov/1486304/) | 1992 | Oversigt | BMJ | Medicinsk behandling af udeblevet abort og anembryonal graviditet |
| [26001691](https://pubmed.ncbi.nlm.nih.gov/26001691/) | 2015 | Oversigt | J Obstet Gynaecol Can | Endometrieablation ved abnorm uterin blødning (ingen direkte relation til misoprostol) |
| [37113350](https://pubmed.ncbi.nlm.nih.gov/37113350/) | 2023 | Case report | Cureus | Akut fedtlever under graviditet hos patient med amenoré (graviditetsrelateret; ingen direkte relation til misoprostol-behandling) |

Ingen af publikationerne undersøger misoprostol som behandling af amenoré.

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28105745216 | Angusta | tabletter | MISOPROSTOL | Gyldig |
| 28101197884 | Cytotec | tabletter | MISOPROSTOL | Gyldig |
| 28106799822 | Cytotec | tabletter | MISOPROSTOL | Gyldig |
| 28107583026 | Cytotec | tabletter | MISOPROSTOL | Gyldig |
| 28107134024 | Gyxiny | tabletter | MISOPROSTOL | Gyldig |

Tabellen viser 5 af 9 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsmæssige overvejelser

Produktresuméets advarsler og kontraindikationer er ikke tilgængelige i de indsamlede data. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

**Kontraindikationer fra vidensgraf (ikke fra produkttekst):** TxGNN-vidensgrafen (PrimeKG) kobler misoprostol til følgende sygdomme som mulige kontraindikationer. Disse skal verificeres mod produktresuméet:
- Hjerte-kar: hypertension, kongestiv hjerteinsufficiens, hjertesygdom, myokardieinfarkt, koronar trombose, slagtilfælde/cerebrovaskulær sygdom, cerebralt infarkt
- Lever og galde: leversvigt, leversygdom, lægemiddelinduceret leverskade, galdeblæresygdom
- Mave-tarm: inflammatorisk tarmsygdom, aktivt peptisk mavesår
- Luftveje: astma (inkl. allergisk og intrinsisk)
- Blod: koagulationssygdom, hæmoglobinopati, anæmi (inkl. makrocytær)
- Øvrige: stofmisbrug/afhængighed, ikke-infektiøs meningitis

**Lægemiddelinteraktioner (udvalgte af 100 fundne; her vist 20 fra DDInter):**
- **Alvorlig (Major):** Dinoproston (topikal)
- **Moderat:** Magnesiumoxid, magaldrat, magnesiumcarbonat, magnesiumhydroxid, quinapril
- **Mindre:** Natriumcitrat, aluminiumhydroxid, calciumcarbonat, natriumbicarbonat, naproxen
- **Ukendt niveau:** Goserelin, ciclosporin, cyanocobalamin, calcitriol, folinsyre, pravastatin, valsartan, ramipril, lorazepam

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Der er ingen kliniske forsøg og ingen litteratur, der viser, at misoprostol behandler amenoré. De fundne studier handler om abort, hvor amenoré blot er et inklusionskriterium. Den høje TxGNN-score er ikke understøttet af en plausibel mekanisme. Desuden er der betydelige graviditetsrelaterede risici ved et lægemiddel, der fremkalder livmodersammentrækninger.

**For at komme videre kræves:**
- Godkendt indikationstekst, advarsler og kontraindikationer fra produktresuméet (blokerende datahul)
- Detaljerede data om virkningsmekanisme (fx fra DrugBank)
- Præklinisk eller klinisk evidens, der direkte undersøger misoprostol ved amenoré
- Sikkerhedsvurdering for målpopulationen, herunder graviditetstest og teratogen risiko
- Kontrol af, om Angusta er den relevante formulering for en eventuel ny indikation

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: diclofenac sodium and misoprostol prescribing information, Mylan Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a7701e8c-4e16-4165-8b83-de2c08d5ded3) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

