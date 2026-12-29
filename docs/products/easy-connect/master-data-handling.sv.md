---
title: "Synka grunddata mellan bolag i Business Central"
description: "Easy Connect skickar artiklar, prislistor och annan grunddata från ett bolag i Business Central till de andra. Du väljer tabeller, filter och fält själv."
lang: sv
translation_key: easy-connect-master-data-handling
product: easy-connect
last_reviewed: 2026-12-29
---
# Synka grunddata mellan bolag i Business Central

Med Master Data Handling i Easy Connect underhåller du artiklar, prislistor och annan grunddata i ett bolag i Business Central och skickar dem till de andra. Du väljer vilka tabeller och poster varje bolag får, och om ett värde ska kopieras, ersättas eller översättas. Data går alltid från centralbolaget till dotterbolagen.

> **Vy i Business Central:** Easy Connect Master Data Handling

## Det här kan du använda det till

| Du vill | Så gör du |
|---|---|
| Underhålla artiklar på ett ställe och använda dem i alla bolag | Skicka artikeltabellerna till varje dotterbolag |
| Skicka en intern prislista till bara ett bolag | Sätt ett filter på prislistan, till exempel Field1 = `INTERN-UK` |
| Ge dotterbolaget centralbolaget som leverantör på alla artiklar | Ersätt leverantörsnumret med ett fast värde |
| Använda olika koder i olika bolag | Översätt värdet med en översättningstabell |

## Sätt upp synkning av grunddata

1. Välj bolaget som äger grunddatan i [Master Data Companies](master-data-companies.md).
2. Öppna **Easy Connect Master Data Handling** och lägg till en rad för varje tabell och mottagande bolag.
3. Fyll i **Filter String** om bara en del av posterna ska skickas.
4. Öppna **Fields** och välj vad som ska hända med varje fält.
5. Slå på **Active**.
6. Schemalägg jobbet **WCM Job Queue Master Data** i centralbolaget. En gång om dagen rekommenderas. Se [Job Queues](job-queues.md).

## Tabeller

| Fält | Beskrivning |
|---|---|
| **Company Name** | Bolaget som tar emot data. |
| **Table ID** | Tabellens nummer i Business Central, till exempel 7001 för Price List Line. |
| **Table Name** | Tabellens namn. |
| **Active** | Slår på eller av synkningen av tabellen. |
| **Filter String** | Avgör vilka poster som skickas. |
| **Last Timestamp** | Tidsstämpeln för den senaste lyckade synkningen. |
| **Syn. Message** | Resultatet av den senaste körningen, lyckad eller fel. |

## Fält

Öppna dem från **Easy Connect Master Data Handling → Fields**.

| Fält | Beskrivning |
|---|---|
| **Table ID** och **Table Name** | Tabellen som fältet hör till. |
| **Field No.** och **Field Caption** | Fältets nummer och namn. |
| **Const. To Company Curr.** | Räknar om värdet till det mottagande bolagets valuta. |
| **Sync. Field Only** | Synkar bara det här fältet, oavsett andra inställningar. |
| **Substitute Value Type** | Var ersättningsvärdet kommer från: Fixed Text eller Field Value. |
| **Substitute Value** | Det fasta värdet, till exempel en valutakod som alltid ska vara `SEK`. |
| **Substitute Field No.** | Fältet som ersättningsvärdet hämtas från. |
| **Translation Table ID**, **Name** och **Field No.** | Tabellen och fältet där ett översatt värde slås upp, till exempel språk eller landskoder. |
| **Translation Type** | Hur översättningen görs, till exempel Language. |
| **Formula Type** och **Formula Value** | Ändrar värdet med en formel. Behövs sällan. |

## Relaterat

- [Välj bolaget som äger grunddatan](master-data-companies.md)
- [Se vilka ändringar som upptäckts](master-data-change-log.md)
- [Jobbköer](job-queues.md)
