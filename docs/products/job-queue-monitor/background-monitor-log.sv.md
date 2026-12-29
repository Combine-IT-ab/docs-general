---
title: "Background Monitor Log: jobb i jobbkön som stannat och startats om"
---
# Background Monitor Log: jobb i jobbkön som stannat och startats om

> **BC view name:** Background Monitor Log

Background Monitor Log visar varje händelse som Job Queue Monitor har hanterat i Business Central: vilken jobbköpost som fick fel, när och med vilket felmeddelande. Använd den för att hitta jobb som får fel gång på gång.

## Fält

| Fält | Beskrivning |
|---|---|
| **Entry No.** | Loggpostens nummer. |
| **Created DateTime** | När monitorn hittade problemet. |
| **Record ID Text** | Posten som händelsen gäller, till exempel jobbköposten. |
| **Job Name** | Jobbets namn, till exempel *WCM Upload Job*. |
| **Job Status** | Jobbets status när monitorn hittade det, oftast *Error*. |
| **Error Message** | Felmeddelandet från jobbet. |
| **Successful** | Resultatet av monitorns åtgärd. *Action Applied* betyder att monitorn har hanterat händelsen. |
| **Successful DateTime** | När åtgärden gjordes. |

## Så läser du loggen

| Du ser | Det betyder oftast | Gör så här |
|---|---|---|
| Enstaka rader då och då, med olika fel | Tillfälliga fel, till exempel två jobb som uppdaterade samma post | Ingenting, så länge jobbet körs igen. |
| Samma jobb och samma felmeddelande många gånger | Orsaken finns kvar, och en omstart hjälper inte | Rätta det som felmeddelandet beskriver. |
| Inga nya rader trots att ett jobb har stannat | Posten övervakas inte, eller så har monitorn stannat | Kontrollera **Monitor Active** på posten och **Last Monitor Run** i [Background Monitor Setup](background-monitor-setup.md). |

*Action Applied* betyder inte att orsaken till felet är rättad. Kontrollera postens status i **Job Queue Entries**.

## Inte samma som Web Connect Background Log Entries

| Logg | Hör till | Visar |
|---|---|---|
| **Background Monitor Log** | Job Queue Monitor | Jobb som stannat och som monitorn hanterat, för alla jobbköposter som övervakas |
| [Web Connect Background Log Entries](../web-connect/general/background-log-entries.md) | Web Connect | Vad jobben i Web Connect gör just nu, steg för steg |

## Relaterat

- [Övervaka och starta om jobbköposter som stannat](how-to-configure.md)
- [Background Monitor Setup](background-monitor-setup.md)
- [Jobbkön i Business Central körs inte](../../how-to/job-queue-monitor/job-queue-not-running.md)
