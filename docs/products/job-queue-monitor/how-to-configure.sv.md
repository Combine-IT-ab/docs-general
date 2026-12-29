---
title: "Övervaka och starta om jobbköposter som stannat i Business Central"
---
# Övervaka och starta om jobbköposter som stannat i Business Central

Med Job Queue Monitor från CombineIT startas en jobbköpost som stannat i Business Central om automatiskt, och du får ett mail om det. Du slår på monitorn en gång och väljer sedan vilka poster som ska övervakas.

## Innan du börjar

- Job Queue Monitor är installerad i miljön. Test och produktion sätts upp var för sig.
- Licensen är aktiv. Se **License** i **Background Monitor Setup**.
- E-post är uppsatt i Business Central, så att meddelanden kan skickas.
- Du är inloggad som en licensierad användare som får starta jobbköposter. Delegerade administratörer, till exempel hos en partner, kan skapa poster men inte köra dem.

## 1. Ställ in monitorn

1. Sök efter **Background Monitor Setup** och öppna sidan.
2. Fyll i **E-mail Receipient List**.
3. Slå på **E-mail on Error**, **Daily E-Mail Summary** eller båda. För sammanfattningen fyller du också i **Daily E-Mail Time**.
4. Ställ in **Job Queue Max Tries** och **Job Queue General Runtime Max (min)**. Alla fält beskrivs i [Background Monitor Setup](background-monitor-setup.md).
5. Välj **Send Test Mail** och kontrollera att mailet kommer fram.

## 2. Starta monitorn

1. Slå på **Enabled**.
2. Välj **Start/Update Job Queue Monitor Schedule**. Då skapas jobbköposten som kör monitorn, som standard var femte minut.

## 3. Välj vilka jobb som ska övervakas

1. Öppna **Job Queue Entries** och öppna posten.
2. Är posten igång väljer du **Set On Hold**. Annars går den inte att ändra.
3. Slå på **Monitor Active** i gruppen **Job Queue Monitor**.
4. Slå på **Set to Ready** om posten ska startas om automatiskt. Är den av får du bara mailet.
5. Välj **Set Status to Ready**.

> Slå inte på övervakning för monitorns egen post, codeunit 12096570 *WCM Job Queue Monitor*.

Använder du Web Connect bör du övervaka jobben för uppladdning, nedladdning och uppdatering samt logistik. Stannar de går ingen data i integrationerna.

## 4. Kontrollera att det fungerar

1. I **Job Queue Entries** är posten för codeunit 12096570 *Ready* eller *In Process*.
2. I **Background Monitor Setup** visar **Last Monitor Run** en tid inom de senaste minuterna.
3. När ett övervakat jobb får fel kommer en rad i [Background Monitor Log](background-monitor-log.md).

## Om monitorn har stannat

Det är ovanligt, men monitorn startar inte om sig själv. Är **Last Monitor Run** gammal gör du så här:

1. Öppna **Job Queue Entries** och leta upp posten för codeunit 12096570.
2. Står den i *Error* väljer du **Show Error** och läser meddelandet.
3. Välj **Set Status to Ready**. Saknas posten väljer du **Start/Update Job Queue Monitor Schedule** i **Background Monitor Setup**.

## Relaterat

- [Background Monitor Setup](background-monitor-setup.md)
- [Tabellövervakning](table-monitoring.md)
- [Background Monitor Log](background-monitor-log.md)
- [Jobbkön i Business Central körs inte](../../how-to/job-queue-monitor/job-queue-not-running.md)
