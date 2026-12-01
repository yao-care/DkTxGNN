---
layout: default
title: Levocabastine
parent: Kun modelforudsigelse (L5)
nav_order: 493
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "levocabastine"
predicted_indications: ["allergic urticaria", "rosacea conjunctivitis"]
description: "Levocabastine: forudsagt ny indikation Allergisk urticaria (allergic urticaria) (evidensniveau L5). I Danmark, markedsføringstilladelser: 2 (gyldige: 2)"
---

# Levocabastine
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **2** stk.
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

## Levocabastine: Allergisk urticaria (allergic urticaria)
{: .text-alpha }

## Resumé

Levocabastin er et antihistamin, som oprindeligt anvendes til behandling af allergisk konjunktivitis (atopisk, papillær og vernal konjunktivitis). TxGNN-modellen forudsiger, at det kan have effekt ved **allergisk urticaria**. Evidensen er meget begrænset: **ingen kliniske forsøg** og **3 publikationer**, hvoraf ingen direkte viser effekt af levocabastin ved urticaria.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Allergisk urticaria (allergic urticaria) |
| TxGNN-forudsigelsesscore | 0.9918 |
| Evidensniveau | L5 (kun modelforudsigelse uden direkte studier af indikationen; de tilgængelige artikler er indirekte) |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 2 af 2) |
| Antal markedsføringstilladelser | 2 (gyldige: 2) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen rimelig?

Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Levocabastine (uofficiel oversættelse): »Histamin H1-receptorantagonist«. Engelsk originaltekst: "Histamine H1 receptor antagonist" ([ChEMBL CHEMBL1237102 (levocabastine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1237102), CC BY-SA 3.0; hentet 2026-12-01). Levocabastin er dog kendt som en selektiv histamin H1-receptorantagonist. Histamin, der virker via H1-receptorer, er den centrale mediator for kvaddel og kløe ved allergisk urticaria, så mekanismen er biologisk plausibel og i tråd med klasseanvendelsen af H1-antihistaminer ved urticaria.

Den oprindelige indikation (allergisk konjunktivitis) og den forudsagte indikation (allergisk urticaria) er begge histaminmedierede allergiske tilstande, hvilket forklarer modellens høje score.

Der er dog en vigtig begrænsning: Levocabastin markedsføres kun som lokale formuleringer (øjendråber og næsespray). Den systemiske eksponering herfra er lav, og det er uklart, om der kan opnås klinisk meningsfuld H1-blokade i huden. Den høje score afspejler sandsynligvis ligheden med andre H1-antihistaminer på klasseniveau snarere end lægemiddelspecifik evidens.

---

## Evidens fra kliniske forsøg

Der er for øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [8938880](https://pubmed.ncbi.nlm.nih.gov/8938880/) | 1996 | Klinisk studie (dobbeltblindet, randomiseret, placebokontrolleret crossover, n=22) | Rhinology | Levocabastin næsespray gav hurtig og effektiv beskyttelse mod allergeninduceret nasal provokation ved allergisk rhinitis (færre nysen og mindre rhinoré). Ikke et studie af urticaria. |
| [1685361](https://pubmed.ncbi.nlm.nih.gov/1685361/) | 1991 | Review | Clinical Pharmacokinetics | Gennemgang af farmakokinetik og farmakodynamik for andengenerations H1-antihistaminer ved allergisk rhinokonjunktivitis og kronisk urticaria. Handler om antihistaminer generelt. |
| [42585211](https://pubmed.ncbi.nlm.nih.gov/42585211/) | 2026 | Farmakovigilansanalyse | PLoS One | Deskriptiv analyse af bivirkninger for azelastin og levocabastin i WHO-VigiAccess. Giver ingen effektdata ved urticaria. |

---

## Information om markedet i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28101346388 | Benaliv | næsespray, suspension | Levocabastinhydrochlorid | Gyldig |
| 28101346488 | Benaliv | øjendråber, suspension | Levocabastinhydrochlorid | Gyldig |

Tabellen viser alle 2 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

**Lægemiddelinteraktioner:** I de indsamlede data er der kun registreret en farmakologisk målrelation (NTS₂-receptor, NTSR2), men ingen kliniske interaktioner med andre lægemidler, og bindingsdata for mennesker mangler.

Se i øvrigt det godkendte produktresumé (SmPC) for oplysninger om advarsler og kontraindikationer.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er biologisk plausibel på klasseniveau (H1-antagonisme), men der er ingen kliniske forsøg og ingen direkte litteratur for levocabastin ved allergisk urticaria. Da produktet kun findes som næsespray i Danmark, er det desuden usikkert, om tilstrækkelig systemisk eller kutan eksponering kan opnås.

**For at komme videre er følgende nødvendigt:**
- Data om systemisk eksponering efter lokal administration og vurdering af, om den er tilstrækkelig til H1-blokade i huden
- Vurdering af, om en anden administrationsvej eller formulering er nødvendig, samt sammenligning med allerede godkendte systemiske H1-antihistaminer ved urticaria
- Prækliniske eller eksplorative kliniske data (fx histamininduceret kvaddel-test) for levocabastin
- Gennemgang af produktresuméet for advarsler og kontraindikationer samt detaljerede data om virkningsmekanisme

---

## Andre forudsagte indikation: Rosacea-konjunktivitis

Levocabastin er også forudsagt til **rosacea-konjunktivitis** (TxGNN-score 0,9917, evidensniveau L5, beslutning: Hold). Der findes hverken kliniske forsøg eller litteratur. Okulær rosacea er primært drevet af dysfunktion i meibomske kirtler, inflammation i øjenlågskanten, mikrobielle faktorer og Demodex samt medfødt immunrespons og MMP-aktivitet, ikke primært af histaminmedieret allergi. En eventuel gavnlig effekt vil sandsynligvis være begrænset til symptomatisk lindring af kløe.

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra databasen ChEMBL | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [ChEMBL CHEMBL1237102 (levocabastine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1237102) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

