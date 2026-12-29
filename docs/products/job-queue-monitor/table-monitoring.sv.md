---
title: "Tabellövervakning: larm när för få eller för många poster skapas i Business Central"
---
# Tabellövervakning: larm när för få eller för många poster skapas i Business Central

> **BC view name:** General Table Monitor Entries, i Background Monitor Setup

Tabellövervakningen i Job Queue Monitor räknar posterna i en tabell i Business Central och larmar när de är färre eller fler än du väntar dig. Den hittar problem som aldrig ger ett felmeddelande, till exempel när det inte kommer några nya order från webbshoppen.

## När du använder den

- **Inga nya order:** färre försäljningsorder än normalt under dagen.
- **För mycket data:** långt fler poster än normalt, till exempel när en integration skapar dubbletter.
- **En integration som tystnat:** jobben körs utan fel, men ingenting kommer in.

## Sätt upp en regel

1. Öppna **Background Monitor Setup** och gå till **General Table Monitor Entries**.
2. Lägg till en rad med **Code** och **Description**.
3. Ange **Table No.**, till exempel 36 för försäljningsorder (Sales Header).
4. Ställ in **Monitor Start Time** och **Monitor End Time**.
5. Ange det normala minsta och högsta antalet poster.
6. Välj om regeln räknar nya poster, ändrade poster eller båda.
7. Slå på **Enabled** på raden.

Monitorn måste vara startad, se [Övervaka och starta om jobbköposter som stannat](how-to-configure.md).

## Exempel: försäljningsorder

Orderinflödet är olika vid olika tider på dygnet. Använd en regel för varje period, med ett eget minsta antal.

| Code | Table No. | Monitor Start Time | Monitor End Time | Minsta antal | Högsta antal |
|---|---|---|---|---|---|
| ORDERS-DAY | 36 | 08:01 | 17:00 | 2 | 9999 |
| ORDERS-EVENING | 36 | 17:01 | 23:59 | 1 | 9999 |

Högsta antalet 9999 är så högt att regeln i praktiken bara larmar för för få order.

## Fält

| Fält | Beskrivning |
|---|---|
| **Enabled** | Regeln är aktiv. |
| **Code** | En unik kod för regeln. |
| **Description** | Vad regeln övervakar. |
| **Table No.** | Numret på tabellen som övervakas. |
| **Monitor Start Time** | Klockslaget då övervakningen börjar. |
| **Monitor End Time** | Klockslaget då övervakningen slutar. |
| **Last Alarm Type** | Typen av det senaste larmet, till exempel *Less Records Created than expected*. |
| **Last Alarm Date Time** | När det senaste larmet utlöstes. |
| **Normal Minimum Count Entries during Interval** | Larmar om posterna är färre än så här. 0 stänger av kontrollen. |
| **Normal Maximum Count Entries during Interval** | Larmar om posterna är fler än så här. Ange ett högt tal om du bara vill övervaka det minsta antalet. |

## Relaterat

- [Background Monitor Setup](background-monitor-setup.md)
- [Background Monitor Log](background-monitor-log.md)
- [Job Queue Monitor](README.md)
