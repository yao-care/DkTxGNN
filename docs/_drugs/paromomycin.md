---
layout: default
title: Paromomycin
parent: Kun modelforudsigelse (L5)
nav_order: 632
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "paromomycin"
predicted_indications: ["idiopathic copper-associated cirrhosis", "primitive portal vein thrombosis", "hepatopulmonary syndrome", "hepatoportal sclerosis", "early-onset familial noncirrhotic portal hypertension", "hepatic porphyria", "acute urate nephropathy", "peritonitis"]
description: "Paromomycin: forudsagt ny indikation Idiopathic copper-associated cirrhosis (evidensniveau L5). I Danmark kun godkendt som veterinærlægemiddel"
---

# Paromomycin
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **8** stk.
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

## Paromomycin: Idiopathic copper-associated cirrhosis
{: .text-alpha }

## Resumé i én sætning

Paromomycin er et dårligt absorberet aminoglykosid-antibiotikum, som oprindeligt anvendes ved hepatisk koma og hepatisk encefalopati.
TxGNN-modellen forudsiger, at det kan have effekt ved **idiopatisk kobberassocieret cirrose**, men der er **ingen kliniske forsøg** og **ingen relevant litteratur**, der understøtter denne retning. Forudsigelsen hviler udelukkende på modellen.

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Idiopathic copper-associated cirrhosis |
| TxGNN-forudsigelsesscore | 0.9990 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Kun godkendt som veterinærlægemiddel |
| Antal markedsføringstilladelser | 0 (gyldige: 0) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Paromomycin (uofficiel oversættelse): »Hæmmer af det bakterielle 70S-ribosom«. Engelsk originaltekst: "Bacterial 70S ribosome inhibitor" ([ChEMBL CHEMBL2206196 (paromomycin sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2206196), CC BY-SA 3.0; hentet 2026-12-01). Paromomycin er et aminoglykosid, der virker i tarmlumen og kun absorberes i ringe grad. Ved hepatisk encefalopati menes effekten at bero på reduktion af ammoniakproducerende tarmbakterier.

Der er ikke identificeret nogen plausibel mekanistisk sammenhæng mellem denne tarmvirkning og kobberdrevet leverskade. Uden kendt virkningsmekanisme kan koblingen ikke vurderes yderligere.

Andre forudsagte indikationer i datasættet (bl.a. hepatopulmonalt syndrom, peritonitis, primitiv portavenetrombose) har heller ikke direkte klinisk støtte. For hepatopulmonalt syndrom findes et spekulativt, indirekte argument om tarmdekontaminering, men uden data for paromomycin.

---

## Klinisk forsøgsevidens

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er ingen relateret litteratur for den primære forudsagte indikation (idiopatisk kobberassocieret cirrose).

Til information: For den lavere rangerede forudsigelse *peritonitis* blev der fundet 16 publikationer. De omhandler overvejende amøbiasis og leishmaniasis (modtagelighed, resistens, kombinationer og formuleringer) og ikke peritonitis. De ser ud til at være fundet via overlap i nøgleord og giver ingen direkte klinisk evidens for den pågældende indikation. De er derfor ikke medtaget som evidens.

---

## Markedsinformation i Danmark

<!-- licenses:begin -->

Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler indeholder ingen markedsføringstilladelser til humane lægemidler med dette aktive stof.

Dataene indeholder 4 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet).

<!-- licenses:end -->

Producent: Huvepharma NV. Status: gyldig, enkeltstofpræparat.

---

## Sikkerhedsovervejelser

- **Kontraindikationer fra vidensgrafen** (afledt af TxGNN-vidensgrafen, ikke af produktresuméet): nyresygdom, pyoureter, høretab samt X-bundet blandet døvhed med perilymfatisk gusher. Disse bør verificeres mod det godkendte produktresumé.
- **Lægemiddelinteraktioner**: 41 interaktioner er identificeret. Blandt de vigtigste:
  - **Alvorlige (Major)**: Vibrio cholerae CVD 103-HgR levende vaccine, samt neuromuskulære blokkere (cisatracurium, atracurium, doxacurium, metocurin, mivacurium).
  - **Moderate**: protonpumpehæmmere (omeprazol, esomeprazol, lansoprazol, dexlansoprazol, rabeprazol), østrogener (ethinylestradiol, estradiol, mestranol), methotrexat, mycophenolatmofetil, picosulfat, enfluran og indium-111-oxyquinolin.
  - **Mindre (Minor)**: digoxin.
- **Generelt**: Aminoglykosider er forbundet med nefrotoksicitet og ototoksicitet, især ved nedsat nyrefunktion eller beskadiget tarmslimhinde, hvor absorptionen kan stige. Dette er relevant i lyset af de ovennævnte kontraindikationer.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige sikkerhedsoplysninger, da advarsler og kontraindikationer fra produktresuméet ikke er tilgængelige i de indsamlede data.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen er udelukkende modelbaseret (L5) uden kliniske forsøg eller relevant litteratur, og der er ingen plausibel mekanisme, der forbinder paromomycins tarmlumenvirkning med kobberassocieret cirrose. Samtidig er sikkerhedsdata fra produktresuméet ikke tilgængelige.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA), f.eks. fra DrugBank
- Advarsler og kontraindikationer fra det danske produktresumé hos Lægemiddelstyrelsen
- Præklinisk eller mekanistisk evidens for en sammenhæng mellem paromomycin og kobberassocieret leversygdom
- Vurdering af administrationsvej og systemisk eksponering, da paromomycin er dårligt absorberet
- Overvejelse af, om en af de øvrige forudsigelser (f.eks. hepatopulmonalt syndrom) har et mere rimeligt biologisk grundlag at undersøge først

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra databasen ChEMBL | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [ChEMBL CHEMBL2206196 (paromomycin sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2206196) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

