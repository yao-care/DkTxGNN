---
layout: default
title: Treosulfan
parent: Kun modelforudsigelse (L5)
nav_order: 855
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Treosulfan: forudsagt ny indikation Diabetisk katarakt (evidensniveau L5). Oprindelig indikation: Konditionering før hæmatopoietisk stamcelletransplantation"
monitor_inn: "Treosulfan"
predicted_indications: ["diabetic cataract"]
---

# Treosulfan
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

## Treosulfan: Fra konditionering før stamcelletransplantation til diabetisk katarakt
{: .text-alpha }

## Resumé i én sætning

Treosulfan (handelsnavn Trecondi) er et alkylerende cytostatikum, som anvendes til konditionering før transplantation af bloddannende stamceller. TxGNN-modellen (deep learning) forudsiger, at det kan have effekt på **diabetisk katarakt** (score 0.9901), men der er **ingen registrerede kliniske forsøg og ingen publikationer**, der understøtter denne retning. Forudsigelsen hviler udelukkende på modellen.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Konditionering før hæmatopoietisk stamcelletransplantation (ifølge den generelle viden om stoffet; godkendelsesteksten i den danske registrering er ikke tilgængelig i de indsamlede data) |
| Forudsagt ny indikation | Diabetisk katarakt |
| TxGNN-prædiktionsscore | 0.9901 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 3 af 3) |
| Antal markedsføringstilladelser | 3 (gyldige: 3) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse (ikke) rimelig?

Ifølge afsnittet »Clinical Pharmacology« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Treosulfan (uofficiel oversættelse): »Treosulfan er et alkylerende middel. DNA-alkylering menes at være ansvarlig for treosulfans cytotoksiske aktivitet. Treosulfan udviste hæmatopoietisk stamcelledepleterende aktivitet samt immunsuppressiv og antitumoraktivitet i musemodeller af leukæmi.« Engelsk originaltekst: "Treosulfan is an alkylating agent. DNA alkylation is thought to be responsible for the cytotoxic activities of treosulfan. Treosulfan showed hematopoietic stem cell depleting activity as well as immunosuppressive and antitumor activity in mouse models of leukemia." ([DailyMed: Grafapex (treosulfan) prescribing information, Medexus Pharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d06b03c-17aa-0492-e063-6294a90abd8f), version af 2025-01-31; hentet 2026-11-19). Treosulfan er kendt som en bifunktionel alkylerende prodrug, der omdannes til epoxid-mellemprodukter, som skader DNA. Det anvendes til myeloablativ konditionering før stamcelletransplantation.

Der kan ikke udledes en plausibel mekanistisk sammenhæng mellem denne virkning og katarakt. Diabetisk katarakt skyldes primært polyolvejen, oxidativt stress og osmotisk skade på linsen. Nuklear og kortikal katarakt skyldes bl.a. oxidation og aggregering af linseproteiner. Moden katarakt behandles kirurgisk, og tetanisk katarakt hænger sammen med lavt calciumniveau (f.eks. ved hypoparathyroidisme). Treosulfan har ingen kendt påvirkning af disse processer.

Den høje score kommer fra TxGNN-modellen (deep learning) og afspejler sandsynligvis ligheder, som modellen har lært mellem beslægtede sygdomme, snarere end biologisk evidens eller en lægemiddelspecifik mekanisme. Desuden er DNA-alkylerende stoffer og konditioneringsregimer snarere forbundet med at *forårsage* katarakt (f.eks. efter helkropsbestråling eller busulfan) end med at behandle den.

---

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen registrerede kliniske forsøg for denne indikation.

## Litteraturevidens

Der er i øjeblikket ingen relevant litteratur tilgængelig.

---

## Information om markedet i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106054817 | Trecondi | pulver til infusionsvæske, opløsning | TREOSULFAN | Gyldig |
| 28106322017 | Trecondi | pulver til infusionsvæske, opløsning | TREOSULFAN | Gyldig |
| 28106178618 | Treosulfan "Tillomed" | pulver til infusionsvæske, opløsning | TREOSULFAN | Gyldig |

Tabellen viser alle 3 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Cytotoksicitet

| Punkt | Indhold |
|------|------|
| Cytotoksicitetsklassifikation | Konventionelt cytotoksisk (alkylerende stof) |
| Risiko for myelosuppression | Høj (myeloablativt stof, anvendes netop til at nedbryde knoglemarven) |
| Emetogenicitet | Se produktresuméet (SmPC) |
| Monitoreringspunkter | Hæmatologiske parametre (fuldt blodbillede), lever- og nyrefunktion; se i øvrigt SmPC |
| Håndteringsbeskyttelse | Skal håndteres i overensstemmelse med reglerne for cytotoksiske lægemidler |

---

## Sikkerhedsovervejelser

Der er ikke tilgængelige data om advarsler, kontraindikationer eller lægemiddelinteraktioner i de indsamlede data. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

Det bør dog bemærkes, at Treosulfans systemiske toksicitet (myelosuppression, krampeanfald, risiko for sekundær malignitet) står i skarp misforhold til en kronisk, ikke-livstruende øjensygdom som katarakt.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende modelbaseret (evidensniveau L5) uden kliniske forsøg eller publikationer, og der kan ikke identificeres en plausibel mekanisme. Risiko-nytte-forholdet er klart ugunstigt for en ikke-livstruende tilstand, og lægemidlet er desuden knyttet til katarakt som mulig følgevirkning af konditionering.

**For at gå videre kræves følgende:**
- Data om virkningsmekanisme (MOA) fra DrugBank
- Godkendt indikationstekst og sikkerhedsoplysninger (advarsler og kontraindikationer) fra produktresuméet hos Lægemiddelstyrelsen
- Prækliniske data, der kan understøtte en biologisk sammenhæng mellem Treosulfan og linsepatologi
- En vurdering af, om andre, mindre toksiske lægemidler allerede dækker indikationen

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Grafapex (treosulfan) prescribing information, Medexus Pharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d06b03c-17aa-0492-e063-6294a90abd8f) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

