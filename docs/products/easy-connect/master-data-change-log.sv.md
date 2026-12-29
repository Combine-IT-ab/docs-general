---
title: "Följ ändringar i grunddata i Business Central"
description: "Easy Connect Master Data Change Log visar vilka artiklar, priser och andra grunddataposter som har ändrats i Business Central och är redo att skickas vidare."
lang: sv
translation_key: easy-connect-master-data-change-log
product: easy-connect
last_reviewed: 2026-12-29
---
# Följ ändringar i grunddata i Business Central

Master Data Change Log visar vilka grunddataposter som Easy Connect har upptäckt som ändrade i bolaget som äger grunddatan. Använd den för att kontrollera att en ändrad artikel eller prislista har kommit med. Loggen följer bara ändringar. Jobbet **WCM Job Queue Master Data** läser den och skickar data till de andra bolagen.

> **Vy i Business Central:** Easy Connect Master Data Change Log

## Fält

| Fält | Beskrivning |
|---|---|
| **Table ID** | Tabellen där ändringen gjordes, till exempel Price List Header. |
| **Record ID** | Posten som ändrades. |
| **Date/Time** | När Easy Connect upptäckte ändringen. |
| **Rec. Timestamp** | Postens egen tidsstämpel i Business Central, som avgör om den har ändrats. |

## En ändring har inte nått det andra bolaget

| Du ser | Det betyder | Gör så här |
|---|---|---|
| Posten finns inte i loggen | Ändringen är inte med i synkningen | Kontrollera att ändringen gjordes i [bolaget som äger grunddatan](master-data-companies.md) och att tabellen är aktiv i [Master Data Handling](master-data-handling.md). |
| Posten finns i loggen men är inte uppdaterad i det andra bolaget | Ändringen är upptäckt men inte skickad, eller så misslyckades körningen | Kontrollera att [jobbet](job-queues.md) körs, och läs **Syn. Message** på tabellen i [Master Data Handling](master-data-handling.md). |

Loggen går inte att redigera. Vad som synkas ställs in i Master Data Handling och Master Data Companies.

## Relaterat

- [Synka grunddata mellan bolag](master-data-handling.md)
- [Välj bolaget som äger grunddatan](master-data-companies.md)
- [Jobbköer](job-queues.md)
