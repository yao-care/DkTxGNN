---
layout: default
title: Vildagliptin
parent: Kun modelforudsigelse (L5)
nav_order: 886
evidence_level: L5
indication_count: 9
monitor_inn: "VILDAGLIPTIN"
predicted_indications: ["focal stiff limb syndrome", "classic stiff person syndrome", "thiamine-responsive dysfunction syndrome", "opsismodysplasia", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
last_modified_at: 2026-11-24
description: "Vildagliptin: forudsagt ny indikation Focal stiff limb syndrome (evidensniveau L5). I Danmark, markedsføringstilladelser: mindst 20"
---

# Vildagliptin
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **9** stk.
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

## Vildagliptin: Focal stiff limb syndrome
{: .text-alpha }

## Resumé

Vildagliptin er et lægemiddel til behandling af type 2-diabetes. TxGNN-modellen forudsiger, at det kan have effekt på **fokalt stiff limb-syndrom**, men der er **ingen kliniske forsøg** og **ingen publikationer**, der undersøger denne sygdom direkte. Forudsigelsen bygger udelukkende på modellen.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Focal stiff limb syndrome |
| TxGNN-forudsigelsesscore | 0.9988 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Hold |

<!-- review:begin dk-lic-20261201p-vildagliptin-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Antal godkendelser / 1 national markedsføringstilladelse" Rækken var en ekstra, modelskrevet række med et fast antal, som ikke følger Lægemiddelstyrelsens ugentlige data; den er fjernet (gennemgang 2026-12-01). Aktuelle antal og status vedligeholdes af programmet i rækkerne »Markedsstatus i Danmark« og »Antal markedsføringstilladelser« i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201p-vildagliptin-1 -->

---

## Hvorfor er forudsigelsen rimelig?

Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Vildagliptin (uofficiel oversættelse): »Dipeptidylpeptidase IV-hæmmer«. Engelsk originaltekst: "Dipeptidyl peptidase IV inhibitor" ([ChEMBL CHEMBL142703 (vildagliptin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL142703), CC BY-SA 3.0; hentet 2026-11-19). Vildagliptin er kendt som en hæmmer af dipeptidylpeptidase-4 (DPP-4), og farmakologidata bekræfter DPP-4 som mål. Desuden er DPP-8, DPP-9 og TRPV4 registreret som mål. Virkningen er veldokumenteret ved type 2-diabetes.

Der er ikke identificeret nogen mekanistisk forbindelse mellem DPP-4-hæmning og fokalt stiff limb-syndrom. Forudsigelsen bør derfor betragtes som en hypotese, ikke som et grundlag for klinisk anvendelse.

### Øvrige forudsagte indikationer

Modellen forudsagde yderligere indikationer. Ingen af dem har støtte i kliniske forsøg:

| Rang | Sygdom | Score | Evidensniveau |
|---|---|---|---|
| 2 | Klassisk stiff person-syndrom | 0,9988 | L5 |
| 3 | Thiaminresponsivt dysfunktionssyndrom | 0,9987 | L5 |
| 4 | Opsismodysplasi | 0,9986 | L5 |
| 5 | Lægemiddelinduceret lokaliseret lipodystrofi | 0,9979 | L5 |
| 6 | Centrifugal lipodystrofi | 0,9978 | L5 |
| 7 | Trykinduceret lokaliseret lipoatrofi | 0,9978 | L5 |
| 8 | Idiopatisk lokaliseret lipodystrofi | 0,9976 | L5 |
| 9 | Pankreasagenesi | 0,9975 | L5 |

For pankreasagenesi er behandling biologisk usandsynlig, da vildagliptin forstærker inkretineffekten på eksisterende betaceller, som mangler ved denne tilstand. Et kasuistisk tilfælde fra 2026 beskriver desuden sandsynlig vildagliptinassocieret akut pankreatitis.

---

## Dokumentation fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er ingen litteratur, som direkte undersøger vildagliptin ved fokalt stiff limb-syndrom. Den eneste litteratur i datagrundlaget vedrører den 9. forudsagte indikation, pankreasagenesi, og er ikke dokumentation for effekt:

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [22071236](https://pubmed.ncbi.nlm.nih.gov/22071236/) | 2011 | Review | Clinical Therapeutics | Tolerabilitet af DPP-4-hæmmere ved type 2-diabetes |
| [18827867](https://pubmed.ncbi.nlm.nih.gov/18827867/) | 2008 | Review | Vascular Health and Risk Management | Vildagliptin og metformin som kombinationstablet ved type 2-diabetes |
| [33559163](https://pubmed.ncbi.nlm.nih.gov/33559163/) | 2021 | Præklinisk | Journal of Cellular Physiology | Dapagliflozin og pankreas-/nyreskade hos fede rotter (vildagliptin indgik som sammenligning) |
| [42539684](https://pubmed.ncbi.nlm.nih.gov/42539684/) | 2026 | Kasuistik | Cureus | Sandsynlig vildagliptinassocieret akut pankreatitis hos patient med velreguleret type 2-diabetes |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28103990706 | Galvus | tabletter | Vildagliptin | Gyldig |
| 28104391808 | Jalra | tabletter | Vildagliptin | Gyldig |
| 28105788716 | Vildagliptin "AET" | tabletter | Vildagliptin | Gyldig |
| 28105857316 | Vildagliptin "Krka" | tabletter | Vildagliptin | Gyldig |
| 28106681721 | Vildagliptin "Nio" | tabletter | Vildagliptin | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

<!-- licenses:end -->

Listen kan være ufuldstændig med hensyn til indikationstekst, men der er registreret både enkeltstofpræparater og kombinationspræparater med metformin (antal og status: se Hurtigt overblik og tabellen ovenfor). Administrationsvejen er oral.

<!-- review:begin dk-lic-20261124b-vildagliptin-1 -->

> **Rettelse ved gennemgang (2026-11-24)**: Oprindeligt stod der: "men der er registreret én gyldig enkeltstofgodkendelse." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05): Listen har mange godkendelser med vildagliptin, både som eneste aktive stof og i kombination med metformin. Antal og status for tilladelserne vedligeholdes af programmet i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261124b-vildagliptin-1 -->

---

## Sikkerhedsovervejelser

- **Farmakologiske mål**: Vildagliptin binder til DPP-4 (primært mål) samt DPP-8, DPP-9 og TRPV4. Der er ikke registreret specifikke lægemiddelinteraktioner med andre stoffer.
- **Sikkerhedssignal**: En kasuistik fra 2026 beskriver sandsynlig vildagliptinassocieret akut pancreatitis.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige oplysninger om advarsler og kontraindikationer.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende modelbaseret (evidensniveau L5), og der findes hverken kliniske forsøg, publikationer eller en kendt mekanistisk forbindelse til fokalt stiff limb-syndrom.

**For at komme videre kræves følgende:**
- Fuldstændige data om virkningsmekanisme og en vurdering af, om DPP-4-hæmning kan have relevans for sygdommens patologi
- Præklinisk eller kasuistisk evidens, der direkte vedrører fokalt stiff limb-syndrom
- Gennemgang af produktresuméet (SmPC) for advarsler og kontraindikationer, da disse data mangler
- Vurdering af relevansen af pankreatitis-signalet

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde (revideret 2026-11-20; tidligere version gemt i loggen) | [ChEMBL CHEMBL142703 (vildagliptin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL142703) |
| 2026-11-24 | men der er registreret én gyldig enkeltstofgodkendelse. | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | Ekstra række „Antal godkendelser“ i Hurtigt overblik fjernet (antal vedligeholdes af programmet) | Rettet (revideret 2026-12-01; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

