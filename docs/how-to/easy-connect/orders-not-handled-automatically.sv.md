---
title: "Order synkas inte mellan bolag i Business Central"
description: "En order i Easy Connect skapas inte i det andra bolaget i Business Central. Kontrollera jobbkön, filtret i Setup och synkloggen, i den ordningen."
lang: sv
translation_key: easy-connect-orders-not-handled
product: easy-connect
last_reviewed: 2026-12-29
---
# Order synkas inte mellan bolag i Business Central

När Easy Connect inte skapar en order i det andra bolaget i Business Central är den vanligaste orsaken att jobbkön har stannat i dotterbolaget. Fältet **Sync Qualified** på dokumentet är då **No**. Körs jobben ska du kontrollera filtret i Setup och felen i synkloggen.

## Så kvalificeras en order

1. En order skapas i dotterbolaget.
2. Jobbkön för Easy Connect utvärderar ordern.
3. Uppfyller ordern villkoren sätter jobbet **Sync Qualified** till **Yes**.
4. Ordern synkas till centralbolaget.

Körs inte jobbet händer aldrig steg 2, och ordern står kvar på **No**.

## 1. Kontrollera jobbköerna

1. Öppna **Job Queue Entries** (jobbkötransaktioner) i dotterbolaget.
2. Kontrollera att [jobben för Easy Connect](../../products/easy-connect/job-queues.md) finns, att **Status** är Ready och att de körs.
3. Gör samma sak i centralbolaget. Jobben måste köras i båda bolagen.
4. Starta om jobb som har stannat.

När jobben körs igen utvärderas väntande order och skapas i centralbolaget.

## 2. Kontrollera filtret

Körs jobben men ordern fortfarande är **No**, jämför ordern med **Sync to Central Table View** i [Setup](../../products/easy-connect/setup.md). Bara order som matchar filtret synkas.

## 3. Kontrollera loggen

Öppna [Sync Log Entries](../../products/easy-connect/sync-log-entries.md) och leta upp ordern.

| Du ser | Gör så här |
|---|---|
| **Sync Error** är ikryssat | Läs **Message** och rätta felet. |
| Ordern är synkad, men en senare ändring saknas i centralbolaget | Kontrollera **Block Update Table View** i [Setup](../../products/easy-connect/setup.md). Det stoppar ändringar, till exempel när ordern plockas. |
| Felet är kvar efter att det rättats | Kontrollera **Error Try Count** i [Setup](../../products/easy-connect/setup.md). Det begränsar hur många gånger synkningen görs om. |

## Relaterat

- [Jobbköer](../../products/easy-connect/job-queues.md)
- [Synklogg](../../products/easy-connect/sync-log-entries.md)
- [Setup](../../products/easy-connect/setup.md)
