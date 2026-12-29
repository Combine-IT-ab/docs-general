---
title: "Job Queue Monitor: övervaka jobbkön i Business Central"
description: "Job Queue Monitor från CombineIT övervakar jobbkön i Business Central, startar om jobb som stannat eller kör för länge och skickar mail när något går fel."
summary: "Job Queue Monitor från CombineIT är ett tillägg till Microsoft Dynamics 365 Business Central som övervakar jobbkön. Det hittar jobbköposter som stannat med fel eller kör för länge, startar om dem och skickar mail. Det installeras och konfigureras i ditt eget Business Central."
product: job-queue-monitor
type: product
appsource: "https://marketplace.microsoft.com/sv-se/product/dynamics-365-business-central/PUBID.martitab1633951001710%7CAID.jobqueuemonitor%7CPAPPID.6379bd31-0fe9-4350-967b-fcf704d6bf14?tab=Overview"
keywords:
  - business central jobbkö
  - övervaka jobbkö business central
  - business central job queue monitoring
faq:
  - question: "Kan Business Central starta om en jobbköpost som stannat?"
    answer: "Business Central försöker igen så många gånger som Maximum No. of Attempts anger. Därefter står posten kvar i Error tills någon startar om den. Job Queue Monitor sätter den till Ready automatiskt när Set to Ready är på."
  - question: "Kan jag få ett mail när ett jobb i jobbkön får fel?"
    answer: "Ja. Slå på E-mail on Error i Background Monitor Setup och ange mottagare. Du kan också få en daglig sammanfattning."
  - question: "Startar Job Queue Monitor jobb som står On Hold?"
    answer: "Nej. En post som någon har satt till On Hold står kvar som On Hold."
  - question: "Finns det en provperiod?"
    answer: "Kontakta CombineIT på info@combineit.se så kan vi ordna en provperiod."
---
# Job Queue Monitor: övervaka jobbkön i Business Central

Job Queue Monitor från CombineIT är ett tillägg till Microsoft Dynamics 365 Business Central som övervakar jobbkön. Det hittar jobbköposter som stannat med fel eller kör för länge, startar om dem och skickar mail. Det installeras och konfigureras i ditt eget Business Central.

## Varför övervaka jobbkön?

När en jobbköpost får fel fler gånger än **Maximum No. of Attempts** tillåter stannar den med status *Error*. Den körs inte igen förrän någon startar om den. Integrationer, bokföring och andra bakgrundsjobb står då stilla, ofta utan att någon märker det.

## Vad den gör

| Problem | Det här gör Job Queue Monitor |
|---|---|
| En jobbköpost stannar med fel | Sätter den till *Ready* igen, om **Set to Ready** är på för posten |
| Ett jobb kör längre än du tillåter | Behandlar det som ett fel och startar om det |
| Ingen vet att ett jobb har stannat | Skickar mail vid fel, en daglig sammanfattning eller båda |
| För få eller för många poster skapas, till exempel inga nya försäljningsorder | Larmar, se [Tabellövervakning](table-monitoring.md) |
| Du behöver se i efterhand vad som hände | Sparar varje händelse i [Background Monitor Log](background-monitor-log.md) |

## Så fungerar det

Job Queue Monitor är en egen jobbköpost, codeunit 12096570 *WCM Job Queue Monitor*. Som standard körs den var femte minut och kontrollerar de poster där du har slagit på **Monitor Active**. Allt körs i Business Central. Det finns ingen extern övervakningstjänst att sätta upp.

## Begränsningar

- Bara poster med **Monitor Active** övervakas.
- Poster som står *On Hold* startas inte.
- En omstart rättar inte orsaken till felet. Får samma jobb fel gång på gång behöver du läsa felmeddelandet och rätta orsaken.
- Monitorn kräver att jobbkön är igång. Stannar monitorns egen post startar du den för hand.

## Vanliga frågor

### Kan Business Central starta om en jobbköpost som stannat?

Business Central försöker igen så många gånger som **Maximum No. of Attempts** anger. Därefter står posten kvar i *Error* tills någon startar om den. Job Queue Monitor sätter den till *Ready* automatiskt när **Set to Ready** är på.

### Kan jag få ett mail när ett jobb i jobbkön får fel?

Ja. Slå på **E-mail on Error** i [Background Monitor Setup](background-monitor-setup.md) och ange mottagare. Du kan också få en daglig sammanfattning.

### Startar Job Queue Monitor jobb som står On Hold?

Nej. En post som någon har satt till *On Hold* står kvar som *On Hold*.

### Finns det en provperiod?

Kontakta CombineIT på [info@combineit.se](mailto:info@combineit.se) så kan vi ordna en provperiod.

## I det här avsnittet

- [Övervaka och starta om jobbköposter som stannat](how-to-configure.md)
- [Background Monitor Setup](background-monitor-setup.md)
- [Tabellövervakning](table-monitoring.md)
- [Background Monitor Log](background-monitor-log.md)
- [Jobbkön i Business Central körs inte](../../how-to/job-queue-monitor/job-queue-not-running.md)
