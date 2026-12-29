---
title: "Background Monitor Setup: inställningar för omstart och mail vid fel i jobbkön"
---
# Background Monitor Setup: inställningar för omstart och mail vid fel i jobbkön

> **BC view name:** Background Monitor Setup

I Background Monitor Setup finns de allmänna inställningarna för Job Queue Monitor i Business Central: hur många gånger ett jobb startas om, hur länge ett jobb får köra och vem som får mail. Vilka jobb som övervakas ställer du in på varje jobbköpost.

Ska du sätta upp monitorn från början följer du [Övervaka och starta om jobbköposter som stannat](how-to-configure.md).

## General

Fältnamnen är skrivna så som de visas i Business Central.

| Fält | Beskrivning |
|---|---|
| **Enabled** | Slår på eller av monitorn. |
| **Job Queue Max Tries** | Högsta antal gånger ett jobb startas om. 0 betyder ingen gräns. |
| **Job Queue General Runtime Max (min)** | Hur många minuter ett jobb får köra innan det behandlas som ett fel och startas om. 0 stänger av kontrollen. |
| **E-mail Receipient List** | Mailadresserna som får meddelanden. Skilj flera adresser åt med `;` eller `,`. |
| **E-mail on Error** | Skickar mail när ett fel uppstår. Är den av skickas bara den dagliga sammanfattningen. |
| **E-mail Re Occurence (Minuts)** | Hur ofta mailet upprepas så länge felet finns kvar. Standard är 15 minuter. |
| **Daily E-Mail Summary** | Skickar en sammanfattning en gång om dagen. |
| **Daily E-Mail Time** | Klockslaget då sammanfattningen skickas. |

## General Table Monitor Entries

Regler som larmar när för få eller för många poster skapas i en tabell. Se [Tabellövervakning](table-monitoring.md).

## License

Visar licensmodellen och hur länge licensen gäller. Kontakta [info@combineit.se](mailto:info@combineit.se) för en licens eller en provperiod.

## Last Monitor Run

**Last Monitor Run** längst ner på sidan visar när monitorn senast kördes. Som standard körs den var femte minut, så en äldre tid betyder att monitorn har stannat. Se [Om monitorn har stannat](how-to-configure.md#if-the-monitor-has-stopped).

## Funktioner

| Funktion | Beskrivning |
|---|---|
| **Send Test Mail** | Skickar ett testmail, så att du kan kontrollera att meddelanden kommer fram. |
| **Start/Update Job Queue Monitor Schedule** | Skapar eller uppdaterar jobbköposten som kör monitorn. |
| **Run Monitor Entries** | Kör reglerna för tabellövervakning. |

## Inställningar på varje jobbköpost

Öppna posten i **Job Queue Entries**. Inställningarna finns i gruppen **Job Queue Monitor**.

| Fält | Beskrivning |
|---|---|
| **Monitor Active** | Posten övervakas. |
| **Monitor Max Runtime (min)** | Längsta körtid i minuter för den här posten. Är den 0 gäller **Job Queue General Runtime Max (min)**. |
| **E-mail Receipient List** | Mailadresser för den här posten. De ersätter den allmänna listan i **Background Monitor Setup**. |
| **Set to Ready** | En post som stannat med fel sätts till *Ready* automatiskt. Är den av får du bara mailet. |

## Relaterat

- [Övervaka och starta om jobbköposter som stannat](how-to-configure.md)
- [Tabellövervakning](table-monitoring.md)
- [Background Monitor Log](background-monitor-log.md)
