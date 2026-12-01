---
layout: default
title: Epinephrine
parent: Kun modelforudsigelse (L5)
nav_order: 313
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Epinephrine: forudsagt ny indikation Obstruktiv lungesygdom (evidensniveau L5). Oprindelig indikation: Anafylaksi, astma, bronkitis, lavt blodtryk, lungeemfysem…"
monitor_inn: "epinephrine"
predicted_indications: ["obstructive lung disease", "Rienhoff syndrome", "respiratory malformation"]
---

# Epinephrine
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **3** stk.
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

## Adrenalin (epinephrin): Fra astma og anafylaksi til obstruktiv lungesygdom
{: .text-alpha }

## Resumé

Epinephrin (adrenalin) er et adrenergt lægemiddel, der oprindeligt anvendes til blandt andet anafylaksi, astma, bronkitis og lavt blodtryk.
TxGNN-modellen forudsiger, at det kan være effektivt ved **obstruktiv lungesygdom**,
og der er i de data, der er indsamlet til denne rapport, **15 kliniske forsøg** og **20 publikationer** inden for dette område. Det skal dog bemærkes, at en stor del af evidensen vedrører astma, som allerede er en kendt indikation.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Anafylaksi, astma, bronkitis, lavt blodtryk, lungeemfysem, åbenvinklet glaukom (fra vidensgrafen; der er ikke registreret godkendt indikationstekst for de danske produkter) |
| Forudsagt ny indikation | Obstruktiv lungesygdom |
| TxGNN-forudsigelsesscore | 0,9971 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger) |

---

## Hvorfor er denne forudsigelse rimelig?

Epinephrin er en ikke-selektiv adrenerg agonist. Aktivering af beta-2-receptorer afslapper den glatte muskulatur i bronkierne, mens aktivering af alfa-1-receptorer mindsker slimhindeødem og luftvejssekret. Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Epinephrine (uofficiel oversættelse): »Adrenalin virker på både alfa- og beta-adrenerge receptorer. Gennem sin virkning på alfa-adrenerge receptorer mindsker adrenalin den vasodilatation og øgede vaskulære permeabilitet, der opstår under anafylaksi, og som kan føre til tab af intravaskulært væskevolumen og hypotension.« Engelsk originaltekst: "Epinephrine acts on both alpha and beta-adrenergic receptors. Through its action on alpha-adrenergic receptors, epinephrine lessens the vasodilation and increased vascular permeability that occurs during anaphylaxis, which can lead to loss of intravascular fluid volume and hypotension." ([DailyMed: Auvi-Q (epinephrine) prescribing information, Sportpharm LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5f40988b-8365-4f7b-84d1-b88e053725cf), version af 2026-09-18; hentet 2026-11-19).

Det stemmer overens med de eksisterende anvendelser ved astma, bronkitis og emfysem. Evidensen for obstruktiv lungesygdom overlapper derfor i høj grad med en allerede etableret anvendelse. En reel udvidelse er brugen af inhaleret epinephrin ved bronkiolitis hos spædbørn (en obstruktiv luftvejstilstand), men her er evidensen blandet.

---

## Klinisk evidens

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedresultater |
|---------|------|------|------|---------|
| [NCT01357642](https://clinicaltrials.gov/study/NCT01357642) | Fase 3 | Afsluttet | 373 | 12 ugers effekt og sikkerhed af epinephrin-HFA-inhalator (E004) mod placebo og Primatene Mist ved astma |
| [NCT01476904](https://clinicaltrials.gov/study/NCT01476904) | Fase 3 | Afsluttet | 208 | 3 måneders sikkerhedsforlængelse af E004 ved astma |
| [NCT01460511](https://clinicaltrials.gov/study/NCT01460511) | Fase 3 | Afsluttet | 70 | 4 ugers effekt og sikkerhed af E004 hos børn (4-11 år) med astma |
| [NCT01737905](https://clinicaltrials.gov/study/NCT01737905) | Fase 3 | Afsluttet | 28 | Enkeltdosis E004 hos børn med astma (crossover) |
| [NCT01705964](https://clinicaltrials.gov/study/NCT01705964) | Fase 4 | Afsluttet | 49 | Intramuskulær epinephrin som tillæg ved svær astmaforværring hos børn |
| [NCT01834820](https://clinicaltrials.gov/study/NCT01834820) | Fase 4 | Afsluttet | 120 | Epinephrin, dexamethason og hypertont saltvand ved bronkiolitis hos børn |
| [NCT00817466](https://clinicaltrials.gov/study/NCT00817466) | Fase 4 | Ukendt | 500 | Optimal inhalationsbehandling til spædbørn med akut bronkiolitis |
| [NCT02585531](https://clinicaltrials.gov/study/NCT02585531) | Fase 2 | Ukendt | 100 | Epinephrin, dexamethason og hypertont saltvand ved bronkiolitis |
| [NCT00114478](https://clinicaltrials.gov/study/NCT00114478) | Ikke angivet | Ukendt | 600 | Epinephrin versus albuterol ved bronkiolitis |
| [NCT00622817](https://clinicaltrials.gov/study/NCT00622817) | Ikke angivet | Afsluttet | 65 | Adrenalininhalation versus næsedråber (xylometazolin) ved bronkiolitis |

Bemærk: Flere af forsøgene er farmakokinetiske studier på raske frivillige og giver ingen effektdata. De er ikke medtaget her.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [21678340](https://pubmed.ncbi.nlm.nih.gov/21678340/) | 2011 | Systematisk oversigt (Cochrane) | Cochrane Database Syst Rev | Epinephrin ved bronkiolitis; bronkodilatatorers effekt er usikker |
| [14974006](https://pubmed.ncbi.nlm.nih.gov/14974006/) | 2004 | Systematisk oversigt (Cochrane) | Cochrane Database Syst Rev | Tidligere Cochrane-oversigt over epinephrin ved bronkiolitis |
| [33893229](https://pubmed.ncbi.nlm.nih.gov/33893229/) | 2021 | Netværksmetaanalyse | Pediatrics | Sammenlignende effekt af behandlinger af bronkiolitis i akutsygehuse |
| [35093318](https://pubmed.ncbi.nlm.nih.gov/35093318/) | 2022 | RCT | J Pediatr | Kortikosteroider og inhaleret epinephrin ved bronkiolitis hos børn på intensivafdeling |
| [30488718](https://pubmed.ncbi.nlm.nih.gov/30488718/) | 2019 | Oversigtsartikel | Expert Rev Respir Med | Racemisk epinephrin, kortikosteroider, hypertont saltvand og højflowilt ved bronkiolitis |
| [35953216](https://pubmed.ncbi.nlm.nih.gov/35953216/) | 2022 | Oversigtsartikel | Emerg Med Clin North Am | Vurdering og behandling af astma- og KOL-forværringer på skadestuen |
| [21157348](https://pubmed.ncbi.nlm.nih.gov/21157348/) | 2011 | Oversigtsartikel | Curr Opin Pediatr | Ingen behandling har entydigt vist at ændre sygdomsforløbet ved bronkiolitis |
| [20876171](https://pubmed.ncbi.nlm.nih.gov/20876171/) | 2010 | Sundhedsøkonomisk analyse | Pediatrics | Omkostningseffektivitet af epinephrin og dexamethason ved bronkiolitis |
| [11940264](https://pubmed.ncbi.nlm.nih.gov/11940264/) | 2002 | Oversigtsartikel | Crit Care | Svær astma |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106241819 | Adrenalin "2care4" | injektionsvæske, opløsning | ADRENALINTARTRAT | Gyldig |
| 28105522114 | Adrenalin "Aguettant" | injektionsvæske, opløsning i fyldt injektionssprøjte | ADRENALINTARTRAT | Gyldig |
| 28106387220 | Adrenalin "Aguettant" | injektionsvæske, opløsning i fyldt injektionssprøjte | ADRENALINTARTRAT | Gyldig |
| 28105939617 | Adrenalin "Bradex" | injektionsvæske, opløsning | ADRENALINTARTRAT | Gyldig |
| 28106463820 | Adrenalin "Bradex" | injektionsvæske, opløsning | ADRENALINTARTRAT | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

Dataene indeholder desuden 2 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet), som ikke er medtaget i tabellen eller i antallet ovenfor.

<!-- licenses:end -->

Antal og status for tilladelserne står i Hurtigt overblik og i tabellen ovenfor; de indsamlede omfatter injektionsvæsker og en næsespray (EURneffy). Der er ikke fundet inhalationsprodukter med epinephrin i de indsamlede data.

<!-- review:begin dk-lic-20261112-epinephrine-1 -->

> **Rettelse ved gennemgang (2026-11-24)**: Oprindeligt stod der: "Alle tre tilladelser er gyldige og omfatter kun injektionsform." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler; det tidligere antal kom fra en ældre version af dataene. De aktuelle tal står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261112-epinephrine-1 -->

---

## Sikkerhedsovervejelser

- **Kontraindikationer/sygdomme med risiko (fra vidensgrafen, ikke fra produktresuméet):** hypertension, leversvigt og leversygdom, epilepsi, nyresygdom, diabetes og diabetisk ketoacidose, godartet prostataforstørrelse, atrieflimren, iskæmisk hjertesygdom og myokardieinfarkt, hjerteledningssygdom, pludseligt hjertestop, respirationssvigt, snævervinklet glaukom, myasthenia gravis, hyperthyroidisme, hjerte-kar-sygdom generelt samt kaliummangel.
- **Lægemiddelinteraktioner:** 1.212 interaktioner er registreret. Blandt de viste er **alvorlige (Major)** interaktioner med tricykliske antidepressiva (amitriptylin og amoxapin). Moderate interaktioner omfatter bl.a. betablokkere (atenolol, acebutolol, betaxolol), beta-2-agonister (formoterol, salbutamol, arformoterol), centralstimulerende midler (methylphenidat, amfetamin, atomoxetin), antidiabetika (acarbose, acetohexamid, alogliptin, albiglutid) og antipsykotika (amisulprid, aripiprazol, asenapin).

Oplysninger om advarsler og kontraindikationer fra de godkendte produktresuméer (SmPC) mangler i de indsamlede data. Se det godkendte produktresumé for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails**

**Begrundelse:**
Flere afsluttede fase 3-studier understøtter inhaleret epinephrin ved astma, men de dækker i høj grad en allerede kendt anvendelse. Den egentlige nye anvendelse (bronkiolitis hos spædbørn) har blandet evidens, og de danske produkter er godkendt som injektion og som næsespray (EURneffy), ikke til inhalation.

<!-- review:begin dk-lic-20261124c-epinephrine-1 -->

> **Rettelse ved gennemgang (2026-11-24)**: Oprindeligt stod der: "og de danske produkter er kun godkendt som injektion." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler. Lægemiddelstyrelsens liste har EURneffy (adrenalin, næsespray) ud over injektionspræparaterne. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261124c-epinephrine-1 -->

**For at komme videre kræves følgende:**
- Hentning af advarsler og kontraindikationer fra produktresuméerne (manglende data, som blokerer sikkerhedsscreeningen)
- Detaljerede data om virkningsmekanismen (MOA) fra DrugBank
- Afklaring af administrationsvej, da der ikke findes et godkendt inhalationsprodukt i Danmark
- Vurdering af sikkerhedsprofilen hos patienter med hjerte-kar-sygdom og ved samtidig brug af tricykliske antidepressiva og betablokkere

---

## Andre forudsagte indikationer (kort)

| Forudsagt indikation | TxGNN-score | Evidensniveau | Anbefaling |
|------|------|------|------|
| Fødevareafhængig anstrengelsesudløst anafylaksi | 0,9957 | L5 | Forskningsspørgsmål (ingen specifikke forsøg; understøttet indirekte af generel anafylaksilitteratur) |
| Rienhoff syndrom | 0,9957 | L5 | Hold (ingen forsøg, ingen litteratur, ingen mekanistisk forbindelse) |
| Luftvejsmisdannelse | 0,9956 | L3 | Hold (ét fase 1-forsøg om forbigående takypnø hos nyfødte; litteraturen er overvejende irrelevant) |

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-24 | Alle tre tilladelser er gyldige og omfatter kun injektionsform. | Rettet (revideret 2026-11-24; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Auvi-Q (epinephrine) prescribing information, Sportpharm LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5f40988b-8365-4f7b-84d1-b88e053725cf) |
| 2026-11-24 | og de danske produkter er kun godkendt som injektion. | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

