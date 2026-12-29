---
title: "Följ ordersynken mellan bolag i Business Central"
description: "Easy Connect Sync Log Entries visar vilka order som synkats mellan bolag i Business Central, vad som levererats och varför en synkning misslyckades."
lang: sv
translation_key: easy-connect-sync-log-entries
product: easy-connect
last_reviewed: 2026-12-29
---
# Följ ordersynken mellan bolag i Business Central

Sync Log Entries visar order och orderrader som Easy Connect synkar mellan dotterbolaget och centralbolaget. Börja här när en order inte har kommit fram till det andra bolaget eller en leverans inte har kommit tillbaka. Loggen är gemensam, så du ser samma poster från alla bolag i miljön.

> **Vy i Business Central:** Easy Connect Sync Log Entries

## Ta reda på varför en order inte synkas

| Du ser | Det betyder | Gör så här |
|---|---|---|
| **Synced to Central** är inte ikryssat | Ordern uppfyllde inte filtret för synkning | Kontrollera **Sync to Central Table View** i [Setup](setup.md). |
| **Sync Error** är ikryssat | Synkningen misslyckades | Läs **Message**. De tekniska detaljerna finns i **Error Callstack**. |
| **Pending Post** är ikryssat | Ett dokument, till exempel en leverans, kunde inte bokföras automatiskt | Rätta orsaken och välj **Actions → Post Pending Lines**. |
| Meddelandet säger att ordern redan finns på ett bokfört dokument | Ett dokument med samma ordernummer är redan bokfört i bolaget som nämns i meddelandet | Öppna det bokförda dokumentet och kontrollera om ordern fortfarande ska synkas. |
| Ordern finns inte i loggen | Jobbet kanske inte körs | Följ [Order synkas inte automatiskt](../../how-to/easy-connect/orders-not-handled-automatically.md). |

Om en mejladress för fel är uppsatt skickar Easy Connect också ett mejl när ett fel uppstår.

## Dokumentet

| Fält | Beskrivning |
|---|---|
| **Document Type** | Typ av dokument, till exempel Order. |
| **Document No.** | Dokumentets nummer. |
| **Line No.** | Raden på dokumentet. 0 är orderhuvudet. |
| **Subsidiary Company** | Bolaget där den ursprungliga ordern skapades. |
| **Central Company** | Bolaget som levererar ordern. |
| **Deleted** | Posten har tagits bort. |

## Synkningen

| Fält | Beskrivning |
|---|---|
| **Synced to Central** | Ordern uppfyllde filtret i [Setup](setup.md) och synkades till centralbolaget. |
| **Central Updated** | En ändring i dotterbolaget uppdaterade centralbolaget. |
| **Subsidiary Updated** | En ändring i centralbolaget uppdaterade dotterbolaget. |
| **Central Shipped Qty.** | Antalet som levererats från centralbolaget. |
| **Update Date Time** | När synkningen gjordes. |
| **Pending Post** | Den automatiska bokföringen misslyckades och dokumentet väntar på att bokföras manuellt. |
| **Sync Error** | Synkningen misslyckades. |
| **Message** | Ett kort felmeddelande. |
| **Error Callstack** | Det tekniska felmeddelandet. |

## Relaterat

- [Sätt upp bolagen](setup.md)
- [Mappa fält mellan bolagen](sync-data-fields.md)
- [Jobbköer](job-queues.md)
