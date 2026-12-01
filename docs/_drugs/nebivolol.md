---
layout: default
title: Nebivolol
parent: Kun modelforudsigelse (L5)
nav_order: 578
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Nebivolol: forudsagt ny indikation malign hypertensiv nyresygdom (evidensniveau L5). Oprindelig indikation: Hypertension (hypertensive lidelser)"
monitor_inn: "nebivolol"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome"]
---

# Nebivolol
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

## Nebivolol: Fra hypertension til malign hypertensiv nyresygdom
{: .text-alpha }

## Resumé

Nebivolol er en beta-1-selektiv betablokker, som oprindeligt bruges til behandling af forhøjet blodtryk (hypertension).
TxGNN-modellen forudsiger, at lægemidlet kan have effekt på **malign hypertensiv nyresygdom**,
men der er på nuværende tidspunkt **0 kliniske forsøg** og **0 publikationer** direkte knyttet til denne indikation. Forudsigelsen bygger alene på modellen.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Hypertension (hypertensive lidelser) |
| Forudsagt ny indikation | Malign hypertensiv nyresygdom |
| TxGNN-forudsigelsesscore | 0,9942 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 7 af 8) |
| Antal markedsføringstilladelser | 8 (gyldige: 7) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Nebivolol (uofficiel oversættelse): »Virkningsmekanismen for det antihypertensive respons af BYSTOLIC er ikke endeligt fastlagt. Mulige faktorer, der kan være involveret, omfatter: nedsat hjertefrekvens, nedsat myokardiel kontraktilitet, formindskelse af det toniske sympatiske udløb til periferien fra cerebrale vasomotoriske centre, hæmning af reninaktivitet samt vasodilatation og nedsat perifer vaskulær modstand.« Engelsk originaltekst: "The mechanism of action of the antihypertensive response of BYSTOLIC has not been definitively established. Possible factors that may be involved include: decreased heart rate, decreased myocardial contractility, diminution of tonic sympathetic outflow to the periphery from cerebral vasomotor centers, suppression of renin activity and vasodilation and decreased peripheral vascular resistance." ([DailyMed: Bystolic (nebivolol hydrochloride) prescribing information, Allergan, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8b8ad213-1dc8-454e-a524-075685c0e1a8), version af 2024-08-01; hentet 2026-11-19). Ud fra almen viden er nebivolol en beta-1-selektiv betablokker med en yderligere kvælstofoxid (NO)-medieret karudvidende effekt, som formodes at opstå via aktivering af endotel-eNOS gennem beta-3-agonisme. Det er relevant for blodtrykskontrol og mulig beskyttelse af nyrernes kar.

Malign hypertensiv nyresygdom er en alvorlig form for forhøjet blodtryk med nyrepåvirkning, og den er derfor tæt knyttet til lægemidlets oprindelige indikation. Den høje score afspejler sandsynligvis denne nærhed i modellens sygdomsnetværk og ikke selvstændig evidens. Tilstanden er desuden en hypertensiv nødsituation, som normalt behandles med intravenøse lægemidler, så en oral betablokker er næppe førstevalg.

Den næstrangerende forudsigelse, malign renovaskulær hypertension (score 0,9942), har samme profil: Betablokade nedsætter reninfrigivelsen, hvilket er mekanistisk relevant, men der foreligger hverken forsøg eller litteratur.

---

## Evidens fra kliniske forsøg

Der er på nuværende tidspunkt ikke registreret relaterede kliniske forsøg for den forudsagte indikation.

---

## Litteraturevidens

Der foreligger på nuværende tidspunkt ingen relateret litteratur for malign hypertensiv nyresygdom.

Til sammenligning er der for den tredjerangerende forudsigelse, pulmonal hypertension som følge af lungesygdom og/eller hypoxi (score 0,9939), fundet 12 publikationer. De er overvejende indirekte (evidensniveau L4), og ingen af dem tester nebivolol direkte ved pulmonal hypertension:

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [36947849](https://pubmed.ncbi.nlm.nih.gov/36947849/) | 2023 | Præklinisk (dyr) | Can J Physiol Pharmacol | Nebivolol beskyttede mod methotrexatinduceret nyretoksicitet hos rotter via AKT1/Hif-1α/eNOS |
| [34693844](https://pubmed.ncbi.nlm.nih.gov/34693844/) | 2022 | Præklinisk (dyr) | Drug Chem Toxicol | Nebivolol afbødede methotrexatinduceret leverskade via samme signalvej |
| [35202159](https://pubmed.ncbi.nlm.nih.gov/35202159/) | 2022 | Præklinisk (in vitro) | Toxins | Beskyttende effekt mod oxidativt stress fremkaldt af aristolochiasyre i endotelceller |
| [32128711](https://pubmed.ncbi.nlm.nih.gov/32128711/) | 2020 | Præklinisk (dyr) | Pharmacol Rep | Nyrebeskyttende effekt i rottemodeller for akut nyreskade |
| [23506636](https://pubmed.ncbi.nlm.nih.gov/23506636/) | 2013 | Klinisk sammenlignende | Int J Cardiol | CARNEBI: carvedilol, nebivolol og bisoprolol sammenlignet ved moderat hjertesvigt |
| [21883997](https://pubmed.ncbi.nlm.nih.gov/21883997/) | 2012 | Randomiseret, placebokontrolleret | Cardiovasc Ther | Nebivolol og carvedilol og fysisk præstation i stor højde hos raske |
| [21045724](https://pubmed.ncbi.nlm.nih.gov/21045724/) | 2011 | Klinisk fysiologisk | J Hypertens | Selektiv og ikke-selektiv betablokade og 24-timers blodtryk under hypobar hypoxi |
| [19789971](https://pubmed.ncbi.nlm.nih.gov/19789971/) | 2009 | Review | Cardiovasc Drugs Ther | Betablokkeres effekt på lungefunktion ved hjertesvigt |

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28103390802 | Hypoloc | tabletter | Nebivololhydrochlorid | Gyldig |
| 28107225924 | Hypoloc | tabletter | Nebivololhydrochlorid | Gyldig |
| 28106471020 | Nebivolol "Accord" | tabletter | Nebivololhydrochlorid | Gyldig |
| 28106177618 | Nebivolol "Krka" | tabletter | Nebivololhydrochlorid | Gyldig |
| 28104095707 | Nebivolol "Orion" | tabletter | Nebivololhydrochlorid | Gyldig |

Tabellen viser 5 af 8 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

Dublock (monopræparat) blev afregistreret 2026-10-08, mens Hypoloc Comp (kombinationspræparat) er gyldig; antal og status for de øvrige tilladelser står i Hurtigt overblik og i tabellen under markedsinformationen.

<!-- review:begin dk-lic-20261112-nebivolol-1 -->

> **Rettelse ved gennemgang (2026-11-17)**: Oprindeligt stod der: "Begge tilladelser er gyldige nationale tilladelser for monopræparater." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler og liste over afregistrerede lægemidler (hentet 2026-11-17): 28104444608 Dublock afregistreret 2026-10-08. De aktuelle tal står i hurtigt overblik. Kilde: [Lægemiddelstyrelsen: Afregistrerede lægemidler (Excel-fil, opdateres dagligt)](https://laegemiddelstyrelsen.dk/LinkArchive.ashx?id=E2B34167E69C41B1BD6C30FC7C218DE5&lang=da); [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261112-nebivolol-1 -->

---

## Sikkerhedsovervejelser

Produktresuméets advarsler og kontraindikationer er ikke tilgængelige i de indsamlede data. Følgende kommer fra TxGNN-modellen (deep learning) og er ikke hentet fra produkttekst. Scoren afspejler muligvis ligheder, som modellen har lært mellem beslægtede sygdomme, og ikke biologisk evidens:

- **Kontraindikationer i videngrafen**: leversvigt, leversygdom, galdeblæresygdom, diabetes mellitus, diabetisk ketoacidose, perifer vaskulær sygdom, claudicatio intermittens, perifer arteriel sygdom, hypoglykæmi, atrioventrikulært blok, bronkial sygdom, sick sinus-syndrom (herunder familiært).
- **Lægemiddelinteraktioner**: 207 interaktioner er registreret. Blandt de viste er de fleste af moderat grad, fx epinephrin, hydrocortison, dexamethason, bupropion, morfin, atropin, canagliflozin, dapagliflozin og chlorpropamid. Acetylsalicylsyre og magnesiumoxid er af mindre betydning.
- **Respiratorisk forsigtighed**: Betablokkere kan påvirke luftvejs- og lungefunktionen hos patienter med lungesygdom. Beta-1-selektivitet mindsker, men fjerner ikke, denne bekymring. Ved pulmonal hypertension er der desuden bekymring for højre ventrikels funktion.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er alene modelbaseret (evidensniveau L5) uden kliniske forsøg eller litteratur for malign hypertensiv nyresygdom. Den høje score afspejler sandsynligvis nærhed til den godkendte hypertensionsindikation, og tilstanden behandles normalt med intravenøse lægemidler.

**For at komme videre er følgende nødvendigt:**
- Data om virkningsmekanisme (MOA) fra DrugBank
- Advarsler og kontraindikationer fra produktresuméet hos Lægemiddelstyrelsen
- Systematisk litteratursøgning og søgning efter kliniske forsøg specifikt for malign hypertensiv nyresygdom og renovaskulær hypertension
- Klinisk vurdering af, om en oral betablokker overhovedet er relevant i en hypertensiv nødsituation
- Ekspertgennemgang af de øvrige forudsigelser (pulmonal hypertension og Braddock-syndrom), som kun har indirekte eller ingen evidens

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-17 | Rettet: “Begge tilladelser er gyldige nationale tilladelser for monopræparater.” → “Begge er nationale tilladelser; Dublock (monopræparat) blev afregistreret 2026-10-08, mens Hypoloc Comp (kombinationspræparat) er gyldig.” | Rettet (revideret 2026-11-24; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: Afregistrerede lægemidler (Excel-fil, opdateres dagligt)](https://laegemiddelstyrelsen.dk/LinkArchive.ashx?id=E2B34167E69C41B1BD6C30FC7C218DE5&lang=da); [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Bystolic (nebivolol hydrochloride) prescribing information, Allergan, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8b8ad213-1dc8-454e-a524-075685c0e1a8) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

