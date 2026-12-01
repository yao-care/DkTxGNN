---
layout: default
title: Levodopa
parent: Kun modelforudsigelse (L5)
nav_order: 495
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Levodopa: forudsagt ny indikation Rasmussens subakutte encefalitis (evidensniveau L5). Oprindelig indikation: Parkinsons sygdom (og beslægtede parkinsonistiske syndromer)"
monitor_inn: "LEVODOPA"
predicted_indications: ["Rasmussen subacute encephalitis"]
---

# Levodopa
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

## Levodopa: Fra Parkinsons sygdom til Rasmussens subakutte encefalitis
{: .text-alpha }

## Resumé i én sætning

Levodopa er en dopamin-forstadie, som oprindeligt bruges til behandling af Parkinsons sygdom og beslægtede parkinsonistiske syndromer.
TxGNN-modellen forudsiger, at det kan have effekt ved **Rasmussens subakutte encefalitis**,
men der er i øjeblikket **ingen kliniske forsøg** og **ingen publikationer**, der understøtter denne retning. Forudsigelsen hviler udelukkende på modellens score.

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Parkinsons sygdom (og beslægtede parkinsonistiske syndromer) |
| Forudsagt ny indikation | Rasmussens subakutte encefalitis |
| TxGNN-forudsigelsesscore | 0,9906 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: mindst 20) |
| Antal markedsføringstilladelser | mindst 20 |
| Anbefalet beslutning | Hold |

## Hvorfor er denne forudsigelse rimelig?

Levodopa er et forstadie til dopamin og bruges til at erstatte det manglende dopamin i striatum ved Parkinsons sygdom og relaterede syndromer. Ifølge afsnittet »Mechanism of Action« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Levodopa (uofficiel oversættelse): »Levodopa, den metaboliske forløber for dopamin, passerer blod-hjerne-barrieren og omdannes formentlig til dopamin i hjernen. Dette menes at være den mekanisme, hvorved levodopa lindrer symptomerne på Parkinsons sygdom.« Engelsk originaltekst: "Levodopa, the metabolic precursor of dopamine, crosses the blood-brain barrier and presumably is converted to dopamine in the brain. This is thought to be the mechanism whereby levodopa relieves symptoms of Parkinson's disease." ([DailyMed: Inbrija (levodopa) prescribing information, Merz Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=077c0f39-a3a2-4b2b-a184-09131889dcfb), version af 2026-07-20; hentet 2026-11-19).

Rasmussens encefalitis er en kronisk, ensidig, immunmedieret inflammatorisk hjernebetændelse med vanskeligt behandlelige fokale anfald og fremadskridende atrofi af den ene hjernehalvdel. Den centrale patologi (T-celle-medieret cytotoksicitet og neuroinflammation) har ingen oplagt kobling til en dopaminerg mekanisme.

Der er derfor ikke påvist en mekanistisk sammenhæng ud fra de foreliggende data. En eventuel forbindelse er spekulativ, f.eks. symptomatisk lindring af sekundære bevægelsesforstyrrelser som hemiparkinsonisme eller dystoni, men heller ikke dette understøttes af data. Scoren stammer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, f.eks. fænotyper som hemiparkinsonisme-hemiatrofi-syndromet, ikke biologisk evidens eller en reel terapeutisk sammenhæng.

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

## Litteraturevidens

Der er i øjeblikket ingen relateret litteratur tilgængelig.

## Oplysninger om markedet i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106100318 | Inbrija | inhalationspulver, hård kapsel | LEVODOPA | Gyldig |
| 28106531820 | Bopazir | kapsler, hårde | Benserazidhydrochlorid, LEVODOPA | Gyldig |
| 28106788122 | Carbidopa/Levodopa "Orifarm" | tabletter | CARBIDOPAMONOHYDRAT, LEVODOPA | Gyldig |
| 28106788222 | Carbidopa/Levodopa "Orifarm" | tabletter | CARBIDOPAMONOHYDRAT, LEVODOPA | Gyldig |
| 28106707621 | Carbidopa/Levodopa "Orion" | tabletter | CARBIDOPAMONOHYDRAT, LEVODOPA | Gyldig |

Tabellen viser 5 af mindst 20 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først. Dataene i denne rapport omfatter kun en del af tilladelserne.

<!-- licenses:end -->

## Sikkerhedsovervejelser

- **Kontraindikationer ifølge vidensgrafen** (afledt af relationer mellem lægemiddel og sygdom i TxGNN-vidensgrafen, ikke af produktresuméet): multipel systematrofi, postural ortostatisk takykardisyndrom, ortostatisk hypotension, lægemiddelinduceret dyskinesi, epilepsi, mavesår, angstlidelse, neurotisk lidelse, dysthymi, nyresygdom, pyoureter, leversygdom, galdeblæresygdom, mavesår/ulcus pepticum, åbenvinklet glaukom, vinkellukningsglaukom, psykotisk lidelse, skizofreniform lidelse, skizoaffektiv lidelse, psykisk lidelse, diabetes mellitus, diabetisk ketoacidose, melanom, myokardieinfarkt, koronar trombose, hæmoglobinopati, diarésygdom, pludseligt hjertestop og hjerteledningssygdom.
- **Lægemiddelinteraktioner**: Der er identificeret 100 mulige interaktioner (de 20 første er gennemgået).
  - *Moderate*: epinephrin, ephedrin, bupropion, metoclopramid, metronidazol, pyridoxin (vitamin B6), jern samt antikolinerge stoffer (methscopolamin, hyoscyamin, atropin, glycopyrronium, clidinium, dicyclomin, mepenzolat).
  - *Milde*: syreneutraliserende midler (aluminiumhydroxid, calciumcarbonat, magaldrat, magnesiumcarbonat, magnesiumhydroxid, magnesiumoxid).

Oplysninger om advarsler og kontraindikationer fra produktresuméet mangler. Se det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger.

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen understøttes kun af en høj modelscore (evidensniveau L5), uden kliniske forsøg, litteratur eller en påvist mekanistisk sammenhæng. Rasmussens encefalitis er immunmedieret, og en dopaminerg mekanisme har ingen klar rationale for den centrale patologi. Sikkerhedsdata fra produktresuméet mangler desuden.

**For at komme videre kræves følgende:**
- Detaljerede data om virkningsmekanisme (MOA) for levodopa
- Systematisk litteratursøgning og søgning efter kliniske forsøg for levodopa ved Rasmussens encefalitis
- Gennemgang af produktresuméet (advarsler og kontraindikationer) fra Lægemiddelstyrelsen
- Vurdering af, om forudsigelsen blot afspejler nærhed til hemiparkinsonistiske fænotyper, og om der er et reelt klinisk behov for symptomatisk behandling af bevægelsesforstyrrelser ved denne sygdom
- Vurdering af administrationsvejens egnethed (Inbrija er inhalationspulver til brug ved Parkinsons sygdom; de øvrige levodopapræparater i dataene er kombinationspræparater)

<!-- review:begin dk-lic-20261201p-levodopa-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Vurdering af administrationsvejens egnethed, da det eneste danske præparat (Inbrija) er inhalationspulver til brug ved Parkinsons sygdom" Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201p-levodopa-1 -->

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Inbrija (levodopa) prescribing information, Merz Pharmaceuticals, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=077c0f39-a3a2-4b2b-a184-09131889dcfb) |
| 2026-12-01 | „det eneste danske præparat (Inbrija)“ → Inbrija er inhalationspulver; de øvrige er kombinationspræparater | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

