---
layout: default
title: Alfentanil
parent: Kun modelforudsigelse (L5)
nav_order: 36
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Alfentanil: forudsagt ny indikation Nefrogent syndrom med uhensigtsmæssig antidiurese (NSIAD) (evidensniveau L5). Oprindelig indikation: Ikke oplyst i de indsamlede data (godkendt indikationstekst er…"
monitor_inn: "alfentanil"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis"]
---

# Alfentanil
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

## Alfentanil: Fra smertelindring og anæstesi til nefrogent syndrom med uhensigtsmæssig antidiurese
{: .text-alpha }

## Resumé

Alfentanil er en kortvirkende opioid, der er markedsført i Danmark som injektions-/infusionsvæske. Den godkendte indikationstekst er ikke tilgængelig i de data, der er indsamlet til denne rapport. TxGNN-modellen forudsiger, at lægemidlet kan have effekt ved **nefrogent syndrom med uhensigtsmæssig antidiurese (NSIAD)**. Der er dog **ingen kliniske forsøg** og **ingen publikationer**, som understøtter forudsigelsen.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke oplyst i de indsamlede data (godkendt indikationstekst er tom) |
| Forudsagt ny indikation | Nefrogent syndrom med uhensigtsmæssig antidiurese (NSIAD) |
| TxGNN-forudsigelsesscore | 0.9951 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 3 af 3) |
| Antal markedsføringstilladelser | 3 (gyldige: 3) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Alfentanil (uofficiel oversættelse): »My-opioidreceptoragonist«. Engelsk originaltekst: "Mu opioid receptor agonist" ([ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531), CC BY-SA 3.0; hentet 2026-12-01). Alfentanil er dog kendt som en mu-opioidreceptoragonist, der anvendes til anæstesi og analgesi.

NSIAD skyldes aktiverende mutationer i vasopressin V2-receptoren (AVPR2), som giver uhensigtsmæssig vandreabsorption i nyrerne, selv når vasopressinniveauet er undertrykt. Der er ikke noget kendt, plausibelt grundlag for, at en mu-opioidagonist kan korrigere en konstitutivt aktiv V2-receptor. Opioider er tværtimod generelt forbundet med øget ADH-frigivelse eller antidiuretiske effekter, hvilket i værste fald kan forværre hyponatriæmi frem for at behandle den.

Den høje score kommer fra TxGNN-modellen (deep learning) og kan afspejle ligheder, som modellen har lært mellem beslægtede sygdomme, ikke biologisk evidens. Forudsigelsen bør derfor betragtes som en ren beregningsmæssig hypotese.

---

## Evidens fra kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er i øjeblikket ingen relateret litteratur tilgængelig.

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28106157118 | Alfentanil "Kalceks" | injektions-/infusionsvæske, opløsning | Alfentanilhydrochloridhydrat | Gyldig |
| 28107590126 | Alfentanil “Hameln” | injektionsvæske, opløsning | Alfentanilhydrochloridhydrat | Gyldig |
| 28101110682 | Rapifen | injektionsvæske, opløsning | Alfentanilhydrochloridhydrat | Gyldig |

Tabellen viser alle 3 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

- **Sygdomme med kontraindikationssignal i videngrafen** (afledt af TxGNN-videngrafen PrimeKG, ikke af produktresuméet): nyresygdom, pyoureter, leversygdom, galdeblæresygdom, hypotension, pseudotumor cerebri og intrakraniel hypertension.
- **Lægemiddelinteraktioner:** I alt 201 interaktioner er registreret. Blandt de første 20 i de indsamlede data er følgende klassificeret som **alvorlige (Major)**: aprepitant, bupropion, clarithromycin, clotrimazol, dexfenfluramin, dolasetron, fenfluramin, granisetron og lorcaserin. Flere er **moderate**, bl.a. atropin, cimetidin, clidinium, dexamethason, dicyclomin, dronabinol, eluxadolin, glycerolphenylbutyrat, glycopyrronium, hyoscyamin og mazindol.

Den fulde sikkerhedsinformation (advarsler og kontraindikationer) fremgår af det godkendte produktresumé (SmPC), som ikke har været tilgængeligt ved udarbejdelsen af denne rapport.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen bygger udelukkende på en høj modelscore uden kliniske forsøg eller litteratur. Der findes ikke en plausibel mekanisme, og opioiders antidiuretiske egenskaber kan potentielt forværre tilstanden.

**For at komme videre kræves følgende:**
- Hentning og gennemgang af produktresuméet fra Lægemiddelstyrelsen (advarsler, kontraindikationer og godkendt indikation)
- Data om virkningsmekanisme (MOA) fra DrugBank
- Mekanistisk eller præklinisk evidens for en sammenhæng mellem mu-opioidreceptorer og AVPR2-aktivering ved NSIAD
- Vurdering af, om administrationsvejen (injektion/infusion) er forenelig med en eventuel ny indikation

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra databasen ChEMBL | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [ChEMBL CHEMBL1200531 (alfentanil hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200531) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

