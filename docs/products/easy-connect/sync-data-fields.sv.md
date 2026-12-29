---
title: "Mappa orderfält mellan bolag i Business Central"
description: "I Sync Data Fields väljer du vilka orderfält Easy Connect kopierar mellan två bolag i Business Central, åt vilket håll och med vilket värde."
lang: sv
translation_key: easy-connect-sync-data-fields
product: easy-connect
last_reviewed: 2026-12-29
---
# Mappa orderfält mellan bolag i Business Central

I Sync Data Fields väljer du vilka fält på försäljningsorder och returorder som Easy Connect kopierar mellan det säljande bolaget och lagerbolaget. För varje fält anger du riktningen, och om värdet kopieras som det är eller ersätts. Varje rad är ett fält i en tabell i Business Central, till exempel på orderhuvudet eller orderraden.

> **Vy i Business Central:** Sync Data Fields. Öppna den från **Easy Connect Setup → Actions → Field Mappings**.

## Exempel

| Du vill | Riktning | Ställ in |
|---|---|---|
| Kopiera artiklar, antal, dimensioner och beskrivningar till lagerbolaget | Dotterbolag → centralbolag | **Active** för Subsidiary → Central |
| Använda ett fast kundnummer i lagerbolaget | Dotterbolag → centralbolag | **Substitute Value Type** = Fixed Text och **Substitute Value** = kundnumret, till exempel `IC-1000` |
| Skicka tillbaka spårningsnumret till det säljande bolaget | Centralbolag → dotterbolag | **Active** för Central → Subsidiary |

I det andra exemplet ignoreras kundnumret i dotterbolaget. Ordern i centralbolaget får alltid `IC-1000`.

## Fältet

| Fält | Beskrivning |
|---|---|
| **Subsidiary Company Name** | Dotterbolaget som raden gäller. Visas bara när uppsättningen har flera dotterbolag. |
| **Table Name** | Tabellen i Business Central, till exempel Sales Header eller Sales Line. |
| **Field No.** | Fältets nummer i tabellen. |
| **Field Caption** | Fältets namn, till exempel Sell-to Customer No. |

## Riktning

| Fält | Beskrivning |
|---|---|
| **Active – Subsidiary → Central** | Fältet kopieras från dotterbolaget till centralbolaget. På för de flesta fält. |
| **Active – Central → Subsidiary** | Fältet kopieras från centralbolaget till dotterbolaget. Normalt av, utom för värden som spårningsnummer. |

## Validering och villkor

| Fält | Beskrivning |
|---|---|
| **OnField Validate** | Måste vara på för att fältet ska vara med i synkningen. Är det av ignorerar Easy Connect fältet. |
| **Subsidiary Field Mandatory (SO)** | Fältet krävs på försäljningsorder i dotterbolaget. |
| **Subsidiary Field Mandatory (RO)** | Fältet krävs på returorder i dotterbolaget. |
| **Condition Code** | Ett valfritt villkor som avgör när fältet används. Logiken är densamma som i [villkorslistan i Web Connect](../web-connect/general/condition-list.md). |
| **Validation Order** | Ordningen som fält i samma tabell valideras i. 0 är standardordningen. |

## Ersätt ett värde

| Fält | Beskrivning |
|---|---|
| **Substitute Value Type** | Var det nya värdet kommer från: Fixed Text eller Field Value. |
| **Substitute Value** | Värdet som används i stället för det ursprungliga. Vanligt för kundnummer, priser och bokföringsmallar. |

## Relaterat

- [Sätt upp bolagen](setup.md)
- [Följ synkningen i loggen](sync-log-entries.md)
- [Översikt över Easy Connect](README.md)
