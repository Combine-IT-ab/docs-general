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
2. Välj **New**. Regeln öppnas på en egen sida, **WCM Monitor Entry**.
3. Ange **Code**, **Description** och **Table No.**, till exempel 36 för försäljningsorder (Sales Header).
4. Vill du bara räkna vissa poster sätter du ett filter i **Table View**.
5. Välj veckodagar, **Monitor Start Time** och **Monitor End Time**.
6. Ange intervallets längd i **Interval Minuts**, till exempel 60.
7. Slå på **Count Inserted Records**, **Count Modified Records** eller båda.
8. Ange det normala minsta och högsta antalet poster under ett intervall.
9. Slå på **Send E-mail** och **Enabled**.
10. Välj **Test Monitor Now** för att testa regeln.

Monitorn måste vara startad, se [Övervaka och starta om jobbköposter som stannat](how-to-configure.md).

## Exempel: försäljningsorder

Orderinflödet är olika vid olika tider på dygnet och olika veckodagar. Använd en regel för varje period, med ett eget minsta antal.

| Code | Dagar | Tid | Interval Minuts | Minsta antal | Högsta antal |
|---|---|---|---|---|---|
| ORDERS-DAY | Måndag till fredag | 08:01 till 17:00 | 60 | 2 | 9999 |
| ORDERS-EVENING | Måndag till fredag | 17:01 till 23:59 | 60 | 1 | 9999 |

Med ORDERS-DAY får du ett larm om färre än 2 order skapas på 60 minuter under arbetstid. Högsta antalet 9999 är så högt att regeln i praktiken bara larmar för för få order.

## Fält

| Fält | Beskrivning |
|---|---|
| **Enabled** | Regeln är aktiv. |
| **Code** | En unik kod för regeln. |
| **Description** | Vad regeln övervakar. |
| **Table No.** | Numret på tabellen som övervakas. |
| **Table View** | Ett filter för vilka poster som räknas. |
| **Mondays** till **Sundays** | Veckodagarna då regeln är aktiv. |
| **Monitor Start Time** | Klockslaget då övervakningen börjar. |
| **Monitor End Time** | Klockslaget då övervakningen slutar. |
| **Interval Minuts** | Intervallets längd i minuter. Minsta och högsta antal gäller ett intervall. |
| **Count Inserted Records** | Räknar nya poster. |
| **Count Modified Records** | Räknar ändrade poster. |
| **Last Alarm Type** | Typen av det senaste larmet, till exempel *Less Records Created than expected*. |
| **Last Alarm Date Time** | När det senaste larmet utlöstes. |
| **Normal Minimum Count Entries during Interval** | Larmar om posterna är färre än så här. 0 stänger av kontrollen. |
| **Normal Maximum Count Entries during Interval** | Larmar om posterna är fler än så här. Ange ett högt tal om du bara vill övervaka det minsta antalet. |
| **Send E-mail** | Skickar mail vid larm. |
| **Repeat Alarm Interval (Min)** | Hur många minuter det går innan larmet upprepas. |

## Relaterat

- [Background Monitor Setup](background-monitor-setup.md)
- [Background Monitor Log](background-monitor-log.md)
- [Job Queue Monitor](README.md)
