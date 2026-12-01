---
layout: default
title: Chloroprocaine
parent: Moderat evidens (L3-L4)
nav_order: 186
evidence_level: L4
indication_count: 1
last_modified_at: 2026-11-24
description: "Chloroprocaine: forudsagt ny indikation Cauda equina-syndrom (evidensniveau L4). Oprindelig indikation: Ikke tilgængelig i de indsamlede data (lokalanæstesi er den kendte an…"
monitor_inn: "chloroprocaine"
predicted_indications: ["cauda equina syndrome"]
---

# Chloroprocaine
{: .fs-9 }

Evidensniveau: **L4** | Forudsagte indikationer: **1** stk.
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

## Chloroprocain: Fra lokalbedøvelse til cauda equina-syndrom (sandsynligt falsk positivt signal)
{: .text-alpha }

## Resumé

Chloroprocain er et lokalanæstetikum af estertypen. Det findes i Lægemiddelstyrelsens data som injektionsvæske (Ampres), men den godkendte indikationstekst er ikke tilgængelig i de data, der er indsamlet til denne rapport.
TxGNN-modellen (deep learning) forudsiger en mulig effekt ved **cauda equina-syndrom** (score 0,9901), men der er **ingen registrerede kliniske forsøg** og kun **4 publikationer**, som ikke understøtter en terapeutisk effekt. Litteraturen beskriver tværtimod cauda equina-syndrom som en kendt **komplikation** ved spinal- og epidural anæstesi med lokalanæstetika, herunder chloroprocain.

<!-- review:begin dk-lic-20261201s-chloroprocaine-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Det er markedsført i Danmark som injektionsvæske (Ampres), men den godkendte indikationstekst er ikke tilgængelig i de data, der er indsamlet til denne rapport." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-chloroprocaine-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke tilgængelig i de indsamlede data (lokalanæstesi er den kendte anvendelse) |
| Forudsagt ny indikation | Cauda equina-syndrom |
| TxGNN-forudsigelsesscore | 0,9901 |
| Evidensniveau | L4 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse (ikke) rimelig?

Ifølge afsnittet »Clinical Pharmacology« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Chloroprocaine (uofficiel oversættelse): »Chloroprocain blokerer ligesom andre lokalanæstetika dannelsen og ledningen af nerveimpulser, formodentlig ved at øge tærsklen for elektrisk excitation i nerven, ved at forsinke udbredelsen af nerveimpulsen og ved at reducere aktionspotentialets stigningshastighed. Generelt er anæstesiens progression relateret til de påvirkede nervefibres diameter, myelinisering og ledningshastighed.« Engelsk originaltekst: "Chloroprocaine, like other local anesthetics, blocks the generation and the conduction of nerve impulses, presumably by increasing the threshold for electrical excitation in the nerve, by slowing the propagation of the nerve impulse and by reducing the rate of rise of the action potential. In general, the progression of anesthesia is related to the diameter, myelination and conduction velocity of affected nerve fibers." ([DailyMed: Nesacaine (chloroprocaine hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a844e68a-1462-40e4-be5e-f56214906eb9), version af 2022-09-01; hentet 2026-11-19). Chloroprocain er et lokalanæstetikum af estertypen, som blokerer spændingsafhængige natriumkanaler og dermed hæmmer nerveledning.

Den høje score kommer fra TxGNN-modellen (deep learning) og afspejler sandsynligvis ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Scoren er sandsynligvis drevet af en **bivirkningsrelation** og ikke af en terapeutisk relation. Cauda equina-syndrom er en anerkendt komplikation ved neuraxial anæstesi og er sat i forbindelse med neurotoksicitet af lokalanæstetika, særligt ved høje koncentrationer, langvarig eksponering eller uens fordeling i intratekalrummet. Effektretningen er derfor **skade frem for gavn**.

Vurderingen er, at der er tale om et **sandsynligt falsk positivt repurposing-signal**. Der er ikke fundet litteratur, som understøtter en terapeutisk rolle ved cauda equina-syndrom.

---

## Evidens fra kliniske forsøg

Der er for tiden ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [22236346](https://pubmed.ncbi.nlm.nih.gov/22236346/) | 2012 | RCT | Acta Anaesthesiol Scand | Sammenligning af chloroprocain og lidocain til selektiv spinalanæstesi ved ambulant transurethral prostatektomi (TURP). Handler om anæstesi, ikke om behandling af cauda equina-syndrom. |
| [23320599](https://pubmed.ncbi.nlm.nih.gov/23320599/) | 2013 | Review | Acta Anaesthesiol Scand | Gennemgang af 2-chloroprocain til spinalanæstesi som alternativ til lidocain (transiente neurologiske symptomer). Nævner neurologiske følger efter store doser konserveringsmiddelholdigt chloroprocain. |
| [11368250](https://pubmed.ncbi.nlm.nih.gov/11368250/) | 2001 | Review | Drug Safety | Komplikationer ved regional anæstesi, herunder nerveskade og toksicitet af lokalanæstetika. |
| [9338907](https://pubmed.ncbi.nlm.nih.gov/9338907/) | 1997 | Case report | Regional Anesthesia | To tilfælde af cauda equina-syndrom efter spinal-epidural anæstesi. Chloroprocain, lidocain og procain er tidligere blevet impliceret. |

---

## Information om markedet i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106155818 | Ampres | injektionsvæske, opløsning | CHLORPROCAINHYDROCHLORID | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

**Kontraindikationer/sygdomme med relation i vidensgrafen** (fra TxGNN-vidensgrafen, ikke fra produktresuméet): nyresygdom, pyoureter, leversygdom, galdeblæresygdom, myasthenia gravis (herunder voksendebuteret), sygdom i den neuromuskulære overgang, butyrylcholinesterase-mangel, hjerte-kar-sygdom og hjertesygdom.

**Lægemiddelinteraktioner** (15 registrerede):
- **Alvorlig (Major):** nitrit (salpetersyre/"nitrous acid").
- **Moderat:** sulfasalazin samt flere andre lokalanæstetika og beslægtede stoffer (lidocain, benzocain, cocain, tetracain, oxybuprocain og cinchocain i topikale, nasale eller oftalmiske former).
- **Mindre (Minor):** hyaluronidase.

Der henvises i øvrigt til det godkendte produktresumé (SmPC) for fuldstændige advarsler og kontraindikationer.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen hviler alene på modellen (evidensniveau L4), uden kliniske forsøg. Litteraturen peger på, at chloroprocain kan være en medvirkende årsag til cauda equina-syndrom og ikke en behandling af det. Anvendelse til denne indikation frarådes.

**For at komme videre kræves:**
- Produktresumé (SmPC) fra Lægemiddelstyrelsen med godkendt indikation, advarsler og kontraindikationer. Mangler i dag og blokerer sikkerhedsscreeningen.
- Data om virkningsmekanisme (MOA) fra DrugBank.
- Biologisk eller klinisk begrundelse for en terapeutisk effekt, før yderligere vurdering overvejes. Ellers bør signalet afvises som falsk positivt.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Nesacaine (chloroprocaine hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a844e68a-1462-40e4-be5e-f56214906eb9) |
| 2026-12-01 | „markedsført i Danmark som injektionsvæske“ → „findes i Lægemiddelstyrelsens data som injektionsvæske“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

