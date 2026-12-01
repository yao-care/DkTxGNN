---
layout: default
title: Doxorubicin
parent: Høj evidens (L1-L2)
nav_order: 280
evidence_level: L1
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "doxorubicin"
predicted_indications: ["Ewing sarcoma", "well-differentiated fetal adenocarcinoma of the lung", "primary pulmonary lymphoma", "pulmonary blastoma", "monocytic leukemia", "botryoid-type embryonal rhabdomyosarcoma of the vagina", "parameningeal embryonal rhabdomyosarcoma", "rhabdomyosarcoma (disease)"]
description: "Doxorubicin: forudsagt ny indikation Ewing-sarkom (Ewing sarcoma) (evidensniveau L1). I Danmark, markedsføringstilladelser: 7 (gyldige: 7)"
---

# Doxorubicin
{: .fs-9 }

Evidensniveau: **L1** | Forudsagte indikationer: **8** stk.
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

## Doxorubicin: Ewing-sarkom (Ewing sarcoma)
{: .text-alpha }

## Resumé i én sætning

Doxorubicin er et antracyklin-cytostatikum, som oprindeligt anvendes til behandling af akut lymfatisk leukæmi, Hodgkin- og non-Hodgkin-lymfom samt mantlecellelymfom.
TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **Ewing-sarkom**.
Indikationen understøttes af **28 kliniske forsøg** (heraf flere fase 3-forsøg) og **20 publikationer** i de data, der er indsamlet til denne rapport. Doxorubicin indgår allerede i standardkemoterapi for Ewing-sarkom.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Ewing-sarkom (Ewing sarcoma) |
| TxGNN-forudsigelsesscore | 0.9990 |
| Evidensniveau | L1 (flere gennemførte fase 3-RCT'er med doxorubicinholdige regimer, se forbehold nedenfor) |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 7 af 7) |
| Antal markedsføringstilladelser | 7 (gyldige: 7) |
| Anbefalet beslutning | Proceed with Guardrails |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Doxorubicin (uofficiel oversættelse): »Den cytotoksiske virkning af doxorubicinhydrochlorid på maligne celler og dets toksiske virkninger på forskellige organer menes at være relateret til doxorubicins interkalering mellem nukleotidbaser og dets binding til cellemembranlipider. Interkaleringen hæmmer nukleotidreplikationen og DNA- og RNA-polymerasernes virkning.« Engelsk originaltekst: "The cytotoxic effect of doxorubicin hydrochloride on malignant cells and its toxic effects on various organs are thought to be related to nucleotide base intercalation and cell membrane lipid binding activities of doxorubicin. Intercalation inhibits nucleotide replication and action of DNA and RNA polymerases." ([DailyMed: Oxderys (doxorubicin hydrochloride) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f280fb2e-5070-46e1-a4ed-ba191359cedd), version af 2026-11-12; hentet 2026-11-19). Doxorubicin er generelt kendt som en topoisomerase II-hæmmer og DNA-interkalator, som hæmmer celledeling i hurtigt prolifererende tumorceller. Dets effekt ved leukæmier og lymfomer er veletableret.

Ewing-sarkom er en aggressiv knogle- og bløddelstumor, der primært rammer børn, unge og unge voksne. Standardbehandlingen er multiagens-kemoterapi, hvor doxorubicin er en bærende komponent (VDC/IE: vincristin, doxorubicin, cyclophosphamid, ifosfamid og etoposid). Mekanismen, der virker mod hurtigt delende lymfoide tumorer, er således også relevant for denne sarkomtype.

Et vigtigt forbehold: De fase 3-forsøg, der er fundet, tester primært regimers skema og kombination (f.eks. intervalkomprimeret kemoterapi, EE2012, ganitumab-tilføjelse). De isolerer ikke doxorubicin som enkeltvariabel. Doxorubicins bidrag er derfor understøttet af at være en del af standardregimet, ikke af direkte sammenligning.

---

## Dokumentation fra kliniske forsøg

Et udvalg af de mest relevante forsøg (op til 10):

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedresultater |
|---------|------|------|------|---------|
| [NCT00006734](https://clinicaltrials.gov/study/NCT00006734) | Fase 3 | Afsluttet | 587 | Randomiseret sammenligning af kemoterapiregimer (intervalkompression) ved Ewing-sarkom |
| [NCT01231906](https://clinicaltrials.gov/study/NCT01231906) | Fase 3 | Afsluttet | 642 | Tillæg af vincristin-topotecan-cyclophosphamid til standard 5-stofs kemoterapi (inkl. doxorubicin) ved ikke-metastatisk Ewing-sarkom |
| [NCT02063022](https://clinicaltrials.gov/study/NCT02063022) | Fase 3 | Afsluttet | 278 | Dosisintensivering ved ikke-metastatisk Ewing-sarkom |
| [NCT02306161](https://clinicaltrials.gov/study/NCT02306161) | Fase 3 | Aktiv, rekrutterer ikke | 312 | Tillæg af ganitumab (IGF-1R-antistof) til multiagens-kemoterapi ved metastatisk Ewing-sarkom |
| [NCT00020566](https://clinicaltrials.gov/study/NCT00020566) | Fase 3 | Ukendt | 1200 | EURO-E.W.I.N.G.99: kemoterapi med eller uden strålebehandling/stamcelletransplantation |
| [NCT00038142](https://clinicaltrials.gov/study/NCT00038142) | Fase 2 | Afbrudt | 46 | Randomiseret VAC med dexrazoxan (kardiobeskyttelse) med eller uden ImmTher ved højrisiko-Ewing-sarkom |
| [NCT00003667](https://clinicaltrials.gov/study/NCT00003667) | Fase 2 | Afsluttet | Ikke oplyst | Randomiseret VAC med dexrazoxan med eller uden ImmTher |
| [NCT00002466](https://clinicaltrials.gov/study/NCT00002466) | Fase 2 | Afsluttet | Ikke oplyst | Cyclophosphamid, doxorubicin, vincristin, etoposid og ifosfamid efterfulgt af resektion og strålebehandling |
| [NCT00002516](https://clinicaltrials.gov/study/NCT00002516) | Fase 3 | Ukendt | Ikke oplyst | EICESS 92: randomiseret sammenligning af kemoterapiregimer ved Ewing-sarkom |
| [NCT01864109](https://clinicaltrials.gov/study/NCT01864109) | Fase 2 | Aktiv, rekrutterer ikke | 83 | Irinotecan og temozolomid sammen med alkylator-baseret højdosiskemoterapi ved nydiagnosticeret Ewing-sarkom |

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [12594313](https://pubmed.ncbi.nlm.nih.gov/12594313/) | 2003 | RCT | N Engl J Med | Tillæg af ifosfamid og etoposid til standardkemoterapi forbedrede overlevelsen ved nydiagnosticeret Ewing-sarkom/PNET |
| [23091096](https://pubmed.ncbi.nlm.nih.gov/23091096/) | 2012 | RCT | J Clin Oncol | Intervalkomprimeret kemoterapi (VDC/IE) ved lokaliseret Ewing-sarkom (Children's Oncology Group) |
| [36522207](https://pubmed.ncbi.nlm.nih.gov/36522207/) | 2022 | RCT (fase 3) | Lancet | EE2012: sammenligning af to kemoterapiregimer ved nydiagnosticeret Ewing-sarkom |
| [36669140](https://pubmed.ncbi.nlm.nih.gov/36669140/) | 2023 | RCT (fase 3) | J Clin Oncol | Ganitumab med intervalkomprimeret kemoterapi ved metastatisk Ewing-sarkom |
| [31952545](https://pubmed.ncbi.nlm.nih.gov/31952545/) | 2020 | RCT-protokol | Trials | Euro Ewing 2012-protokollen |
| [39838616](https://pubmed.ncbi.nlm.nih.gov/39838616/) | 2025 | Kohorte | Pediatr Blood Cancer | GALOP-2011: intervalkomprimeret multiagens-kemoterapi ved lokaliseret Ewing-sarkom |
| [37403815](https://pubmed.ncbi.nlm.nih.gov/37403815/) | 2023 | Oversigtsartikel | Cancer | Konsensusanbefalinger til behandling af Ewing-sarkom |
| [26304893](https://pubmed.ncbi.nlm.nih.gov/26304893/) | 2015 | Oversigtsartikel | J Clin Oncol | Aktuel behandling og fremtidige tilgange ved Ewing-sarkom |
| [20152770](https://pubmed.ncbi.nlm.nih.gov/20152770/) | 2010 | Oversigtsartikel | Lancet Oncol | Overlevelse steg fra ca. 10 % til ca. 75 % ved lokaliseret sygdom efter introduktion af kemoterapi |
| [1833556](https://pubmed.ncbi.nlm.nih.gov/1833556/) | 1991 | Dosisintensitetsanalyse | J Natl Cancer Inst | Indflydelse af doxorubicin-dosisintensitet på respons og udfald ved osteosarkom og Ewing-sarkom |

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28100920177 | Adriamycin | pulver til injektionsvæske, opløsning | DOXORUBICINHYDROCHLORID | Gyldig |
| 28101716794 | Caelyx pegylated liposomal | koncentrat til infusionsvæske, opløsning | DOXORUBICINHYDROCHLORID | Gyldig |
| 28104407708 | Doxorubicin "Accord" | koncentrat til infusionsvæske, opløsning | DOXORUBICINHYDROCHLORID | Gyldig |
| 28103012898 | Doxorubicin "Ebewe" | injektionsvæske, opløsning | DOXORUBICINHYDROCHLORID | Gyldig |
| 28104350308 | Doxorubicin "Teva" | koncentrat til infusionsvæske, opløsning | DOXORUBICINHYDROCHLORID | Gyldig |

Tabellen viser 5 af 7 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Cytotoksicitet

| Punkt | Indhold |
|------|------|
| Cytotoksicitetsklassifikation | Konventionelt cytotoksisk middel (antracyklin, topoisomerase II-hæmmer) |
| Risiko for knoglemarvssuppression | Høj (neutropeni, trombocytopeni, leukopeni og anæmi optræder i vidensgrafens kontraindikationsdata) |
| Emetogenicitet | Moderat til høj (afhænger af dosis og kombination) |
| Monitorering | Fuld blodstatus med differentialtælling, lever- og nyrefunktion, bilirubin, hjertefunktion (ekkokardiografi/LVEF) |
| Håndteringsbeskyttelse | Skal håndteres efter gældende retningslinjer for cytostatika |

Kumulativ antracyklin-kardiotoksicitet kræver dosisbegrænsning og/eller kardiobeskyttelse (f.eks. dexrazoxan) samt hjertemonitorering. Se i øvrigt produktresuméet (SmPC) for advarsler og forsigtighedsregler.

---

## Sikkerhedsovervejelser

Produktspecifikke advarsler og kontraindikationer fra den danske produktinformation er ikke tilgængelige i de data, der er indsamlet til denne rapport. Se det godkendte produktresumé (SmPC) for fuld sikkerhedsinformation.

- **Kontraindikationer fra vidensgrafen (ikke fra produkttekst):** leversvigt og leversygdom, trombocytopeni, neutropeni, agranulocytose, leukopeni, anæmi, hjertesygdom, kardiomyopati, hjertesvigt, pludselig hjertestop, hjerteledningsforstyrrelser, hyperbilirubinæmi (inkl. Gilberts syndrom), G6PD-mangel, infektionssygdomme (inkl. svampeinfektioner) og galdeblæresygdom.
- **Lægemiddelinteraktioner:** 865 interaktioner registreret. Alvorlige (Major) omfatter dolasetron, cisaprid og papaverin. Moderate omfatter bl.a. aprepitant, dexamethason, clarithromycin, granisetron, ondansetron, palonosetron, levofloxacin og famotidin.

---

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails**

**Begrundelse:**
Doxorubicin er allerede en kernekomponent i standardkemoterapi for Ewing-sarkom, og flere gennemførte fase 3-RCT'er med doxorubicinholdige regimer understøtter anvendelsen. Evidensen vedrører dog regimer og ikke doxorubicin som enkeltfaktor, og kardiotoksicitet og knoglemarvssuppression kræver stram overvågning.

**For at komme videre kræves:**
- Dansk produktinformation (indikationstekst, advarsler og kontraindikationer) fra Lægemiddelstyrelsen, da disse data mangler
- Data om virkningsmekanisme fra DrugBank
- Plan for kardiologisk monitorering og kumulativ dosisgrænse (evt. dexrazoxan)
- Vurdering i multidisciplinært sarkomteam i henhold til gældende danske retningslinjer og protokoller

---

*Øvrige forudsigelser (rang 2-10) har generelt svagere evidens. Pulmonalt blastom og rhabdomyosarkom har fase 3-forsøg eller studier i bløddelssarkom, men mangler specifik dokumentation for doxorubicin. De øvrige (bl.a. monocytær leukæmi, primært pulmonalt lymfom, ganglioneuroblastom) er vurderet som "Hold" eller "Research Question".*

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Oxderys (doxorubicin hydrochloride) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f280fb2e-5070-46e1-a4ed-ba191359cedd) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

