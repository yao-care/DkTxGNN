---
layout: default
title: Vernakalant
parent: Kun modelforudsigelse (L5)
nav_order: 881
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Vernakalant: forudsagt ny indikation Slagtilfælde (stroke disorder) (evidensniveau L5). Oprindelig indikation: Atrieflimren"
monitor_inn: "vernakalant"
predicted_indications: ["stroke disorder", "sick sinus syndrome 2, autosomal dominant", "sarcoglycanopathy", "Wildervanck syndrome", "ABri amyloidosis"]
---

# Vernakalant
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

## Vernakalant: Fra atrieflimren til slagtilfælde
{: .text-alpha }

## Opsummering

Vernakalant er et atrieselektivt antiarytmikum, der oprindeligt anvendes til behandling af atrieflimren (konvertering af nyopstået atrieflimren til sinusrytme).
TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **slagtilfælde (stroke disorder)**.
Der findes dog **ingen kliniske forsøg** og kun **7 publikationer** (primært oversigtsartikler om atrieflimren, ikke om slagtilfælde), så evidensen for netop denne retning er svag.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Atrieflimren (den danske godkendelsestekst er ikke angivet i de indsamlede data) |
| Forudsagt ny indikation | Slagtilfælde (stroke disorder) |
| TxGNN-forudsigelsesscore | 0,9983 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen rimelig?

Vernakalant blokerer tidligt aktiverende kaliumstrømme (IKur, IKACh) og frekvensafhængige natriumkanaler i atriet. Det konverterer nyopstået atrieflimren til sinusrytme. Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Vernakalant (uofficiel oversættelse): »Kir3.1/Kir3.4-blokker; blokker af den spændingsstyrede kaliumkanalsubenhed Kv1.5; HERG-blokker; blokker af den spændingsstyrede kaliumkanalsubenhed Kv4.3«. Engelsk originaltekst: "Kir3.1/Kir3.4 blocker; Voltage-gated potassium channel subunit Kv1.5 blocker; HERG blocker; Voltage-gated potassium channel subunit Kv4.3 blocker" ([ChEMBL CHEMBL2107383 (vernakalant hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2107383), CC BY-SA 3.0; hentet 2026-12-01).

Forbindelsen mellem atrieflimren og slagtilfælde er indirekte: Atrieflimren er en væsentlig årsag til kardioembolisk slagtilfælde. Rytmekontrol kunne derfor i teorien have betydning for slagtilfældsrisikoen.

Der er dog vigtige forbehold. Den fundne litteratur handler om behandling af atrieflimren og kardioversion, ikke om slagtilfældeudfald. Vernakalant er ikke vist at forebygge slagtilfælde, og kardioversion i sig selv indebærer en tromboemboliskrisiko, som kræver antikoagulation. Den høje score stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

---

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [22166900](https://pubmed.ncbi.nlm.nih.gov/22166900/) | 2012 | Oversigtsartikel | Lancet | Opdatering om behandling af atrieflimren, herunder risikostratificering for slagtilfælde og antikoagulation |
| [17371199](https://pubmed.ncbi.nlm.nih.gov/17371199/) | 2007 | Oversigtsartikel | Expert Opin Investig Drugs | Vernakalants mekanisme og udvikling til akut konvertering af atrieflimren |
| [19678722](https://pubmed.ncbi.nlm.nih.gov/19678722/) | 2009 | Oversigtsartikel | J Manag Care Pharm | Etablerede og nye farmakologiske muligheder ved atrieflimren |
| [22576674](https://pubmed.ncbi.nlm.nih.gov/22576674/) | 2012 | Oversigtsartikel | Curr Hypertens Rep | Kliniske forsøg med atrieflimren hos hypertensive, herunder dronedaron og vernakalant |
| [23553811](https://pubmed.ncbi.nlm.nih.gov/23553811/) | 2013 | Oversigtsartikel | Pharmacotherapy | Klinisk opdatering om håndtering af atrieflimren |
| [27292602](https://pubmed.ncbi.nlm.nih.gov/27292602/) | 2016 | Kohortestudie | Am J Emerg Med | Sikkerhed og effekt af farmakologisk kardioversion af nyopstået atrieflimren på akutmodtagelse, inkl. tromboemboli og død efter 30 dage |
| [25024989](https://pubmed.ncbi.nlm.nih.gov/25024989/) | 2014 | Oversigtsartikel | Heart Lung Vessels | Hovedtemaer i 2013 inden for kardiotorakal anæstesi, herunder atrieflimren og et nyt antiarytmikum |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28104569609 | Brinavess | koncentrat til infusionsvæske, opløsning | Vernakalanthydrochlorid | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

Der foreligger ikke tilstrækkelige sikkerhedsdata i de indsamlede data. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

Det kan dog bemærkes, at vernakalant blokerer natriumkanaler. Det kan i teorien forværre sinusknudedysfunktion, bradykardi eller ledningsforstyrrelser. Det er relevant for den forudsagte indikation nr. 2 (sick sinus syndrome), som derfor ikke er mekanistisk understøttet og kan indebære en sikkerhedsrisiko.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Der er ingen kliniske forsøg og ingen litteratur, der viser effekt af vernakalant på slagtilfælde. Den høje TxGNN-score synes at afspejle den kendte sammenhæng mellem atrieflimren og slagtilfælde. De øvrige forudsagte indikationer (bl.a. sarcoglycanopathy, Wildervanck syndrome og ABri-amyloidose) mangler mekanistisk grundlag. Deres scores stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

**For at komme videre kræves:**
- Hent og gennemgå produktresuméet for Brinavess fra Lægemiddelstyrelsen (advarsler og kontraindikationer mangler)
- Supplerende data om virkningsmekanisme (MOA) fra lægemiddeldatabasen
- Studier, der direkte undersøger slagtilfælde eller tromboemboliske hændelser efter vernakalant-kardioversion
- Vurdering af, om vernakalant kan tilføje noget ud over eksisterende antikoagulation og rytmekontrol

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra databasen ChEMBL | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [ChEMBL CHEMBL2107383 (vernakalant hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2107383) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

