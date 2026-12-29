---
title: "Välj bolaget som äger grunddatan i Business Central"
description: "I Easy Connect Master Data Companies väljer du vilket bolag i Business Central som äger artiklar, priser och annan grunddata, och vilka bolag som tar emot den."
lang: sv
translation_key: easy-connect-master-data-companies
product: easy-connect
last_reviewed: 2026-12-29
---
# Välj bolaget som äger grunddatan i Business Central

I Master Data Companies väljer du vilket bolag i Business Central som äger den gemensamma grunddatan, till exempel artiklar och prislistor. Easy Connect skickar grunddata från det bolaget till de andra. De andra bolagen tar bara emot den och skriver aldrig över den.

> **Vy i Business Central:** Easy Connect Master Data Companies

## Sätt upp bolagen

1. Öppna **Easy Connect Master Data Companies**.
2. Lägg till alla bolag som ska skicka eller ta emot grunddata.
3. Slå på **Master Data Company** för ett bolag. Det är oftast centralbolaget, som också är lagerbolaget.
4. Fortsätt med [tabellerna och fälten som ska skickas](master-data-handling.md).

Bara ett bolag kan äga grunddatan.

## Fält

| Fält | Beskrivning |
|---|---|
| **Company Code** | En intern kod för bolaget. |
| **Company** | Bolagets namn i Business Central. |
| **Master Data Company** | Bolaget som äger grunddatan. Påslaget för bara ett bolag. |
| **Currency Code** | Bolagets valuta, som information. |

## Relaterat

- [Synka grunddata mellan bolag](master-data-handling.md)
- [Se vilka ändringar som upptäckts](master-data-change-log.md)
