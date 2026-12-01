---
layout: default
title: Finasteride
parent: Kun modelforudsigelse (L5)
nav_order: 358
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
description: "Finasteride: forudsagt ny indikation Ambras-type hypertrichosis universalis congenita (evidensniveau L5). Oprindelig indikation: Benign prostatahyperplasi"
monitor_inn: "finasteride"
predicted_indications: ["Ambras type hypertrichosis universalis congenita", "hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "familial isolated trichomegaly"]
---

# Finasteride
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **6** stk.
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

## Finasterid: Fra benign prostatahyperplasi til Ambras-type hypertrichosis universalis congenita
{: .text-alpha }

## Resumé

Finasterid er en 5-alfa-reduktasehæmmer, som oprindeligt anvendes til behandling af **benign prostatahyperplasi**.
TxGNN-modellen forudsiger, at lægemidlet kan have effekt på **Ambras-type hypertrichosis universalis congenita**, men der foreligger **ingen kliniske forsøg** og **ingen publikationer** for netop denne indikation.
Forudsigelsen er udelukkende beregningsbaseret og bør derfor tolkes med stor forsigtighed.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Benign prostatahyperplasi (indikationsteksten i den danske godkendelse er ikke angivet i de indsamlede data) |
| Forudsagt ny indikation | Ambras-type hypertrichosis universalis congenita |
| TxGNN-forudsigelsesscore | 0,9999 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 12 af 12) |
| Antal markedsføringstilladelser | 12 (gyldige: 12) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen rimelig – eller ikke?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Finasteride (uofficiel oversættelse): »Udviklingen og forstørrelsen af prostatakirtlen er afhængig af det potente androgen 5α-dihydrotestosteron (DHT). Type II-5α-reduktase metaboliserer testosteron til DHT i prostatakirtlen, leveren og huden. […] Finasterid er en kompetitiv og specifik hæmmer af type II-5α-reduktase, som den langsomt danner et stabilt enzymkompleks med.« Engelsk originaltekst: "The development and enlargement of the prostate gland is dependent on the potent androgen, 5α-dihydrotestosterone (DHT). Type II 5α-reductase metabolizes testosterone to DHT in the prostate gland, liver and skin. […] Finasteride is a competitive and specific inhibitor of Type II 5α-reductase with which it slowly forms a stable enzyme complex." ([DailyMed: Proscar (finasteride) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6f988153-fc74-4ca4-b29a-111f750c4a4b), version af 2026-03-18; hentet 2026-11-19). Finasterid er dog kendt som en type II 5-alfa-reduktasehæmmer, der sænker dihydrotestosteron (DHT). Effekten er veldokumenteret ved benign prostatahyperplasi og ved androgenetisk alopeci.

Ambras-syndrom er en medfødt tilstand, som skyldes genomiske omlejringer, der påvirker reguleringen af TRPS1. Den øgede hårvækst er ikke kendt for at være androgen- eller DHT-drevet. Et plausibelt mekanistisk link er derfor ikke påvist. Den meget høje modelscore stammer fra TxGNN-modellen (deep learning) og afspejler sandsynligvis ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens.

### Øvrige forudsagte indikationer

| Rang | Sygdom | TxGNN-score | Evidensniveau | Kommentar |
|---|---|---|---|---|
| 2 | Hypertrichosis | 0,9999 | L5 | Hypertrichosis er per definition ikke androgenafhængig; svagt mekanistisk match. Kun indirekte litteratur. |
| 3 | Misdannelsessyndrom med tand- og/eller parodontal komponent | 0,9999 | L5 | Intet identificerbart mekanistisk link. |
| 4 | Syndrom med Dandy-Walker-misdannelse som hovedtræk | 0,9999 | L5 | Ingen plausibel mekanisme. |
| 5 | Isoleret genetisk hårskaftsabnormitet | 0,9999 | L5 | Strukturelle skaftdefekter er generelt ikke androgendrevne; spekulativt. |
| 6 | Familiær isoleret trichomegali | 0,9915 | L5 | Løs, hypotetisk sammenhæng; effektretningen er uklar. |

---

## Klinisk evidens fra forsøg

Der er for tiden ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der foreligger ingen litteratur for den primære forudsigelse (Ambras-type hypertrichosis). For den næstrangerede forudsigelse, hypertrichosis, er der fire publikationer, som kun giver indirekte kontekst:

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [12223963](https://pubmed.ncbi.nlm.nih.gov/12223963/) | 2002 | Review | Annales de dermatologie et de venereologie | Gennemgang af udredning og behandling af hirsutisme og hypertrichosis hos voksne; hypertrichosis opstår uden for androgenafhængige områder og er ofte iatrogen (fx minoxidil, ciclosporin) |
| [10330884](https://pubmed.ncbi.nlm.nih.gov/10330884/) | 1999 | Review | Therapeutische Umschau | Oversigt over nye behandlingsmuligheder ved androgenetisk alopeci og hirsutisme |
| [12942187](https://pubmed.ncbi.nlm.nih.gov/12942187/) | 2003 | Review | Der Hautarzt | Nye og etablerede metoder ved hårsygdomme, herunder finasterid ved mandligt hårtab og laserfjernelse af hår ved hypertrichosis/hirsutisme |
| [12444520](https://pubmed.ncbi.nlm.nih.gov/12444520/) | 2002 | Metode/teknologi | Der Hautarzt | TrichoScan, et digitalt instrument til håranalyse; ingen test af finasterid |

Ingen af publikationerne viser, at finasterid er undersøgt ved hypertrichosis.

---

## Oplysninger om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106153918 | Finasterid "Amarox" | filmovertrukne tabletter | FINASTERID | Gyldig |
| 28104076107 | Finasterid "Aurobindo" | filmovertrukne tabletter | FINASTERID | Gyldig |
| 28107601026 | Finasterid "Epione" | filmovertrukne tabletter | FINASTERID | Gyldig |
| 28107601926 | Finasterid "Nordic Prime" | filmovertrukne tabletter | FINASTERID | Gyldig |
| 28104194407 | Finasterid "Stada" | filmovertrukne tabletter | FINASTERID | Gyldig |

Tabellen viser 5 af 12 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Kontraindikationer/risici fra vidensgrafen** (ikke fra produktresumétekst): Der er registreret forbindelser til **leversygdom** og **galdeblæresygdom**.
- **Lægemiddelinteraktioner**: Der er identificeret 465 mulige interaktioner (kilde: DDInter), men alvorlighedsgraden er angivet som "ukendt". Eksempler: calcitriol, doxycyclin, clotrimazol, famotidin, acetylsalicylsyre, amoxicillin, bupropion, pantoprazol, glimepirid, metformin, omeprazol, morfin og rosiglitazon.
- **Fosterskader**: Der er teoretisk bekymring for mandlige fostres udvikling, hvilket rejser særlige sikkerhedsspørgsmål ved brug i udviklingsmæssige sammenhænge.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger kun på en beregningsmodel (evidensniveau L5) uden kliniske forsøg eller publikationer. Der er desuden ikke påvist et mekanistisk link, da Ambras-syndrom ikke er kendt som androgen-/DHT-drevet.

**For at komme videre kræves:**
- Hentning af den danske produktinformation (godkendte indikationer, advarsler og kontraindikationer) fra Lægemiddelstyrelsen
- Detaljerede data om virkningsmekanisme (MOA) fra DrugBank
- Prækliniske eller mekanistiske studier, der undersøger, om DHT-sænkning har betydning ved TRPS1-relateret hypertrichosis
- Litteraturgennemgang af case reports eller serier med finasterid ved medfødte hypertrichosis-syndromer
- Vurdering af sikkerhed, herunder teratogent potentiale og anvendelse hos børn

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Proscar (finasteride) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6f988153-fc74-4ca4-b29a-111f750c4a4b) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

