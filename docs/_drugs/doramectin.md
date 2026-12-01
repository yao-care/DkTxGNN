---
layout: default
title: Doramectin
parent: Kun modelforudsigelse (L5)
nav_order: 275
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Doramectin"
predicted_indications: ["insomnia (disease)"]
description: "Doramectin: forudsagt ny indikation Insomni (insomnia (disease)) (evidensniveau L5). I Danmark kun godkendt som veterinærlægemiddel"
---

# Doramectin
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

## Doramectin: Insomni (insomnia (disease))
{: .text-alpha }

## Resumé i én sætning

Doramectin er et antiparasitært middel af avermectin-klassen, som i Lægemiddelstyrelsens data findes som dyrelægemiddel (Dectomax, pour-on-opløsning). TxGNN-modellen (deep learning) forudsiger, at stoffet kan have effekt mod **insomni** (score 0,9922), men der findes **ingen kliniske forsøg** og **ingen publikationer** direkte om søvnløshed.

<!-- review:begin dk-lic-20261201s-doramectin-1 -->

> **Rettelse ved gennemgang (2026-12-01)**: Oprindeligt stod der: "Doramectin er et antiparasitært middel af avermectin-klassen, som i Danmark er godkendt som dyrelægemiddel (Dectomax, pour-on-opløsning)." Faste antal og statusser for markedsføringstilladelserne er fjernet (gennemgang 2026-12-01), fordi de ændrer sig med Lægemiddelstyrelsens ugentlige data; aktuelle antal og status står i Hurtigt overblik og i tabellen under markedsinformationen. Kilde: [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/).

<!-- review:end dk-lic-20261201s-doramectin-1 -->

---

## Hurtigt overblik

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Insomni (insomnia (disease)) |
| TxGNN-prædiktionsscore | 0.9922 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Kun godkendt som veterinærlægemiddel |
| Antal markedsføringstilladelser | 0 (gyldige: 0) |
| Anbefalet beslutning | Hold |

---

## Hvorfor er denne forudsigelse rimelig?

Data om doramectins virkningsmekanisme er ikke tilgængelige i de data, der er indsamlet til denne rapport. Doramectin tilhører dog avermectinerne (som ivermectin). Disse stoffer er kendt som positive allosteriske modulatorer af GABA-A- og glutamatstyrede chloridkanaler. I teorien kan det fremme sedation og dermed give en indirekte forbindelse til søvnløshed.

Denne sammenhæng er spekulativ og understøttes ikke af søvnrelaterede data. Doramectin er desuden et veterinært middel, og det er et P-glykoprotein-substrat med dårlig passage over blod-hjerne-barrieren hos pattedyr. Det svækker hypotesen yderligere.

Rottestudier tyder på angstdæmpende og krampehæmmende egenskaber, forenelige med forstærket GABA-erg virkning. Der er ingen humane data.

---

## Evidens fra kliniske forsøg

Der er aktuelt ingen relaterede kliniske forsøg registreret for insomni.

---

## Evidens fra litteraturen

Der er ingen litteratur om insomni.

| PMID | År | Type | Tidsskrift | Hovedfund |
|------|-----|------|------|---------|
| [11246508](https://pubmed.ncbi.nlm.nih.gov/11246508/) | 2000 | Præklinisk (rotte, in vivo) | Comparative Biochemistry and Physiology. Toxicology & Pharmacology | Doramectin (100, 300 og 1000 µg/kg, s.c.) viste angstdæmpende og krampehæmmende egenskaber i adfærds- og neurokemiske undersøgelser, forenelige med påvirkning af GABA-erg signalering |
| [12184502](https://pubmed.ncbi.nlm.nih.gov/12184502/) | 2002 | Præklinisk (rotte, in vivo, beslægtet stof ivermectin) | Veterinary Research Communications | Mulige angstdæmpende effekter af ivermectin hos rotter, hvilket tyder på en klasseeffekt for avermectiner |

---

## Markedsinformation for Danmark

<!-- licenses:begin -->

Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler indeholder ingen markedsføringstilladelser til humane lægemidler med dette aktive stof.

Dataene indeholder 2 tilladelser til veterinærlægemidler (ATC-kode Q eller »Vet.« i navnet).

<!-- licenses:end -->

---

## Sikkerhedsovervejelser

Der er ikke fundet data om advarsler, kontraindikationer eller lægemiddelinteraktioner i de data, der er indsamlet til denne rapport. Se det godkendte produktresumé (SmPC) for sikkerhedsoplysninger.

Det skal bemærkes, at produktet er et dyrelægemiddel til pour-on-anvendelse, og at der ikke foreligger humane sikkerhedsdata. Ved CNS-aktive eksponeringer skal neurotoksicitet desuden vurderes nøje.

---

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen for insomni bygger udelukkende på modellen (L5), uden kliniske forsøg eller litteratur. Den mekanistiske forklaring er spekulativ, og stoffets begrænsede CNS-penetration hos mennesker taler imod.

**For at komme videre kræves:**
- Data om virkningsmekanisme (MOA) fra DrugBank
- Produktresumé med advarsler og kontraindikationer fra Lægemiddelstyrelsen
- Vurdering af neurotoksicitetsmargener ved CNS-aktive doser
- Vurdering af, om en human formulering og administrationsvej er mulig, da det nuværende produkt er et veterinært pour-on-præparat
- Sammenlægning af overlappende forudsigelser (insomni/søvnforstyrrelse og angst/angstlidelse) til videre vurdering

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side: udsagn kontrolleret mod Lægemiddelstyrelsens liste over godkendte lægemidler. Rettelser er begrænset til grundlæggende faktuelle udsagn; modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-12-01 | „i Danmark godkendt som dyrelægemiddel“ → „findes i Lægemiddelstyrelsens data som dyrelægemiddel“ | Rettet | [Lægemiddelstyrelsen: liste over godkendte lægemidler](https://laegemiddelstyrelsen.dk/en/sideeffects/find-medicines/lists-with-information-about-medicines/) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

