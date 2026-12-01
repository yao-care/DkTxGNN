---
layout: default
title: Itraconazole
parent: Kun modelforudsigelse (L5)
nav_order: 462
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "itraconazole"
predicted_indications: ["pneumocystosis"]
description: "Itraconazole: forudsagt ny indikation Pneumocystose (pneumocystosis) (evidensniveau L5). I Danmark, markedsføringstilladelser: 7 (gyldige: 7)"
---

# Itraconazole
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **1** stk.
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

## Itraconazole: Pneumocystose (pneumocystosis)
{: .text-alpha }

## Resumé i én sætning

Itraconazol er et bredspektret svampemiddel (azol), der oprindeligt anvendes mod bl.a. candidiasis, aspergillose og histoplasmose.
TxGNN-modellen forudsiger, at det kan have effekt mod **pneumocystose**,
men der er **ingen registrerede kliniske forsøg** og kun **20 publikationer** (primært oversigtsartikler og case-rapporter), som ikke dokumenterer effekt direkte.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Pneumocystose (pneumocystosis) |
| TxGNN-forudsigelsesscore | 0.9934 |
| Evidensniveau | L5 (kun modelforudsigelse; litteraturen indeholder ingen studier af itraconazol mod pneumocystose) |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 7 af 7) |
| Antal markedsføringstilladelser | 7 (gyldige: 7) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen rimelig?

Itraconazol hæmmer svampeenzymet CYP51 (lanosterol 14-alfa-demethylase) og blokerer dermed syntesen af ergosterol i svampens cellemembran. Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Itraconazole (uofficiel oversættelse): »In vitro-studier har vist, at itraconazol hæmmer den cytokrom P450-afhængige syntese af ergosterol, som er en vital bestanddel af svampecellemembraner.« Engelsk originaltekst: "In vitro studies have demonstrated that itraconazole inhibits the cytochrome P450-dependent synthesis of ergosterol, which is a vital component of fungal cell membranes." ([DailyMed: Sporanox (itraconazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4d555fa-787c-40fb-bb7d-b0d4f7318fd0), version af 2026-07-13; hentet 2026-11-19).

*Pneumocystis jirovecii* er taksonomisk en svamp, men dens cellemembran indeholder overvejende kolesterol frem for ergosterol. Azoler forventes derfor kun at have begrænset aktivitet. Den høje score kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme (fx pneumocystose og de godkendte svampeindikationer histoplasmose og aspergillose), snarere end biologisk evidens eller en dokumenteret mekanisme.

Itraconazol har god lungepenetration (data for epitelial lining fluid, PMID 21973267), hvilket understøtter biologisk plausibilitet, men ikke i sig selv effekt. Standardbehandling og -profylakse af pneumocystose er i øvrigt trimethoprim-sulfamethoxazol.

---

## Kliniske forsøg

Der er aktuelt ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Litteraturen handler primært om opportunistiske infektioner hos immunsvækkede patienter, hvor pneumocystose optræder som samtidig eller differentialdiagnostisk tilstand. Ingen publikationer viser effekt af itraconazol mod pneumocystose.

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [21973267](https://pubmed.ncbi.nlm.nih.gov/21973267/) | 2011 | Review | Clin Pharmacokinet | Gennemgang af antimykotikas penetration til lungernes epitelvæske |
| [11737382](https://pubmed.ncbi.nlm.nih.gov/11737382/) | 2001 | Randomiseret, dobbeltblindet, placebokontrolleret fase 3-studie | HIV Med | Itraconazol som profylakse mod dybe svampeinfektioner hos HIV-patienter (ikke specifikt pneumocystose) |
| [15250025](https://pubmed.ncbi.nlm.nih.gov/15250025/) | 2004 | Review | Clin Infect Dis | Antimikrobiel profylakse ved febril neutropeni; trimethoprim-sulfamethoxazol er effektivt mod pneumocystis-pneumoni |
| [21418688](https://pubmed.ncbi.nlm.nih.gov/21418688/) | 2010 | Review | BMJ Clin Evid | Primær og sekundær profylakse af opportunistiske infektioner ved HIV |
| [2121456](https://pubmed.ncbi.nlm.nih.gov/2121456/) | 1990 | Review | Drugs | Behandling og profylakse af systemiske protozoinfektioner, herunder *Pneumocystis carinii* |
| [8397916](https://pubmed.ncbi.nlm.nih.gov/8397916/) | 1993 | Review | Curr Clin Top Infect Dis | Profylakse og behandling af infektioner hos knoglemarvstransplanterede |
| [8016481](https://pubmed.ncbi.nlm.nih.gov/8016481/) | 1993 | Review | Semin Respir Infect | Infektioner efter lungetransplantation |
| [36891307](https://pubmed.ncbi.nlm.nih.gov/36891307/) | 2023 | Case-rapport | Front Immunol | Samtidig *T. marneffei*- og *P. jirovecii*-infektion hos et barn med STAT1-mutation |
| [2233233](https://pubmed.ncbi.nlm.nih.gov/2233233/) | 1990 | Klinisk gennemgang | Medicine | Dissemineret histoplasmose ved AIDS: fund, diagnostik og behandling |
| [26036497](https://pubmed.ncbi.nlm.nih.gov/26036497/) | 2015 | Kohorte | Transplant Proc | Invasive svampeinfektioner efter nyretransplantation |

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28103435002 | Itraconazol "Stada" | kapsler, hårde | ITRACONAZOL | Gyldig |
| 28103701004 | Niddazol | kapsler, hårde | ITRACONAZOL | Gyldig |
| 28107122424 | Orungal | kapsler, hårde | ITRACONAZOL | Gyldig |
| 28101377789 | Sporanox | kapsler, hårde | ITRACONAZOL | Gyldig |
| 28107181124 | Sporanox | kapsler, hårde | ITRACONAZOL | Gyldig |

Tabellen viser 5 af 7 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

Dataene indeholder desuden 3 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet), som ikke er medtaget i tabellen eller i antallet ovenfor.

<!-- licenses:end -->

Bemærk: Produktet er ifølge navnet et veterinært præparat (Vet.). Der er ikke registreret humane itraconazolpræparater i de data, der er indsamlet til denne rapport.

---

## Sikkerhedsovervejelser

Følgende er baseret på vidensgrafens kontraindikationsrelationer (ikke på produktresuméets tekst) og skal verificeres mod godkendt produktresumé (SmPC):

- **Hjerte-kar:** langt QT-syndrom (herunder familiært), torsades de pointes, kongestiv hjerteinsufficiens/hjertesvigt, kardiomyopati (herunder hypertrofisk), iskæmisk hjertesygdom, koronarsygdom, hjerteklapsygdom, endomyokardiel fibrose
- **Lever og nyrer:** leversygdom, lægemiddelinduceret leverskade, nyresygdom, nedsat nyrefunktion, galdeblæresygdom
- **Lunger:** kronisk obstruktiv lungesygdom (KOL)
- **Nerve- og sansesystem:** perifer neuropati, synsforstyrrelser/blindhed, nedsat hørelse
- **Stofskifte:** kaliummangel, hypercalcæmi, nefrocalcinose, forstyrret fosfatstofskifte, achlorhydri

**Lægemiddelinteraktioner:** 360 interaktioner er registreret. Blandt de fremhævede er følgende af **alvorlig (major)** grad: loperamid, triamcinolon og budesonid. Moderate interaktioner omfatter bl.a. famotidin, ranitidin, cimetidin, omeprazol, rabeprazol, hydrocortison, dexamethason, betamethason, aprepitant og alosetron (syrehæmmende midler kan nedsætte optagelsen af itraconazol).

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Scoren kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Der er ingen kliniske forsøg, ingen studier af itraconazol mod pneumocystose, og den biologiske mekanisme (ergosterol-hæmning) passer dårligt til *Pneumocystis*, som primært har kolesterol i membranen. Der findes desuden en veletableret standardbehandling.

**For at komme videre kræves:**
- Præklinisk/in vitro-data for itraconazols aktivitet mod *P. jirovecii*
- Fuldstændige data om virkningsmekanisme
- Gennemgang af produktresumé (SmPC) for et humant itraconazolpræparat, da det danske registrerede produkt er veterinært
- Sikkerhedsvurdering af hjerte-, lever- og interaktionsrisici, før eventuelle kliniske studier overvejes

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Sporanox (itraconazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4d555fa-787c-40fb-bb7d-b0d4f7318fd0) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

