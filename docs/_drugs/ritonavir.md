---
layout: default
title: Ritonavir
parent: Kun modelforudsigelse (L5)
nav_order: 728
evidence_level: L5
indication_count: 3
monitor_inn: "RITONAVIR"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
last_modified_at: 2026-11-24
description: "Ritonavir: forudsagt ny indikation Feline acquired immunodeficiency syndrome (evidensniveau L5). I Danmark, markedsføringstilladelser: 12 (gyldige: 12)"
---

# Ritonavir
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

## Ritonavir: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## Resumé i én sætning

Ritonavir er en HIV-proteasehæmmer, som oprindeligt anvendes til behandling af HIV-infektion og AIDS (i vidensgrafen er også kronisk hepatitis C-infektion registreret).
TxGNN-modellen forudsiger, at lægemidlet kan have effekt mod **infektion med simian immundefektvirus (SIV)**.
Forudsigelsen understøttes af **0 kliniske forsøg** og **10 publikationer** (udelukkende dyremodel- og laboratoriedata), og der er ingen direkte humane data.

Bemærk: Rapporten omhandler den næstrangerede forudsigelse, da den har det mest relevante grundlag. Den højest rangerede forudsigelse (felint ervervet immundefektsyndrom) har ingen dokumentation, og den tredje (en sjælden neuroudviklingsforstyrrelse) har hverken dokumentation eller plausibel mekanisme. SIV-infektion er desuden ikke en human sygdom.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Feline acquired immunodeficiency syndrome |
| TxGNN-forudsigelsesscore | 0.9992 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 12 af 12) |
| Antal markedsføringstilladelser | 12 (gyldige: 12) |
| Anbefalet beslutning | Hold |

Evidensniveauet er L5, fordi ingen af de citerede studier undersøger ritonavir som behandling af SIV-infektion direkte i en måde, der kan understøtte en ny indikation. Studierne er dyremodel- eller laboratoriestudier, hvor ritonavir i højst to tilfælde indgår eksplicit.

---

## Hvorfor er forudsigelsen rimelig?

Ifølge afsnittene »Mechanism of Action« og »Microbiology« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Ritonavir (uofficiel oversættelse): »Ritonavir er et antiretroviralt lægemiddel. […] Ritonavir er en peptidomimetisk hæmmer af HIV-1-protease. Hæmning af HIV-protease gør enzymet ude af stand til at processere Gag-Pol-polyproteinprækursoren, hvilket fører til dannelse af ikke-infektiøse, umodne HIV-partikler.« Engelsk originaltekst: "Ritonavir is an antiretroviral drug. […] Ritonavir is a peptidomimetic inhibitor of the HIV-1 protease. Inhibition of HIV protease renders the enzyme incapable of processing the Gag-Pol polyprotein precursor which leads to production of non-infectious immature HIV particles." ([DailyMed: Norvir (ritonavir) prescribing information, AbbVie Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2849298e-de6e-47bb-8194-56e075b33fc3), version af 2026-07-23; hentet 2026-11-19). Ritonavir er ud fra almen farmakologisk viden en hæmmer af HIV-1-proteasen og anvendes også som farmakokinetisk booster via hæmning af CYP3A4. Dette er ikke bekræftet af de leverede data.

SIV er et lentivirus, der er nært beslægtet med HIV, og dets protease ligner HIV-1-proteasen. Et laboratoriestudie (PMID 12709355) viste, at SIVmac239 blev hæmmet af ritonavir med en 50 % effektiv koncentration på ca. 13 nM mod ca. 25 nM for HIV-1. Det gør en hæmning af viral protease mekanistisk plausibel.

Dyremodellerne (makaker) bruges primært som oversættelsesmodeller til HIV. Data understøtter derfor mest relevansen for HIV, hvor ritonavir allerede anvendes, og ikke en ny human indikation.

---

## Klinisk forsøgsevidens

Der er for øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [12709355](https://pubmed.ncbi.nlm.nih.gov/12709355/) | 2003 | In vitro | Antimicrob Agents Chemother | SIVmac239 hæmmet af indinavir, saquinavir og ritonavir (ritonavir ca. 13 nM mod ca. 25 nM for HIV-1) |
| [15040537](https://pubmed.ncbi.nlm.nih.gov/15040537/) | 2004 | In vitro | Antivir Ther | Aktivitet af 16 godkendte lægemidler mod HIV-2, SIV og SHIV; relevant for behandling og post-eksponeringsprofylakse |
| [12951220](https://pubmed.ncbi.nlm.nih.gov/12951220/) | 2003 | Dyrestudie | J Virol Methods | Makaker med SHIV 89.6P behandlet med AZT, 3TC og lopinavir/ritonavir; effekt på CD8-delmængde |
| [16973590](https://pubmed.ncbi.nlm.nih.gov/16973590/) | 2006 | Dyrestudie | J Virol | Hurtig viral nedgang hos SIV-inficerede makaker på kvadrupel antiretroviral behandling |
| [22737073](https://pubmed.ncbi.nlm.nih.gov/22737073/) | 2012 | Dyrestudie | PLoS Pathog | Kraftigt intensiveret ART gav langvarig viral suppression i SIV-makakmodel |
| [25033210](https://pubmed.ncbi.nlm.nih.gov/25033210/) | 2014 | Dyrestudie | PLoS One | Kombinations-ART og HDAC-hæmmer SAHA hos SIV-inficerede makaker |
| [34903055](https://pubmed.ncbi.nlm.nih.gov/34903055/) | 2021 | Dyrestudie/oversigt | mBio | Lentivirus persisterer i hjernen trods effektiv ART |
| [17350308](https://pubmed.ncbi.nlm.nih.gov/17350308/) | 2007 | Modelkonstruktion | Microbes Infect | Nyt SHIV med HIV-1-protease som værktøj til in vivo-test af proteasehæmmere |
| [12186895](https://pubmed.ncbi.nlm.nih.gov/12186895/) | 2002 | In vitro, mekanistisk | J Virol | Viral protease spalter HIV-1 Vif-proteinet |
| [9875393](https://pubmed.ncbi.nlm.nih.gov/9875393/) | 1998 | In vitro | Antivir Chem Chemother | Fluorquinolonderivatet K-12 aktivt mod bl.a. ritonavirresistent HIV-1 og SIV (anden stofklasse, indirekte) |

Kun to studier (PMID 12709355 og 12951220) nævner ritonavir direkte i de tilgængelige uddrag. Titler og uddrag er afkortede, så fuldtekstverifikation er nødvendig.

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28104456009 | Norvir | filmovertrukne tabletter | RITONAVIR | Gyldig |
| 28105462014 | Norvir | pulver til oral suspension | RITONAVIR | Gyldig |
| 28105812916 | Ritonavir "Accord" | filmovertrukne tabletter | RITONAVIR | Gyldig |
| 28105889316 | Ritonavir Viatris | filmovertrukne tabletter | RITONAVIR | Gyldig |
| 28106107718 | Aluvia | filmovertrukne tabletter | LOPINAVIR, RITONAVIR | Gyldig |

Tabellen viser 5 af 12 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

**Sygdomme registreret som kontraindikationer i vidensgrafen** (ikke fra produktresuméets tekst): bl.a. langt QT-syndrom, torsades de pointes, pancreatitis, leversygdom og levercirrose, hyperglykæmi, diabetes og diabetisk ketoacidose, hypertriglyceridæmi, hyperbilirubinæmi, hjerteledningssygdom, atrioventrikulær blok, kardiomyopati, koronarsygdom, pludseligt hjertestop, kronisk hepatitis B og hæmofili.

**Lægemiddelinteraktioner:** 100 interaktioner er registreret. Blandt de viste er følgende klassificeret som **alvorlige (Major)**: loperamid, triamcinolon og budesonid. Mange øvrige er moderate, bl.a. metformin, dexamethason, hydrocortison, clarithromycin, metronidazol, bupropion, aprepitant og flere antidiabetika.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Der findes ingen kliniske forsøg, og litteraturen består af laboratorie- og dyremodelstudier, hvoraf kun få direkte involverer ritonavir. SIV-infektion er ikke en human sygdom, så forudsigelsen understøtter ikke en ny human indikation, men har kun translationel relevans for HIV, hvor ritonavir allerede anvendes. Lægemidlets store interaktionsbyrde taler yderligere for forsigtighed.

**For at komme videre kræves følgende:**
- Fuldtekstgennemgang af de citerede studier for at afklare, om ritonavir er testet specifikt
- Data om virkningsmekanisme (MOA) fra DrugBank
- Produktresuméets advarsler og kontraindikationer fra Lægemiddelstyrelsen
- Afklaring af, om der overhovedet er et humant eller veterinært behandlingsbehov, som en repurposing-indsats skal adressere

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Norvir (ritonavir) prescribing information, AbbVie Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2849298e-de6e-47bb-8194-56e075b33fc3) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

