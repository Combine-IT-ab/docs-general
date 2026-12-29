---
title: "Sätt upp ordersynk mellan bolag i Business Central"
description: "I Easy Connect Setup väljer du vilka bolag i Business Central som delar order, vilka order som synkas, hur internpriser sätts och vad som bokförs automatiskt."
lang: sv
translation_key: easy-connect-setup
product: easy-connect
last_reviewed: 2026-12-29
---
# Sätt upp ordersynk mellan bolag i Business Central

I Easy Connect Setup kopplar du ett säljande bolag till lagerbolaget som levererar dess order. Du väljer också vilka order som synkas, hur internpriser räknas fram och vilka inköpsdokument som bokförs automatiskt. Gör det här innan du sätter upp någon annan del av Easy Connect.

> **Vy i Business Central:** Easy Connect Setup

## Sätt upp ett bolagspar

1. Sök efter **Easy Connect Setup** i Business Central.
2. Ange det säljande bolaget i **Subsidiary Company Name** och lagerbolaget i **Central Company**.
3. Ange det lagerställe (**Location Code**) som dotterbolaget använder för order som centralbolaget levererar.
4. Sätt filtret i **Sync to Central Table View**, så att bara rätt order synkas.
5. Sätt filtret i **Block Update Table View**, så att en order inte kan ändras när centralbolaget har börjat arbeta med den.
6. Fyll i prisfälten om Easy Connect ska räkna fram internpriser.
7. Öppna **Actions → Field Mappings** och [mappa fälten](sync-data-fields.md).
8. [Starta jobbköerna](job-queues.md) i båda bolagen.

## Bolag och filter

| Fält | Beskrivning |
|---|---|
| **Subsidiary Company Name** | Det säljande bolaget, där försäljningsordern skapas. |
| **Central Company** | Lagerbolaget som levererar varorna åt dotterbolaget. |
| **Location Code** | Lagerstället i dotterbolaget där order för Easy Connect skapas. |
| **Sync to Central Table View** | Ett filter som avgör vilka försäljningsorder i dotterbolaget som synkas till centralbolaget. |
| **Block Update Table View** | Ett filter som stoppar uppdateringar från dotterbolaget när ett villkor i centralbolaget är uppfyllt, till exempel när ordern plockas. |

## Orderrader

| Fält | Beskrivning |
|---|---|
| **Auto Ship Service-Only Lines** | Tjänsterader, till exempel frakt, levereras automatiskt när den första fysiska artikeln levereras från centralbolaget. |
| **Allow New Lines from Central** | Centralbolaget kan lägga till rader på dotterbolagets order, till exempel frakt eller avgifter. |

## Internpriser

| Fält | Beskrivning |
|---|---|
| **Central Price List** | Prislistan som används för att räkna fram internpriset från centralbolaget till dotterbolaget. |
| **Central Cust. Price Group** | En kundprisgrupp som används för att sätta priset mellan bolagen. |
| **Central Cust. Currency Code** | Valutan, när priserna till dotterbolaget inte är i centralbolagets egen valuta. |

Priserna uppdateras av jobbet [WCM EasyConnect PriceList Job](job-queues.md).

## Bokföring och omförsök

| Fält | Beskrivning |
|---|---|
| **Auto-Post Purchase Invoices** | Inköpsfakturor från centralbolaget bokförs automatiskt i dotterbolaget. |
| **Auto-Post Purchase Cr. Memo** | Inköpskreditnotor från centralbolaget bokförs automatiskt i dotterbolaget. |
| **Error Try Count** | Hur många gånger en misslyckad synkning görs om. 0 betyder ingen gräns. |

## Relaterat

- [Översikt över Easy Connect](README.md)
- [Mappa fält mellan bolagen](sync-data-fields.md)
- [Jobbköer](job-queues.md)
- [Order synkas inte automatiskt](../../how-to/easy-connect/orders-not-handled-automatically.md)
