---
layout: default
title: Loxapine
parent: Kun modelforudsigelse (L5)
nav_order: 512
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "loxapine"
predicted_indications: ["retinal dystrophy with or without extraocular anomalies", "hydranencephaly (disease)", "myopia X-linked", "congenital disorder of glycosylation with defective fucosylation", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "myopia 26, X-linked, female-limited", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "syndromic myopia", "atypical glycine encephalopathy"]
description: "Loxapine: forudsagt ny indikation Retinal dystrophy with or without extraocular anomalies (evidensniveau L5). I Danmark, markedsføringstilladelser: 2 (gyldige: 2)"
---

# Loxapine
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

## Loxapine: Retinal dystrophy with or without extraocular anomalies
{: .text-alpha }

## Resumé i én sætning

Loxapin er et førstegenerations antipsykotikum, som oprindeligt anvendes ved skizofreni, bipolar lidelse og alvorlige affektive lidelser.
TxGNN-modellen forudsiger, at det kan være virksomt ved **manisk bipolar affektiv lidelse**.
Der er **ingen registrerede kliniske forsøg** i de indsamlede data, men **20 publikationer** (primært oversigtsartikler om inhaleret loxapin) peger i samme retning.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Retinal dystrophy with or without extraocular anomalies |
| TxGNN-forudsigelsesscore | 0.9995 |
| Evidensniveau | L5 (jf. bemærkning nedenfor) |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 2 af 2) |
| Antal markedsføringstilladelser | 2 (gyldige: 2) |
| Anbefalet beslutning | Proceed with Guardrails (fortsæt med sikkerhedsforanstaltninger) |

*Bemærkning om evidensniveau:* Niveauet L1 er tildelt i de kompilerede data på baggrund af publiceret litteratur om to fase 3-forsøg med inhaleret loxapin. Der er ingen registrerede forsøg i datagrundlaget, og fase 3-evidensen er kun udledt af publikationstitler og er ikke verificeret her. Niveauet bør derfor tolkes med forsigtighed.

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittet »Clinical Pharmacology« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Loxapine (uofficiel oversættelse): »Farmakologisk er loxapin et antipsykotikum, hvis nøjagtige virkningsmåde ikke er fastlagt. Der er dog hos flere dyrearter observeret ændringer i excitabilitetsniveauet i subkortikale hæmmende områder i forbindelse med sådanne udtryk for trankvillisering som beroligende virkning og undertrykkelse af aggressiv adfærd.« Engelsk originaltekst: "Pharmacologically, loxapine is an antipsychotic for which the exact mode of action has not been established. However, changes in the level of excitability of subcortical inhibitory areas have been observed in several animal species in association with such manifestations of tranquilization as calming effects and suppression of aggressive behavior." ([DailyMed: loxapine prescribing information, Chartwell RX, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3e412c36-66b0-444b-833b-cea79976844e), version af 2026-11-03; hentet 2026-11-19). Ud fra almen farmakologisk viden er loxapin et dibenzoxazepin-antipsykotikum med antagonisme af dopamin D2- og serotonin 5-HT2A-receptorer. Det stemmer overens med antimane og beroligende (anti-agiterende) effekter.

Den forudsagte indikation er i vid udstrækning en forlængelse af den oprindelige bipolare indikation og ikke en egentlig ny anvendelse. Inhaleret loxapin (Adasuve) er godkendt i EU og USA til akut agitation hos patienter med bipolar lidelse eller skizofreni. Litteraturen indeholder flere oversigtsartikler og ekspertkommentarer om effekt og sikkerhed.

De øvrige ni forudsigelser fra TxGNN (bl.a. nethindedystrofi, hydranencefali, X-bundet nærsynethed og Charcot-Marie-Tooth type 1G) har kun modelscore som grundlag, uden kliniske forsøg eller litteratur og uden plausibel mekanistisk forbindelse til loxapin. De vurderes som **Hold** (evidensniveau L5) og behandles ikke videre her.

---

## Klinisk forsøgsevidens

Der er i øjeblikket ingen relaterede kliniske forsøg registreret i de kompilerede data. Litteraturen refererer dog til to randomiserede, dobbeltblinde fase 3-forsøg med inhaleret loxapin ved agitation ved skizofreni eller bipolar lidelse (jf. PMID 22226343 og 23740380).

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedpointer |
|------|-----|------|------|---------|
| [23740380](https://pubmed.ncbi.nlm.nih.gov/23740380/) | 2013 | Oversigtsartikel | CNS Drugs | Loxapin-inhalationspulver (Adasuve) er godkendt i USA og EU til akut agitation ved bipolar lidelse eller skizofreni; maksimal plasmakoncentration nås efter ca. 2 minutter; baseret på to randomiserede, dobbeltblinde, placebokontrollerede forsøg |
| [22226343](https://pubmed.ncbi.nlm.nih.gov/22226343/) | 2012 | Oversigt over fase 3-forsøg | Int J Clin Pract | Effektstørrelser fra to fase 3 RCT'er med inhaleret loxapin ved agitation |
| [27151529](https://pubmed.ncbi.nlm.nih.gov/27151529/) | 2016 | Systematisk oversigt og meta-analyse | Human Psychopharmacology | Farmakologisk behandling af akut agitation ved psykotiske og bipolare lidelser |
| [31496709](https://pubmed.ncbi.nlm.nih.gov/31496709/) | 2019 | Oversigtsartikel | Neuropsychiatr Dis Treat | Sikkerhed, effekt og patientacceptabilitet af inhaleret loxapin |
| [30721526](https://pubmed.ncbi.nlm.nih.gov/30721526/) | 2019 | Oversigtsartikel | Drugs in R&D | Ekspertgennemgang af inhaleret loxapin ved akut agitation |
| [33460070](https://pubmed.ncbi.nlm.nih.gov/33460070/) | 2020 | Oversigtsartikel | Acta Psychiatr Scand | Evidensbaserede behandlingsmuligheder ved bipolar mani |
| [38301034](https://pubmed.ncbi.nlm.nih.gov/38301034/) | 2024 | Oversigtsartikel | Prim Care Companion CNS Disord | Alternative tilgange til akut agitation ved skizofreni og bipolar lidelse |
| [37581475](https://pubmed.ncbi.nlm.nih.gov/37581475/) | 2023 | Oversigtsartikel | Expert Opin Pharmacother | Forbedring af farmakologisk behandling af agitation ved bipolar lidelse |
| [35913401](https://pubmed.ncbi.nlm.nih.gov/35913401/) | 2022 | Oversigtsartikel | Expert Rev Neurother | 50 års erfaring med loxapin til hurtig, ikke-tvangsmæssig beroligelse |
| [27637870](https://pubmed.ncbi.nlm.nih.gov/27637870/) | 2017 | Case-rapport | L'Encéphale | Iskæmisk colitis ved quetiapin kombineret med antikolinerge lægemidler; understreger behov for monitorering |

---

## Information om det danske marked

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28105009311 | Adasuve | inhalationspulver, afdelt | LOXAPINUM | Gyldig |
| 28105009411 | Adasuve | inhalationspulver, afdelt | LOXAPINUM | Gyldig |

Tabellen viser alle 2 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Kontraindikationer fra vidensgrafen** (afledt af relationer i TxGNN-vidensgrafen, ikke af produktresuméets tekst): epilepsi, benign prostatahyperplasi, stofmisbrug/afhængighed, brystkræft hos kvinder, hjerte-kar-sygdom, hjertesygdom, glaukom, malignt neuroleptikasyndrom, Alzheimers sygdom, tardiv dyskinesi, lingual-facial-bukkal dyskinesi samt hyperprolaktinæmi (herunder familiær og erhvervet form og prolaktinproducerende hypofysetumor).
- **Lægemiddelinteraktioner:** I alt 108 registrerede interaktioner. Blandt de fremhævede er **væsentlige (Major)** interaktioner med bupropion, morfin og kaliumcitrat. Der ses desuden mange **moderate** interaktioner, især med antikolinerge stoffer (atropin, hyoscyamin, glycopyrronium, dicyclomin, trospium m.fl.), loperamid, adrenalin, dronabinol og nabilon.
- **Forhold, der bør tages højde for ved inhaleret formulering** (fra den kompilerede vurdering): risiko for bronkospasme, anvendelse kun i overvåget setting, udelukkelse af patienter med luftvejssygdom, sedation og ekstrapyramidale symptomer.

Produktresuméets advarsler og kontraindikationer er ikke tilgængelige i de kompilerede data. Se det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Proceed with Guardrails**

**Begrundelse:**
Den forudsagte indikation er tæt knyttet til den kendte bipolare indikation, og inhaleret loxapin er godkendt til akut agitation ved bipolar lidelse. Der mangler dog registrerede forsøg i datagrundlaget, evidensen består hovedsageligt af oversigtsartikler, og sikkerhedsprofilen (bronkospasme, mange interaktioner) kræver stram kontrol.

**For at komme videre kræves:**
- Hentning og gennemgang af produktresuméet fra Lægemiddelstyrelsen (advarsler, kontraindikationer og godkendt indikationstekst)
- Verifikation af de to fase 3-forsøg direkte i primærkilderne og registrering af forsøgsidentifikatorer (NCT/EudraCT)
- Data om virkningsmekanisme (f.eks. fra DrugBank)
- Afklaring af, om den forudsagte indikation (manisk bipolar lidelse generelt) går ud over den godkendte indikation (akut agitation)
- Plan for sikkerhedsovervågning: lungefunktion/bronkospasme, sedation, ekstrapyramidale symptomer og gennemgang af samtidig medicin

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: loxapine prescribing information, Chartwell RX, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3e412c36-66b0-444b-833b-cea79976844e) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

