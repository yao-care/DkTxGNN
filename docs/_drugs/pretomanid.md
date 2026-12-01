---
layout: default
title: Pretomanid
parent: Kun modelforudsigelse (L5)
nav_order: 683
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Pretomanid: forudsagt ny indikation Candidiasis (evidensniveau L5). Oprindelig indikation: Ikke angivet i de indsamlede data (godkendelsesteksten er tom)"
monitor_inn: "Pretomanid"
predicted_indications: ["candidiasis", "leprosy", "coronary artery disease", "myocardial ischemia", "anomalous left coronary artery from the pulmonary artery"]
---

# Pretomanid
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **5** stk.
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

## Pretomanid: Fra tuberkulose til candidiasis
{: .text-alpha }

## Opsummering

Pretomanid er et tuberkulosemiddel (nitroimidazooxazin), der i Lægemiddelstyrelsens data findes som tabletter. Den primære TxGNN-forudsigelse er **candidiasis**, men der findes **ingen kliniske forsøg** og **ingen publikationer** om denne indikation. Forudsigelsen bygger udelukkende på en videnbaseret model.

<!-- review:begin dk-lic-20261201s-pretomanid-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Pretomanid er et tuberkulosemiddel (nitroimidazooxazin), der er markedsført i Danmark som tabletter." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-pretomanid-1 -->

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke angivet i de indsamlede data (godkendelsesteksten er tom) |
| Forudsagt ny indikation | Candidiasis |
| TxGNN-forudsigelsesscore | 0,9969 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

## Hvorfor er forudsigelsen (ikke) rimelig?

Ifølge afsnittene »Mechanism of Action« og »Microbiology« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Pretomanid (uofficiel oversættelse): »Pretomanid er et nitroimidazooxazin-antimykobakterielt lægemiddel. […] Pretomanid tablet er et nitroimidazooxazin-antimykobakterielt lægemiddel. Pretomanid dræber aktivt replikerende M. tuberculosis ved at hæmme biosyntesen af mykolsyre og derved blokere dannelsen af cellevæggen. Under anaerobe forhold virker pretomanid mod ikke-replikerende bakterier som en respirationsgift efter frigivelse af nitrogenoxid.« Engelsk originaltekst: "Pretomanid is a nitroimidazooxazine antimycobacterial drug. […] Pretomanid Tablet is a nitroimidazooxazine antimycobacterial drug. Pretomanid kills actively replicating M. tuberculosis by inhibiting mycolic acid biosynthesis, thereby blocking cell wall production. Under anaerobic conditions, against non-replicating bacteria, pretomanid acts as a respiratory poison following nitric oxide release." ([DailyMed: pretomanid prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f1906fc9-cb3c-4e13-8a4a-da76100c1bf3), version af 2024-11-15; hentet 2026-11-19). Ud fra almen viden er pretomanid et prodrug, der aktiveres af nitroreduktasen Ddn i *Mycobacterium tuberculosis*. Det frigiver reaktive kvælstofforbindelser (bl.a. nitrogenoxid) og hæmmer syntesen af mykolsyre.

Svampe som *Candida* har ikke en tilsvarende aktiveringsvej og er ikke kendt for at være følsomme over for denne mekanisme. Det biologiske grundlag for forudsigelsen er derfor svagt. Den høje score stammer fra TxGNN-modellen (deep learning) og afspejler muligvis ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

## Andre forudsagte indikationer (kort)

| Forudsagt indikation | Score | Evidensniveau | Vurdering |
|------|------|------|------|
| Candidiasis | 0,9969 | L5 | Hold. Ingen evidens, svagt mekanistisk grundlag |
| Leprae (spedalskhed) | 0,9927 | L5 | Forskningsspørgsmål. Plausibel i princippet, da *M. leprae* er beslægtet med *M. tuberculosis*, men det er uklart, om bakterien har den nødvendige aktiveringsvej (Ddn/F420-afhængig nitroreduktase) |
| Koronararteriesygdom | 0,9925 | L5 | Hold. Ingen mekanistisk sammenhæng |
| Myokardieiskæmi | 0,9917 | L5 | Hold. Ingen mekanistisk sammenhæng |
| Anomal venstre koronararterie fra lungearterien | 0,9908 | L5 | Hold. Medfødt strukturel anomali, behandles kirurgisk |

## Dokumentation fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret for candidiasis. Det gælder også de øvrige forudsagte indikationer.

## Litteraturevidens

Der er ingen relateret litteratur for candidiasis. For spedalskhed (nr. 2 på listen) er der koblet otte publikationer, men **ingen omhandler spedalskhed**. Alle handler om lægemiddelresistent tuberkulose og er kun indirekte evidens for pretomanids antimykobakterielle aktivitet. Et udvalg:

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [41263908](https://pubmed.ncbi.nlm.nih.gov/41263908/) | 2025 | Review | Archives of Microbiology | Omfattende gennemgang af pretomanid ved lægemiddelresistent lungetuberkulose (BPaL) |
| [41876996](https://pubmed.ncbi.nlm.nih.gov/41876996/) | 2026 | Kohorte | BMC Infectious Diseases | Effekt og sikkerhed af BPaLM ved lægemiddelresistent tuberkulose i Etiopien |
| [41080099](https://pubmed.ncbi.nlm.nih.gov/41080099/) | 2025 | Kohorte | Pan African Medical Journal | Behandlingsresultater med BPaL/BPaLM i det sydøstlige Nigeria |
| [38180980](https://pubmed.ncbi.nlm.nih.gov/38180980/) | 2024 | Politisk analyse | PLoS One | Forventet global udbredelse af 6-måneders regimer mod resistent tuberkulose frem mod 2026 |
| [34992077](https://pubmed.ncbi.nlm.nih.gov/34992077/) | 2022 | Budgetanalyse | BMJ Global Health | Budgetmæssige konsekvenser af BPaL ved XDR-tuberkulose |
| [34271884](https://pubmed.ncbi.nlm.nih.gov/34271884/) | 2021 | Spørgeskemaundersøgelse | BMC Public Health | Acceptabilitet og gennemførlighed af BPaL |
| [37291443](https://pubmed.ncbi.nlm.nih.gov/37291443/) | 2023 | Præklinisk | AAPS PharmSciTech | Inhalerede second-line-kandidater, herunder pretomanid-analog |
| [41354901](https://pubmed.ncbi.nlm.nih.gov/41354901/) | 2025 | Genomisk overvågning | Communications Medicine | Helgenomsekventering til påvisning af XDR-tuberkulose i Etiopien |

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106248519 | Dovprela | tabletter | Pretomanid | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

## Sikkerhedsovervejelser

Der er ikke tilgængelige data om advarsler og kontraindikationer i de indsamlede data. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

**Lægemiddelinteraktioner** (14 registrerede). De vigtigste:

- **Alvorlige (Major):** dexamethason, lumacaftor, apalutamid, dabrafenib, mitotan, lorlatinib, enzalutamid
- **Moderate:** empagliflozin, sitagliptin, somatropin, somatrem, baricitinib, clofarabin, methotrexat

Bemærk desuden, at der i vurderingen af koronarsygdom er peget på leversikkerhed og QT-overvejelser i kombinationsregimer som potentielle bekymringer.

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen om candidiasis er alene modelbaseret (L5) uden kliniske forsøg eller litteratur, og det mekanistiske grundlag er svagt, da svampe mangler pretomanids aktiveringsvej. Af de forudsagte indikationer er kun spedalskhed (L4) værd at forfølge som forskningsspørgsmål.

**For at komme videre kræves:**
- Data om virkningsmekanisme (MOA) og den godkendte indikationstekst fra produktresuméet
- Sikkerhedsdata (advarsler og kontraindikationer) fra produktresuméet
- For candidiasis: in vitro-følsomhedstest af *Candida*-arter, før yderligere arbejde overvejes
- For spedalskhed: genomisk undersøgelse af, om *M. leprae* har Ddn/F420-aktiveringsvejen, samt in vitro- eller musefodsålstudie af følsomhed

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: pretomanid prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f1906fc9-cb3c-4e13-8a4a-da76100c1bf3) |
| 2026-12-01 | „markedsført i Danmark som tabletter“ → „findes i Lægemiddelstyrelsens data som tabletter“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

