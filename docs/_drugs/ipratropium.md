---
layout: default
title: Ipratropium
parent: Kun modelforudsigelse (L5)
nav_order: 452
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "ipratropium"
predicted_indications: ["nasal cavity disease", "pharyngitis", "acute laryngopharyngitis", "respiratory malformation", "papillary conjunctivitis", "Rienhoff syndrome", "tracheal disease", "anaphylaxis", "food-dependent exercise-induced anaphylaxis"]
description: "Ipratropium: forudsagt ny indikation Nasal cavity disease (evidensniveau L5). I Danmark, markedsføringstilladelser: mindst 20"
---

# Ipratropium
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **9** stk.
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

## Ipratropium: Nasal cavity disease
{: .text-alpha }

## Resumé i én sætning

Ipratropium er et antikolinergt lægemiddel, der oprindeligt anvendes til behandling af kronisk obstruktiv lungesygdom (KOL), allergisk og vasomotorisk rhinitis, bronkitis og andre luftvejslidelser.
Forudsigelsen understøttes af **25 registrerede kliniske forsøg** og **20 publikationer** i de data, der er indsamlet til denne rapport.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Nasal cavity disease |
| TxGNN-forudsigelsesscore | 0.9986 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger) |

---

## Hvorfor er forudsigelsen rimelig?

Ipratropium er en ikke-selektiv muskarin antagonist. Det blokerer især M3-receptor-medieret bronkokonstriktion i luftvejenes glatte muskulatur og dæmper dermed den kolinerge tonus, som spiller en central rolle ved obstruktive lungesygdomme. Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Ipratropium (uofficiel oversættelse): »Ipratropiumbromid er et antikolinergt (parasympatolytisk) middel, som på baggrund af dyreforsøg synes at hæmme vagalt medierede reflekser ved at antagonisere virkningen af acetylcholin, det transmitterstof, der frigives ved de neuromuskulære forbindelser i lungen. Antikolinergika forhindrer de stigninger i den intracellulære koncentration af Ca++, som forårsages af acetylcholins interaktion med de muskarine receptorer på bronkiernes glatte muskulatur.« Engelsk originaltekst: "Ipratropium bromide is an anticholinergic (parasympatholytic) agent which, based on animal studies, appears to inhibit vagally-mediated reflexes by antagonizing the action of acetylcholine, the transmitter agent released at the neuromuscular junctions in the lung. Anticholinergics prevent the increases in intracellular concentration of Ca++ which is caused by interaction of acetylcholine with the muscarinic receptors on bronchial smooth muscle." ([DailyMed: Atrovent Hfa (ipratropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=170e98ef-5560-4068-be7d-e649068eb884), version af 2025-11-05; hentet 2026-11-20).

Forudsagt indikation (obstruktiv lungesygdom) overlapper i høj grad med den allerede kendte KOL-indikation. Der er derfor tale om dokumentation for eksisterende brug snarere end en reel ny anvendelse. Litteraturen om antikolinerge bronkodilatatorer og flere fase 3-forsøg understøtter den kliniske effekt.

Ud over obstruktiv lungesygdom rangerede modellen bl.a. sygdom i næsehulen, faryngitis og trakeal sygdom. For disse er evidensen enten indirekte eller prækliniske (L4), og de er klassificeret som forskningsspørgsmål. For flere andre forudsigelser (akut laryngopharyngitis, papillær konjunktivitis, Rienhoffs syndrom, fødevareafhængig anstrengelsesudløst anafylaksi) foreligger der kun modelforudsigelse (L5), og de bør afventes. Der er desuden en case-rapport om svær anafylaksi udløst af inhaleret ipratropium, hvilket er et sikkerhedssignal mod anafylaksi som indikation.

---

## Evidens fra kliniske forsøg

| Forsøgsnummer | Fase | Status | Antal deltagere | Hovedfund |
|---------|------|------|------|---------|
| [NCT02177253](https://clinicaltrials.gov/study/NCT02177253) | Fase 3 | Afsluttet | 1118 | 12-ugers sammenligning af ipratropium/salbutamol (Respimat) med Combivent og ipratropium alene samt placebo ved KOL; bronkodilatorisk effekt og sikkerhed |
| [NCT01136421](https://clinicaltrials.gov/study/NCT01136421) | Fase 3 | Afsluttet | 124 | Magnesiumsulfat versus ipratropium som tillæg til SABA ved akut KOL-exacerbation |
| [NCT02172469](https://clinicaltrials.gov/study/NCT02172469) | Fase 3 | Afsluttet | 215 | Tiotropium versus Atrovent (ipratropium) MDI ved KOL; effekt og sikkerhed |
| [NCT00239434](https://clinicaltrials.gov/study/NCT00239434) | Fase 3 | Afsluttet | 200 | Tiotropium én gang dagligt versus Atrovent MDI fire gange dagligt ved KOL |
| [NCT02172404](https://clinicaltrials.gov/study/NCT02172404) | Fase 3 | Afsluttet | 160 | HandiHaler versus MDI: inhalationsteknik og brugervenlighed ved KOL (indirekte) |
| [NCT00371527](https://clinicaltrials.gov/study/NCT00371527) | Ikke angivet | Afsluttet | 200 | Randomiseret, dobbeltblindet, placebokontrolleret forsøg med ipratropium ved akut bronkitis uden underliggende lungesygdom |
| [NCT01415518](https://clinicaltrials.gov/study/NCT01415518) | Fase 4 | Afsluttet | 581 | Symbicort som tillæg til Atrovent + theophyllin ved svær KOL |
| [NCT01691482](https://clinicaltrials.gov/study/NCT01691482) | Fase 4 | Afsluttet | 56 | 4-ugers crossover: daglig lungefunktion efter albuterol og ipratropium, alene og i kombination, ved KOL |
| [NCT04446637](https://clinicaltrials.gov/study/NCT04446637) | Fase 3 | Trukket tilbage | 0 | Ipratropium/levosalbutamol fastdosiskombination ved KOL; ingen deltagere inkluderet, ingen data |
| [NCT02235428](https://clinicaltrials.gov/study/NCT02235428) | Fase 4 | Afsluttet før tid | 3 | Ipratropium som tillæg til højdosis salbutamol ved akut astma hos børn; for få deltagere til konklusion |

Listen viser et udvalg af de mest relevante forsøg. Flere af forsøgene er ældre, og mange har ipratropium som aktiv komparator frem for som primært undersøgt middel.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [26391969](https://pubmed.ncbi.nlm.nih.gov/26391969/) | 2015 | Cochrane-review | Cochrane Database Syst Rev | Tiotropium versus ipratropiumbromid ved stabil KOL |
| [24043433](https://pubmed.ncbi.nlm.nih.gov/24043433/) | 2013 | Cochrane-review | Cochrane Database Syst Rev | Tidligere version af sammenligningen af tiotropium og ipratropium ved KOL |
| [35616126](https://pubmed.ncbi.nlm.nih.gov/35616126/) | 2022 | Cochrane-review | Cochrane Database Syst Rev | Magnesiumsulfat ved akutte KOL-exacerbationer (relateret behandling) |
| [23170031](https://pubmed.ncbi.nlm.nih.gov/23170031/) | 2012 | Review | Ann Pharmacother | Samtidig brug af ipratropium og tiotropium ved KOL: effekt og sikkerhed |
| [20163324](https://pubmed.ncbi.nlm.nih.gov/20163324/) | 2010 | Review | Expert Opin Drug Metab Toxicol | Inhaleret albuterol, ipratropium og kombinationen ved KOL |
| [10565879](https://pubmed.ncbi.nlm.nih.gov/10565879/) | 1999 | Review | Respir Care Clin N Am | Antikolinerge bronkodilatatorer; veldokumenteret spirometrisk bronkodilatation, også i kombination med albuterol |
| [2977109](https://pubmed.ncbi.nlm.nih.gov/2977109/) | 1988 | Review | Clin Pharm | Farmakologi, effekt, bivirkninger og dosering af ipratropium ved obstruktiv lungesygdom |
| [15987237](https://pubmed.ncbi.nlm.nih.gov/15987237/) | 2005 | Review | Treat Respir Med | Ipratropium HFA-formulering til vedligeholdelsesbehandling af bronkospasme |
| [25515181](https://pubmed.ncbi.nlm.nih.gov/25515181/) | 2015 | Retningslinje | Basic Clin Pharmacol Toxicol | Finske retningslinjer for diagnostik og farmakoterapi ved stabil KOL |
| [38457591](https://pubmed.ncbi.nlm.nih.gov/38457591/) | 2024 | Retrospektiv analyse | Medicine | Probiotika sammen med budesonid og ipratropium ved KOL: effekt på lungefunktion og tarmflora |

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28103238101 | Atrovent | inhalationsspray, opløsning | IPRATROPIUMBROMIDMONOHYDRAT | Gyldig |
| 28107478125 | Atrovent | inhalationsspray, opløsning | IPRATROPIUMBROMIDMONOHYDRAT | Gyldig |
| 28107479225 | Atrovent | inhalationsspray, opløsning | IPRATROPIUMBROMIDMONOHYDRAT | Gyldig |
| 28107526125 | Atrovent | inhalationsspray, opløsning | IPRATROPIUMBROMIDMONOHYDRAT | Gyldig |
| 28107549726 | Atrovent | inhalationsspray, opløsning | IPRATROPIUMBROMIDMONOHYDRAT | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

<!-- licenses:end -->

Iprazap er et enkeltstofpræparat, Berodual, Ipramol Steri-Neb og Otrivin Comp er kombinationspræparater; antal og status for tilladelserne står i Hurtigt overblik og i tabellen under markedsinformationen.

<!-- review:begin dk-lic-20261112-ipratropium-1 -->

> **Rettelse ved gennemgang (2026-11-12)**: Oprindeligt stod der: "Alle fire tilladelser er gyldige enkeltstofpræparater (ingen annullerede)." Ifølge Lægemiddelstyrelsens liste over godkendte lægemidler (data fra 2026-11-05, feltet AktiveSubstanser): Berodual, Ipramol Steri-Neb og Otrivin Comp indeholder flere aktive stoffer. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261112-ipratropium-1 -->

---

## Sikkerhedsovervejelser

**Sygdomme, hvor lægemidlet er markeret som kontraindiceret eller bør bruges med forsigtighed (fra TxGNN-modellen (deep learning), ikke fra produktresuméets tekst):**
- Hjerte-kar: hypertension, langt QT-syndrom (herunder familiært), pludseligt hjertestop, hjerteledningssygdom, myokardieiskæmi, koronarsygdom
- Øjne: snævervinklet glaukom, okulær hypertension
- Urinveje/prostata: benign prostatahyperplasi, blærehalsobstruktion
- Stofskifte og endokrinologi: diabetes mellitus, diabetisk ketoacidose, metabolisk acidose/acidose, kaliummangel, hyperthyroidisme (Graves' sygdom, thyrotoksikose)
- Neurologi: epilepsi

**Lægemiddelinteraktioner:** 126 interaktioner er registreret. De viste er alle af moderat grad og omfatter primært andre antikolinerge stoffer (fx atropin, hyoscyamin, glycopyrronium, scopolamin, trospium, aclidinium), desuden bl.a. promethazin, chlorphenamin, prucalopride, eluxadolin og inhaleret insulin. Additive antikolinerge bivirkninger er den væsentligste bekymring.

**Øvrige signaler fra litteraturen:** Der er beskrevet en case-rapport om svær anafylaksi efter inhaleret ipratropium samt en case-rapport om ensidig pupiludvidelse (mydriasis) efter inhalation hos et spædbarn.

Oplysninger om advarsler og kontraindikationer fra produktresuméerne var ikke tilgængelige i de data, der er indsamlet til denne rapport. Se det godkendte produktresumé (SPC) for fuldstændig sikkerhedsinformation.

---

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger)**

**Begrundelse:**
Den forudsagte indikation (obstruktiv lungesygdom) falder sammen med ipratropiums etablerede KOL-anvendelse og understøttes af flere afsluttede fase 3-forsøg og en bred litteratur om antikolinerge bronkodilatatorer. Der er dog ikke tale om ægte repurposing, og de øvrige forudsagte indikationer (næsehule, svælg, luftrør) har kun indirekte eller prækliniske data.

**For at komme videre kræves følgende:**
- Gennemgang af de danske produktresuméer (godkendte indikationer, advarsler og kontraindikationer), da disse data mangler
- Detaljerede data om virkningsmekanisme fra DrugBank
- Klarlæggelse af, om der ønskes en reel ny indikation ud over den eksisterende KOL-indikation. I så fald bør de forsøg, hvor ipratropium kun er komparator, vurderes kritisk
- Sikkerhedsovervågning af patienter med de ovenfor nævnte risikotilstande (især glaukom, prostatahyperplasi og hjerterytmeforstyrrelser) samt opmærksomhed på overfølsomhedsreaktioner
- For indikationer med kun L4/L5-evidens (fx faryngitis, trakeal sygdom): kontrollerede kliniske studier, før der kan tages stilling

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-12 | Enkeltstof/kombination rettet | Rettet (revideret 2026-11-24; tidligere version gemt i loggen) | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |
| 2026-11-20 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Atrovent Hfa (ipratropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=170e98ef-5560-4068-be7d-e649068eb884) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

