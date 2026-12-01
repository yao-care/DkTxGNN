---
layout: default
title: Tasonermin
parent: Kun modelforudsigelse (L5)
nav_order: 795
evidence_level: L5
indication_count: 10
monitor_inn: "Tasonermin"
predicted_indications: ["prostatic urethra urothelial carcinoma", "kidney pelvis sarcomatoid transitional cell carcinoma", "infiltrating bladder urothelial carcinoma sarcomatoid variant", "renal pelvis papillary urothelial carcinoma", "HER2 positive breast carcinoma", "uterine ligament adenocarcinoma", "endocervical carcinoma", "uterine ligament serous adenocarcinoma", "adenoid cystic carcinoma of the cervix uteri", "uterine ligament clear cell adenocarcinoma"]
last_modified_at: 2026-11-24
description: "Tasonermin: forudsagt ny indikation Urotelcarcinom i urethra prostatica (evidensniveau L5). Oprindelig indikation: Sarkom / bløddelssarkom"
---

# Tasonermin
{: .fs-9 }

Evidensniveau: **L5** | Forudsagte indikationer: **10** stk.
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

## Tasonermin: Fra sarkom til urotelcarcinom i urethra prostatica
{: .text-alpha }

## Resumé

Tasonermin er rekombinant humant TNF-alfa, som oprindeligt anvendes til behandling af bløddelssarkom (i kombination med melphalan ved isoleret lemperfusion). Ifølge vidensgrafen er der registreret relationer til sarkom, bløddelssarkom og cancer.
TxGNN-modellen forudsiger, at lægemidlet kan have effekt mod **urotelcarcinom i urethra prostatica**, men der er **ingen kliniske forsøg** og **ingen publikationer** i de data, der er indsamlet til denne rapport. Forudsigelsen bygger udelukkende på modellen.

---

## Hurtig oversigt

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Sarkom / bløddelssarkom (relation registreret i vidensgrafen; produktets godkendte indikationstekst er ikke angivet i de indsamlede data) |
| Forudsagt ny indikation | Urotelcarcinom i urethra prostatica |
| TxGNN-forudsigelsesscore | 0,9981 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 1 af 1) |
| Antal markedsføringstilladelser | 1 (gyldige: 1) |
| Anbefalet beslutning | Hold |

<!-- review:begin dk-lic-20261201r-tasonermin-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Antal godkendelser / 1 national markedsføringstilladelse" Rækken var en ekstra, modelskrevet række med et fast antal, som ikke følger Lægemiddelstyrelsens ugentlige data; den er fjernet (gennemgang 2026-12-01). Aktuelle antal og status vedligeholdes af programmet i rækkerne »Markedsstatus i Danmark« og »Antal markedsføringstilladelser« i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201r-tasonermin-1 -->

---

## Hvorfor er forudsigelsen (ikke) rimelig?

Tasonermin er rekombinant humant TNF-alfa. Det anvendes sammen med melphalan ved isoleret lemperfusion ved bløddelssarkom. Den foreslåede antitumorvirkning er selektiv ødelæggelse af tumorens karsystem og øget indtrængning af kemoterapi i tumoren. Ifølge ChEMBL (EMBL-EBI) er den registrerede virkningsmekanisme for Tasonermin (uofficiel oversættelse): »Ukendt«. Engelsk originaltekst: "Unknown" ([ChEMBL CHEMBL2107891 (tasonermin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2107891), CC BY-SA 3.0; hentet 2026-11-19).

Forbindelsen til urotelcarcinom bygger alene på TxGNN-forudsigelsen. Der er ingen kliniske eller litterære data, som understøtter den. Desuden er isoleret lemperfusion anatomisk ikke anvendelig til tumorer i urethra prostatica, og systemisk TNF-alfa har dosisbegrænsende toksicitet. Der er ikke beskrevet nogen alternativ lokal indgivelsesvej.

### Øvrige forudsagte indikationer (alle evidensniveau L5, anbefaling Hold)

| Rang | Sygdom | TxGNN-score | Bemærkning |
|---|---|---|---|
| 2 | Sarkomatoid overgangscellecarcinom i nyrebækkenet | 0,9980 | Sarkomatoid histologi minder om sarkom; ingen kliniske data |
| 3 | Infiltrerende urotelcarcinom i blæren, sarkomatoid variant | 0,9979 | Hypotese om fælles biologi med sarkom; lokal indgivelse ikke etableret |
| 4 | Papillært urotelcarcinom i nyrebækkenet | 0,9979 | Kun beregningsbaseret; leveringsvej uafklaret |
| 5 | HER2-positivt brystcarcinom | 0,9970 | TNF-alfa har både tumorfremmende og tumorhæmmende effekter; systemisk toksicitet er en barriere |
| 6 | Adenocarcinom i lig. uteri | 0,9962 | Ingen mekanistisk eller klinisk støtte |
| 7 | Endocervikalt carcinom | 0,9961 | Kun modelforudsigelse |
| 8 | Serøst adenocarcinom i lig. uteri | 0,9961 | Sjælden histologi; forsøg usandsynlige |
| 9 | Adenoid cystisk carcinom i cervix uteri | 0,9960 | Ingen specifik mekanistisk begrundelse |
| 10 | Klarcellet adenocarcinom i lig. uteri | 0,9959 | Leveringsvej og mekanisme ikke etableret |

---

## Klinisk forsøgsevidens

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

---

## Litteraturevidens

Der er i øjeblikket ingen relateret litteratur tilgængelig.

---

## Information om markedet i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28101838896 | Beromun | pulver og solvens til infusionsvæske, opløsning | Tasonermin | Gyldig |

Tabellen viser den eneste markedsføringstilladelse til et humant lægemiddel med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler.

<!-- licenses:end -->

Der er tale om 1 gyldig national tilladelse for et enkeltstofpræparat.

---

## Cytotoksicitet

| Punkt | Indhold |
|------|------|
| Klassifikation | Biologisk antineoplastisk middel (rekombinant TNF-alfa), anvendt sammen med cytostatikummet melphalan |
| Myelosuppression, kvalitæsvurdering | Se produktresuméet (SmPC) for advarsler og forsigtighedsregler |
| Emetogenicitet | Se produktresuméet (SmPC) |
| Monitorering | Se produktresuméet (SmPC) |
| Håndteringsbeskyttelse | Følg gældende regler for håndtering af cytotoksiske lægemidler, og se SmPC |

---

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner:** Ingen interaktioner blev fundet i de indsamlede data.
- Systemisk TNF-alfa har dosisbegrænsende toksicitet, hvilket begrænser enhver alternativ indgivelsesvej.

Se i øvrigt det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen understøttes kun af TxGNN-modellen (evidensniveau L5), uden kliniske forsøg eller publikationer. Indgivelsesvejen (isoleret lemperfusion) kan ikke overføres til de forudsagte tumorlokalisationer, og systemisk toksicitet er en væsentlig barriere.

**For at komme videre kræves følgende:**
- Data om virkningsmekanisme (MOA)
- Produktresumé med advarsler, kontraindikationer og godkendt indikationstekst
- Præklinisk eller klinisk evidens, der direkte undersøger urotelcarcinom
- En gennemførlig lokal eller regional indgivelsesstrategi og vurdering af ruteegnethed
- Sikkerhedsvurdering af TNF-alfa ved de ønskede doser og tumorlokalisationer

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation (med uofficiel oversættelse).

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde (revideret 2026-11-20; tidligere version gemt i loggen) | [ChEMBL CHEMBL2107891 (tasonermin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2107891) |
| 2026-12-01 | Ekstra række „Antal godkendelser: 1 national markedsføringstilladelse“ i Hurtigt overblik fjernet (antal vedligeholdes af programmet) | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

