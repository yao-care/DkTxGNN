---
layout: default
title: Cefazolin
parent: Kun modelforudsigelse (L5)
nav_order: 168
evidence_level: L5
indication_count: 8
monitor_inn: "cefazolin"
predicted_indications: ["infectious otitis media", "bronchitis", "middle ear disease", "chronic otitis media", "suppurative otitis media", "otosalpingitis", "non-suppurative otitis media", "allergic otitis media"]
last_modified_at: 2026-11-24
description: "Cefazolin: forudsagt ny indikation Infektiøs mellemørebetændelse (infectious otitis media) (evidensniveau L5). I Danmark, markedsføringstilladelser: 3 (gyldige: 3)"
---

# Cefazolin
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

## Cefazolin: første generations cefalosporin → infektiøs mellemørebetændelse (infectious otitis media)
{: .text-alpha }

## Opsummering i en sætning

Cefazolin er et første generations cefalosporin-antibiotikum, der hæmmer bakteriers cellevægssyntese og anvendes som injektionsvæske. TxGNN-modellen forudsiger, at det kan have effekt mod **infektiøs mellemørebetændelse (infectious otitis media)**. Der er dog **ingen kliniske forsøg** og kun **2 publikationer** (et ikke-relevant review og en indirekte kombinationsbehandlet case-rapport), så støtten er hovedsageligt modelbaseret.

## Hurtig oversigt

| Punkt | Indhold |
|------|------|
| Oprindelig indikation | Ikke registreret i de lokale data |
| Forudsagt ny indikation | Infektiøs mellemørebetændelse (infectious otitis media) |
| TxGNN-forudsigelsesscore | 0,9944 |
| Evidensniveau | L5 |
| Markedsstatus i Danmark | Markedsført (gyldige tilladelser: 3 af 3) |
| Antal markedsføringstilladelser | 3 (gyldige: 3) |
| Anbefalet beslutning | Hold |

## Hvorfor er denne forudsigelse rimelig?

Ifølge afsnittene »Mechanism of Action« og »Microbiology« i den produktinformation, som den amerikanske FDA har godkendt (Prescribing Information), for Cefazolin (uofficiel oversættelse): »Cefazolin er et antibakterielt lægemiddel. […] Cefazolin er et baktericidt middel, der virker ved hæmning af bakteriel cellevægssyntese.« Engelsk originaltekst: "Cefazolin is an antibacterial drug. […] Cefazolin is a bactericidal agent that acts by inhibition of bacterial cell wall synthesis." ([DailyMed: Cefazolin (cefazolin sodium) prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d91a8d13-99a0-4d87-88dc-71cbd37922b4), version af 2026-08-31; hentet 2026-11-19). Cefazolin tilhører de første generations cefalosporiner, som hæmmer bakteriers cellevægssyntese ved binding til penicillinbindende proteiner. Stoffet er aktivt mod grampositive kokker såsom streptokokker og methicillinfølsom *Staphylococcus aureus*, som kan forårsage mellemørebetændelse.

Aktiviteten mod *Haemophilus influenzae* og *Moraxella catarrhalis*, som er hyppige årsager til mellemørebetændelse, er imidlertid begrænset. Den mekanistiske sammenhæng er derfor kun delvis, og forudsigelsen bør betragtes som et hypotesegenererende resultat.

## Kliniske forsøg

Der er i øjeblikket ingen relaterede kliniske forsøg registreret.

## Litteraturevidens

| PMID | År | Type | Tidsskrift | Hovedresultater |
|------|-----|------|------|---------|
| [39567876](https://pubmed.ncbi.nlm.nih.gov/39567876/) | 2025 | Case-rapport | Ann Otol Rhinol Laryngol | Empirisk behandling med ceftazidim og cefazolin hos børn med Gradenigos syndrom (komplikation til akut mellemørebetændelse). Indirekte evidens og kombinationsbehandling. |
| [3742953](https://pubmed.ncbi.nlm.nih.gov/3742953/) | 1986 | Review | Clin Pharm | Behandling af Stevens-Johnsons syndrom; mellemørebetændelse nævnes kun som baggrund. Ikke relevant for cefazolins effekt. |

## Information om markedsføring i Danmark

<!-- licenses:begin -->

| Markedsføringstilladelsesnummer | Produktnavn | Lægemiddelform | Aktive stoffer | Status |
|---------|------|------|------|------|
| 28104990611 | Cefazolin "MIP" | pulver til injektions-/infusionsvæske, opløsning | CEFAZOLINNATRIUM | Gyldig |
| 28107329525 | Cefazolin "Noridem" | pulver til injektions-/infusionsvæske, opløsning | CEFAZOLINNATRIUM | Gyldig |
| 28107329625 | Cefazolin "Noridem" | pulver til injektions-/infusionsvæske, opløsning | CEFAZOLINNATRIUM | Gyldig |

Tabellen viser alle 3 markedsføringstilladelser til humane lægemidler med dette aktive stof i Lægemiddelstyrelsens lister over godkendte og afregistrerede lægemidler; gyldige tilladelser står først.

<!-- licenses:end -->

## Sikkerhedsovervejelser

- **Lægemiddelinteraktioner:** I alt 154 interaktioner er registreret. Moderate interaktioner omfatter bl.a. kanamycin, neomycin, streptomycin og picosulfat. Øvrige registrerede interaktioner har ukendt sværhedsgrad.

Se i øvrigt det godkendte produktresumé (SmPC) for fuldstændige oplysninger om advarsler og kontraindikationer.

## Konklusion og næste skridt

**Beslutning: Hold**

**Begrundelse:**
Forudsigelsen har en høj modelscore, men der findes ingen kliniske forsøg og ingen litteratur, der direkte undersøger cefazolin ved infektiøs mellemørebetændelse. Cefazolins begrænsede dækning af typiske mellemøre-patogener taler yderligere for forsigtighed.

**For at komme videre kræves:**
- Data om virkningsmekanisme og mikrobiologisk dækning mod typiske mellemøre-patogener
- Direkte kliniske studier eller systematiske reviews af cefazolin ved mellemørebetændelse
- Gennemgang af produktresuméet for advarsler og kontraindikationer
- Vurdering af egnethed af den injicerbare administrationsvej til denne indikation

<!-- review:begin log -->

## Gennemgangslog

Nedenfor er gennemgangsloggen for denne side. Sætningen om, at data om virkningsmekanismen ikke var tilgængelige, er erstattet med et uddrag fra den angivne officielle produktinformation eller database (med uofficiel oversættelse); modelforudsigelser, evidensniveauer og konklusioner er ikke omskrevet.

| Gennemgået | Punkt | Handling | Kilde |
|------|------|------|------|
| 2026-11-19 | Sætningen »data om virkningsmekanismen er ikke tilgængelige« erstattet med uddrag fra den amerikanske produktinformation | Sætning om manglende data om virkningsmekanismen erstattet med et uddrag med kilde | [DailyMed: Cefazolin (cefazolin sodium) prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d91a8d13-99a0-4d87-88dc-71cbd37922b4) |

<!-- review:end log -->

## Ansvarsfraskrivelse

Dette indhold er kun til forskningsformål og udgør ikke medicinsk rådgivning.
Klinisk validering er påkrævet før enhver klinisk anvendelse.

---

