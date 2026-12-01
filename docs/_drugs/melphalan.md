---
layout: default
title: Melphalan
parent: Kun modelforudsigelse (L5)
nav_order: 527
evidence_level: L5
indication_count: 6
monitor_inn: "Melphalan"
predicted_indications: ["female breast carcinoma", "rectum mucinous adenocarcinoma", "colon mucinous adenocarcinoma", "gallbladder mucinous adenocarcinoma", "cervical mucinous adenocarcinoma", "endometrial mucinous adenocarcinoma"]
last_modified_at: 2026-11-24
description: "Melphalan: forudsagt ny indikation Kvindelig brystkarcinom (evidensniveau L5). Oprindelig indikation: Ingen godkendt indikationstekst i de danske data. Relation registrere…"
---

# Melphalan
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

## Melphalan: Fra ovarie­cancer til brystkræft (kvindelig brystkarcinom)
{: .text-alpha }

## Opsummering i én sætning

Melphalan er et alkylerende kemoterapeutikum. TxGNN-modellen (deep learning) forudsiger, at det kan have effekt ved **kvindelig brystkræft**. Der er **3 registrerede kliniske forsøg** og **20 publikationer** i den indsamlede data, men ingen af dem er et afgørende forsøg med moderne standardbehandling.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ingen godkendt indikationstekst i de danske data. Relation registreret i videngrafen: ovariecancer |
| Forudsagt ny indikation | Kvindelig brystkarcinom |
| TxGNN-forudsigelsesscore | 0,9967 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 8 af 8) |
| Antal markedsføringstilladelser | 8 (gyldige: 8) |
| Anbefalet beslutning | Proceed with Guardrails |

<!-- review:begin dk-lic-20261201r-melphalan-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Antal godkendelser / 1 national markedsføringstilladelse" Rækken var en ekstra, modelskrevet række med et fast antal, som ikke følger Lægemiddelstyrelsens ugentlige data; den er fjernet (gennemgang 2026-12-01). Aktuelle antal og status vedligeholdes af programmet i rækkerne »Markedsstatus i Danmark« og »Antal markedsføringstilladelser« i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201r-melphalan-1 -->

---

## Hvorfor er forudsigelsen rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Melphalan (uofficiel oversættelse): »Melphalan er et alkylerende stof af bischlorethylamintypen. Dets cytotoksicitet synes derfor at være relateret til omfanget af dets krydsbinding mellem DNA-strengene, sandsynligvis ved binding i N 7 -positionen i guanin.« Engelsk originaltekst: "Melphalan is an alkylating agent of the bischloroethylamine type. As a result, its cytotoxicity appears to be related to the extent of its interstrand cross-linking with DNA, probably by binding at the N 7 position of guanine." ([DailyMed: Evomela (melphalan) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69f55869-dc11-408e-8fc7-47634269a52c), version af 2026-09-15; hentet 2026-11-19). Melphalan er dog kendt som et bifunktionelt alkylerende nitrogen­mustard-stof, der danner tværbindinger mellem DNA-strengene. Det hæmmer delingen af hurtigt prolifererende celler, og mekanismen er relevant for brystkræftceller.

Præklinisk forskning peger desuden på, at BRCA1-defekte brysttumorer er særligt følsomme over for DNA-tværbindende stoffer, fordi deres evne til at reparere DNA ved homolog rekombination er nedsat.

Klinisk er melphalan hovedsageligt brugt i høj dosis som konditionering før autolog stamcellestøtte ved brystkræft. Den tilgang er i vid udstrækning gået af mode. TxGNN-scoren er en computerbaseret forudsigelse og er ikke i sig selv klinisk evidens.

---

## Evidens fra kliniske forsøg

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedfund |
|---------|------|------|------|---------|
| [NCT00003425](https://clinicaltrials.gov/study/NCT00003425) | Fase 1/2 | Afsluttet | 25 | Stigende dosis melphalan med autolog stamcellestøtte og amifostin som cellebeskyttelse. Giver især data om dosis og gennemførlighed |
| [NCT00523809](https://clinicaltrials.gov/study/NCT00523809) | Fase 2 | Afbrudt | 5 | Ikke-myeloablativ allogen transplantation med bevacizumab ved fremskredne solide tumorer. Melphalan sandsynligvis kun del af konditioneringen; for få deltagere til konklusioner |
| [NCT00003086](https://clinicaltrials.gov/study/NCT00003086) | Fase 1/2 | Afbrudt | 12 | Samarium-153 i dobbelt sekventiel autolog transplantation ved stadie IV brystkræft. Melphalans enkeltbidrag kan ikke adskilles |

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [7595708](https://pubmed.ncbi.nlm.nih.gov/7595708/) | 1995 | Randomiseret forsøg | J Clin Oncol | Vinorelbin sammenlignet med melphalan ved antracyklin-refraktær fremskreden brystkræft |
| [6991733](https://pubmed.ncbi.nlm.nih.gov/6991733/) | 1980 | Klinisk forsøg | JAMA | Adjuverende melphalan vs. CFP vs. CFP+BCG ved stadie II–III brystkræft (173 patienter) |
| [7042073](https://pubmed.ncbi.nlm.nih.gov/7042073/) | 1982 | Opfølgning | Cancer | Melphalan alene gav i første fase højere recidivrate end kombinationsregimerne |
| [12189532](https://pubmed.ncbi.nlm.nih.gov/12189532/) | 2002 | Fase 2 | Bone Marrow Transplant | Sekventiel højdosis kemoterapi med paclitaxel, melphalan, cyclophosphamid, thiotepa og carboplatin ved responderende metastatisk brystkræft |
| [10918405](https://pubmed.ncbi.nlm.nih.gov/10918405/) | 2000 | Klinisk undersøgelse | Bone Marrow Transplant | Højdosis busulfan, melphalan og thiotepa som konsolidering ved højrisiko-brystkræft (121 patienter) |
| [12732881](https://pubmed.ncbi.nlm.nih.gov/12732881/) | 2003 | Retrospektiv | Bone Marrow Transplant | Thiotepa, melphalan og carboplatin med autolog stamcelletransplantation ved metastatisk brystkræft (27 patienter) |
| [6203662](https://pubmed.ncbi.nlm.nih.gov/6203662/) | 1984 | Klinisk serie | Cancer Chemother Pharmacol | Mitomycin C, melphalan og methotrexat: 40 % responderede ved dissemineret brystkræft |
| [9404925](https://pubmed.ncbi.nlm.nih.gov/9404925/) | 1997 | Fase 1/2 | Bone Marrow Transplant | Højdosis melphalan, mitoxantron og carboplatin med stamcellestøtte ved fremskreden ovarie- eller brystkræft |
| [7602368](https://pubmed.ncbi.nlm.nih.gov/7602368/) | 1995 | Oversigtsartikel | J Clin Oncol | Oversigt over højdosis intravenøs melphalan |
| [27381626](https://pubmed.ncbi.nlm.nih.gov/27381626/) | 2016 | Præklinisk (PDX-model) | J Natl Cancer Inst | Resistensmekanismer i BRCA1-defekt brystkræft |

De fleste studier er gamle, små og ofte uden kontrolgruppe. Flere indgår som led i kombinationsregimer, så melphalans egen effekt kan ikke udledes.

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28103204700 | Alkeran | filmovertrukne tabletter | Melphalan | Gyldig |
| 28106035017 | Alkeran | filmovertrukne tabletter | Melphalan | Gyldig |
| 28106485220 | Alkeran | filmovertrukne tabletter | Melphalan | Gyldig |
| 28107429025 | Alkeran | filmovertrukne tabletter | Melphalan | Gyldig |
| 28106100018 | Melphalan "Macure" | pulver og solvens til injektions- /infusionsvæske, opløsning | Melphalanhydrochlorid | Gyldig |

Tabellen viser 5 af 8 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

Tilladelserne gælder enkeltstofpræparater; antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Fabrikant: Aspen Pharma Trading Limited.

<!-- review:begin dk-lic-20261112-melphalan-1 -->

> **Rettelse ved gennemgang (2026-11-12)**: Oprindeligt stod der: "Der er registreret én gyldig national tilladelse (enkeltstof, oral administration)." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler; det tidligere antal kom fra en ældre version af dataene. De aktuelle tal står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261112-melphalan-1 -->

---

## Cytotoksicitet

| Punkt | Indhold |
|------|------|
| Cytotoksisk klassifikation | Konventionelt cytotoksisk (alkylerende middel, nitrogenmustard-type) |
| Risiko for knoglemarvssuppression | Høj. Videngrafen registrerer neutropeni, leukopeni og trombocytopeni som kontraindikationsrelationer |
| Emetogenicitet | Se produktresuméet (SmPC) |
| Overvågningsparametre | Fuld blodtælling med differentialtælling, lever- og nyrefunktion |
| Beskyttelse ved håndtering | Skal håndteres efter gældende regler for cytotoksiske lægemidler |

Bemærk: Litteraturen peger desuden på øget risiko for sekundære maligniteter (især akut leukæmi) ved alkylerende stoffer som melphalan.

---

## Sikkerhedsovervejelser

- **Relationer i videngrafen (ikke mærkningstekst):** Melphalan er i videngrafen registreret med kontraindikationsrelationer til bl.a. knoglemarvssuppression (trombocytopeni, leukopeni, neutropeni, agranulocytose, anæmi inkl. hæmolytisk anæmi), nyresygdom, interstitiel lungesygdom og lungefibrose, lægemiddelinduceret leverskade samt vaskulitis.
- **Lægemiddelinteraktioner:** 100 interaktioner er registreret. Blandt de vigtigste er moderate interaktioner med amphotericin B (inkl. lipidkompleks, kolesterylsulfat og liposomal form). Mindre interaktioner ses med cimetidin, levofloxacin, zinksulfat og zinkglukonat. For flere (bl.a. lansoprazol, omeprazol, pantoprazol, famotidin, granisetron, dolasetron, acetylsalicylsyre, morfin, metformin, vancomycin, prednison og simvastatin) er niveauet ukendt.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige advarsler og kontraindikationer.

---

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails**

**Begrundelse:**
Der foreligger direkte kliniske data om melphalan ved brystkræft, herunder ét randomiseret studie og flere fase 2-studier, så evidensniveauet er L2. Evidensen er dog gammel, overvejende fra kombinations- eller højdosisregimer, og tilgangen er i vid udstrækning forladt. Der er ikke tale om en klar anbefaling til rutinemæssig brug.

**For at komme videre kræves:**
- Gennemgang af produktresuméet for advarsler, kontraindikationer og godkendt indikation (disse oplysninger mangler i de indsamlede data)
- Detaljerede data om virkningsmekanisme
- Vurdering mod nuværende standardbehandling af brystkræft, evt. målrettet BRCA1-defekte tumorer
- Plan for overvågning af knoglemarv, nyrefunktion og risiko for sekundær malignitet
- Nye kontrollerede studier, hvis anvendelse ud over højdosis­konditionering overvejes

---

*Øvrige forudsigelser (rektalt, colon-, galdeblære-, cervikalt og endometrielt mucinøst adenokarcinom) har kun TxGNN-score (0,9926–0,9938) som støtte uden kliniske forsøg eller litteratur. De er evidensniveau L5 og vurderes som Hold.*

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-12 | Der er registreret én gyldig national tilladelse (enkeltstof, oral administration). | Rettet (revideret 2026-11-24; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Evomela (melphalan) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69f55869-dc11-408e-8fc7-47634269a52c) |
| 2026-12-01 | Ekstra række „Antal godkendelser: 1 national markedsføringstilladelse“ i Hurtigt overblik fjernet (antal vedligeholdes af programmet) | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

