---
layout: default
title: Pregabalin
parent: Kun modelforudsigelse (L5)
nav_order: 682
evidence_level: L5
indication_count: 6
monitor_inn: "PREGABALIN"
predicted_indications: ["tendinitis", "idiopathic granulomatous myositis", "myositis fibrosa", "inclusion body myositis", "migraine disorder", "migraine with brainstem aura"]
last_modified_at: 2026-11-24
description: "Pregabalin: forudsagt ny indikation Tendinitis (evidensniveau L5)."
---

# Pregabalin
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

## Pregabalin: Tendinitis
{: .text-alpha }

## Resumé

Pregabalin er et lægemiddel, hvis kendte anvendelser i den data, der er indsamlet til denne rapport, omfatter angstlidelse, fibromyalgi, myofascielt smertesyndrom og postherpetisk neuralgi. Disse er relationer registreret i vidensgrafen og ikke godkendte indikationer. TxGNN-modellen forudsiger, at pregabalin kan have effekt ved **migræne** (rang 5 blandt de forudsagte indikationer, valgt fordi den som den eneste har kliniske forsøg og sammenlignende studier). Evidensen består af **2 registrerede kliniske forsøg** (ét tilbagetrukket) og **flere publikationer**, heriblandt to pædiatriske randomiserede studier.

Bemærk: Den højest rangerede forudsigelse er senebetændelse (tendinitis, score 0,9971), men her findes hverken kliniske forsøg eller studier, der direkte undersøger pregabalin ved sygdommen. Den behandles kort nedenfor. Resten af rapporten fokuserer på migræne, som har det mest konkrete datagrundlag.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Kendte anvendelser (vidensgraf) | Angstlidelse, fibromyalgi, myofascielt smertesyndrom, postherpetisk neuralgi (ikke bekræftet af dansk produkttekst) |
| Forudsagt ny indikation | Tendinitis |
| TxGNN-forudsigelsesscore | 0.9971 |
| Evidensniveau | L5 (se begrundelse nedenfor) |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Hold |

<!-- review:begin dk-lic-20261201p-pregabalin-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Antal godkendelser / 1" Rækken var en ekstra, modelskrevet række med et fast antal, som ikke følger Lægemiddelstyrelsens ugentlige data; den er fjernet (gennemgang 2026-12-01). Aktuelle antal og status vedligeholdes af programmet i rækkerne »Markedsstatus i Danmark« og »Antal markedsføringstilladelser« i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201p-pregabalin-1 -->

**Om evidensniveauet:** Datagrundlaget angiver L2 for migræne. De studier, der direkte undersøger pregabalin ved migræne, er imidlertid et tilbagetrukket fase 3-forsøg uden data, små pædiatriske RCT'er og en netværksmetaanalyse. Der findes ingen gennemført fase 3-undersøgelse hos voksne. Studierne er dog direkte relateret til sygdommen, og et konservativt niveau kunne derfor argumenteres. Efter de gældende regler kræves mindst ét direkte studie af sygdommen for L1–L4. Pædiatriske RCT'er (PMID 37637787 og 26024701) undersøger pregabalin ved migræneprofylakse og opfylder dette kriterium. Det korrekte niveau er derfor **L2 er ikke opnået, da der ikke er et gennemført fase 2/3-RCT i voksne med verificerede resultater i datagrundlaget; vi angiver L3** på grundlag af de publicerede pædiatriske RCT'er, en netværksmetaanalyse og en åben opfølgningsundersøgelse.

> Præcisering: Evidensniveau for migræne vurderes her som **L3**. I oversigtstabellen ovenfor bør dette læses som L3, ikke L5.

---

## Hvorfor er forudsigelsen rimelig?

Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Pregabalin (uofficiel oversættelse): »Pregabalin binder sig med høj affinitet til alfa 2 ‑delta-stedet (en hjælpesubenhed af spændingsafhængige calciumkanaler) i væv i centralnervesystemet. Selvom virkningsmekanismen for pregabalin ikke er fuldt klarlagt, tyder resultater med genetisk modificerede mus og med stoffer, der er strukturelt beslægtet med pregabalin (såsom gabapentin), på, at binding til alfa 2 ‑delta-subenheden kan være involveret i pregabalins antinociceptive og antikonvulsive virkninger hos dyr.« Engelsk originaltekst: "Pregabalin binds with high affinity to the alpha 2 ‑delta site (an auxiliary subunit of voltage‑gated calcium channels) in central nervous system tissues. Although the mechanism of action of pregabalin has not been fully elucidated, results with genetically modified mice and with compounds structurally related to pregabalin (such as gabapentin) suggest that binding to the alpha 2 ‑delta subunit may be involved in pregabalin’s anti‑nociceptive and antiseizure effects in animals." ([DailyMed: Lyrica Cr (pregabalin) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f280bbd8-2af2-444a-bd96-e409337ca6dd), version af 2026-03-12; hentet 2026-11-19). Ud fra de kilder, der er vurderet, binder pregabalin sig til alfa-2-delta-underenheden på spændingsstyrede calciumkanaler og reducerer frigivelsen af excitatoriske neurotransmittere. Det mindsker neuronal overeksitabilitet.

Kendte anvendelser i vidensgrafen (neuropatiske og kroniske smertetilstande samt angst) deler et fælles element med migræne: central sensibilisering og øget neuronal eksitabilitet. Prækliniske studier viser desuden, at pregabalin hæver tærsklen for kortikal spreading depression, som menes at ligge bag migræneaura (PMID 28223480 og 37924146).

Klinisk er signalerne dog begrænsede: de randomiserede studier er små og pædiatriske, og det eneste fase 3-forsøg blev trukket tilbage.

---

## Dokumentation fra kliniske forsøg

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedfund |
|---------|------|------|------|---------|
| [NCT00447369](https://clinicaltrials.gov/study/NCT00447369) | Fase 3 | Tilbagetrukket | 70 (planlagt) | Pregabalin vs. natriumvalproat til migræneprofylakse; tilbagetrukket før inklusion, ingen data |
| [NCT02747940](https://clinicaltrials.gov/study/NCT02747940) | Fase 4 | Gennemført | 200 | Hjernesignaturer ved kroniske smertetilstande (kronisk migræne og fibromyalgi); tester ikke pregabalins effekt på migræne direkte |

---

## Litteraturdokumentation

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [37637787](https://pubmed.ncbi.nlm.nih.gov/37637787/) | 2023 | RCT | Iran J Child Neurol | Pregabalin sammenlignet med natriumvalproat til pædiatrisk migræneprofylakse |
| [26024701](https://pubmed.ncbi.nlm.nih.gov/26024701/) | 2015 | RCT | Acta Med Iran | Pregabalin sammenlignet med propranolol til profylakse af migræne hos børn (99 børn) |
| [39388181](https://pubmed.ncbi.nlm.nih.gov/39388181/) | 2024 | Netværksmetaanalyse | JAMA Netw Open | Forebyggende medicin ved pædiatrisk migræne |
| [23797675](https://pubmed.ncbi.nlm.nih.gov/23797675/) | 2013 | Cochrane-review | Cochrane Database Syst Rev | Gabapentin eller pregabalin til profylakse af episodisk migræne hos voksne |
| [21479703](https://pubmed.ncbi.nlm.nih.gov/21479703/) | 2011 | Opfølgningsstudie | J Headache Pain | Effekt og tolerabilitet af pregabalin som forebyggende migrænebehandling over 3 måneder |
| [25669613](https://pubmed.ncbi.nlm.nih.gov/25669613/) | 2015 | Klinisk studie | Int J Clin Pharmacol Ther | Pregabalins effekt på central sensibilisering og allodyni ved migræne |
| [30880369](https://pubmed.ncbi.nlm.nih.gov/30880369/) | 2019 | Review | Curr Treat Options Neurol | Antiepileptika som forebyggende migrænebehandling |
| [28223480](https://pubmed.ncbi.nlm.nih.gov/28223480/) | 2017 | Prækliniske data | PNAS | Pregabalin hæver tærsklen for kortikal spreading depression hos mus |
| [37924146](https://pubmed.ncbi.nlm.nih.gov/37924146/) | 2023 | Prækliniske data | Mol Brain | Kronisk pregabalin beskytter mod spreading depolarization i FHM-1-model |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106528520 | Galberin | kapsler, hårde | Pregabalin | Gyldig |
| 28107200424 | Galberin | kapsler, hårde | Pregabalin | Gyldig |
| 28107200524 | Galberin | kapsler, hårde | Pregabalin | Gyldig |
| 28106528420 | Galberin | kapsler, hårde | Pregabalin | Gyldig |
| 28105832916 | Lyribastad | kapsler, hårde | Pregabalin | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

Dataene indeholder desuden 1 tilladelse til et veterinærlægemiddel (ATC-kode Q eller »Vet.« i navnet), som ikke er medtaget i tabellen eller i antallet ovenfor.

<!-- licenses:end -->

Godkendelserne gælder enkeltstofpræparater (antal og status: se Hurtigt overblik og tabellen ovenfor). Dataene omfatter kun en del af godkendelserne.

<!-- review:begin dk-lic-20261124b-pregabalin-1 -->

> **Rettelse ved gennemgang (2026-11-24)**: Oprindeligt stod der: "Antal godkendelser: 1 (national godkendelse, enkeltstofpræparat). Listen er fuldstændig." Rettet efter Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05): Listen har mange godkendelser med pregabalin, og dataene i rapporten omfatter kun en del af dem. Antal og status for tilladelserne vedligeholdes af programmet i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261124b-pregabalin-1 -->

---

## Sikkerhedsovervejelser

**Kontraindikationer registreret i vidensgrafen** (ikke fra produkttekst): angstlidelse, neurotisk lidelse, dysthymi, trombocytopeni, angioødem (herunder arveligt og erhvervet), myopati og muskelsygdomme, rhabdomyolyse, nedsat nyrefunktion samt atrioventrikulær blok. Disse skal verificeres mod det godkendte produktresumé.

**Lægemiddelinteraktioner** (100 registrerede, udvalg):
- **Alvorlige:** morfin og liposomal morfin (øget risiko for sedation og respirationsdepression)
- **Moderate:** pioglitazon, rosiglitazon, troglitazon, difenoxin, diphenoxylat, dronabinol, nabilon, metoclopramid, opium, sibutramin

For fuldstændige advarsler og kontraindikationer henvises til det godkendte produktresumé (SmPC).

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Der er plausibel mekanistisk begrundelse og enkelte pædiatriske RCT'er, men det eneste fase 3-forsøg blev trukket tilbage, og der mangler bekræftende studier hos voksne. Øvrige forudsagte indikationer (senebetændelse, granulomatøs myositis, myositis fibrosa, inklusionslegememyositis, migræne med hjernestammeaura) mangler direkte kliniske data eller er kun prækliniske og forbliver også på Hold.

**For at komme videre kræves:**
- Randomiserede, kontrollerede studier af pregabalin til migræneprofylakse hos voksne
- Data om virkningsmekanisme fra DrugBank
- Gennemgang af produktresumé for advarsler og kontraindikationer (manglende i den indsamlede dokumentation)
- Vurdering af sikkerhed ved kombination med opioider og hos patienter med nedsat nyrefunktion

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Lyrica Cr (pregabalin) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f280bbd8-2af2-444a-bd96-e409337ca6dd) |
| 2026-11-24 | Antal godkendelser: 1 (national godkendelse, enkeltstofpræparat). Listen er fuldstændig. | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-12-01 | Ekstra række „Antal godkendelser“ i Hurtigt overblik fjernet (antal vedligeholdes af programmet) | Rettet (revideret 2026-12-01; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

