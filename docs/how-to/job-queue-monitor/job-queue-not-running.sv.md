---
title: "Jobbkön i Business Central körs inte: orsaker och omstart"
faq:
  - question: "Varför körs inte min jobbköpost i Business Central?"
    answer: "Oftast för att den har status Error eller On Hold. En post i Error körs inte igen förrän den startas om, och en post som står On Hold väntar tills någon väljer Set Status to Ready."
  - question: "Hur startar jag om en jobbköpost som stannat?"
    answer: "Öppna Job Queue Entries, välj Show Error och rätta orsaken. Välj sedan Set Status to Ready."
---
# Jobbkön i Business Central körs inte: orsaker och omstart

En jobbköpost i Business Central som inte körs har oftast status *Error* eller *On Hold*. En post i *Error* körs inte igen förrän den startas om. Kontrollera statusen först, rätta orsaken och välj sedan **Set Status to Ready**.

## 1. Kontrollera statusen

Öppna **Job Queue Entries** och leta upp posten.

| Status | Betydelse | Gör så här |
|---|---|---|
| *Error* | Jobbet fick fel och har stannat | Gå till steg 2. |
| *On Hold* | Nya poster börjar som *On Hold*, och en användare kan också ha stoppat posten | Ta reda på om den stoppades med flit. Om inte väljer du **Set Status to Ready**. |
| *On Hold Due to Inactivity* | Används mest för poster som synkar med en annan app, till exempel Dataverse | Välj **Set Status to Ready**. |
| *Waiting* | En annan post med samma jobbkökategori körs | Vänta. Tar det lång tid kontrollerar du posten som körs. |
| *In Process* | Jobbet körs nu | Vänta. Kör det mycket längre än normalt går du till steg 4. |
| *Ready* | Posten väntar på nästa starttid | Gå till steg 3. |

## 2. Läs felet och starta om posten

1. Välj **Show Error** på posten, eller **Log Entries** för att se tidigare körningar.
2. Rätta det som meddelandet beskriver.
3. Välj **Set Status to Ready**.

Får posten fel igen direkt finns orsaken kvar.

## 3. Statusen är Ready, men jobbet startar inte

- **Starttid:** kontrollera **Earliest Start Date/Time**. Posten startar inte före den tiden. Den kan också starta senare om det finns många schemalagda uppgifter i miljön.
- **Användare:** en delegerad administratör, till exempel hos en partner, kan skapa en post men inte köra den. Låt en licensierad användare välja **Set Status to Ready**.
- **Kopierad miljö:** när en miljö kopieras stannar alla schemalagda uppgifter i kopian. Starta om de poster du behöver där.

## 4. Jobbet är In Process länge

Det kan arbeta med mycket data, eller ha fastnat. Är det ett jobb i Web Connect visar [Web Connect Background Log Entries](../../products/web-connect/general/background-log-entries.md) vilket steg det är i och om det fortfarande rör sig.

## Så undviker du att det händer igen

**Inställningar i Business Central**

- **Maximum No. of Attempts** och **Rerun Delay (sec.)** på posten låter Business Central försöka igen efter ett tillfälligt fel. När försöken är slut står posten kvar i *Error*.
- Guiden **Set Up Job Queue Notifications** ger ett meddelande i Business Central eller startar ett flöde i Power Automate när en post får fel.

**Automatisk omstart med Job Queue Monitor**

[Job Queue Monitor](../../products/job-queue-monitor/README.md) från CombineIT sätter poster som stannat till *Ready* igen, startar om jobb som kör för länge och skickar mail. Se [hur du sätter upp den](../../products/job-queue-monitor/how-to-configure.md).

## Relaterat

- [Integrationer eller automatik körs inte](../web-connect/integration-not-running.md)
- [401 Unauthorized efter att en jobbkö stannat](../web-connect/unauthorized-after-job-queue-stopped.md)
- [Microsoft: Use job queues to schedule tasks](https://learn.microsoft.com/en-us/dynamics365/business-central/admin-job-queues-schedule-tasks)
