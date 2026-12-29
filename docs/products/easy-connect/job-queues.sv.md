---
title: "Jobbköer för synkning mellan bolag i Business Central"
description: "Easy Connect använder tre jobbköer i Business Central: för order mellan bolag, internpriser och grunddata. Se i vilket bolag var och en körs."
lang: sv
translation_key: easy-connect-job-queues
product: easy-connect
last_reviewed: 2026-12-29
---
# Jobbköer för synkning mellan bolag i Business Central

Easy Connect använder tre jobbköer i Business Central: en för order, en för interna prislistor och en för grunddata. Orderjobbet måste köras i både dotterbolaget och centralbolaget. Utan jobbköerna synkas ingenting automatiskt.

| Jobb | Vad det gör | Bolag | Hur ofta |
|---|---|---|---|
| **WCM Run Document Sync** | Synkar försäljningsorder och uppdateringar som leveranser, fakturering och statusändringar | Både dotterbolaget och centralbolaget | Med några minuters mellanrum |
| **WCM EasyConnect PriceList Job** | Skapar och uppdaterar interna prislistor, när priserna bygger på centralbolaget | Se [Internpriser](setup.md#internal-prices) | Oftast en gång om dagen |
| **WCM Job Queue Master Data** | Skickar artiklar, prislistor och andra tabeller som valts i [Master Data Handling](master-data-handling.md) | Bara centralbolaget | En gång om dagen rekommenderas |

## Kontrollera att jobben körs

1. Öppna **Job Queue Entries** (jobbkötransaktioner) i dotterbolaget.
2. Kontrollera att jobben finns och att **Status** är Ready.
3. Gör samma sak i centralbolaget.
4. Starta om jobb som har stannat.

Använd [Job Queue Monitor](../job-queue-monitor/README.md) för att starta om stannade jobb automatiskt och få ett mejl när det händer.

## Relaterat

- [Order synkas inte automatiskt](../../how-to/easy-connect/orders-not-handled-automatically.md)
- [Sätt upp bolagen](setup.md)
- [Synka grunddata mellan bolag](master-data-handling.md)
