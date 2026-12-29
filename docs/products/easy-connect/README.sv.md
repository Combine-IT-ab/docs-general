---
title: "Business Central: automatisera koncerninterna flöden med Easy Connect"
description: "Easy Connect synkar order, returer, leveranser, internpriser och grunddata mellan bolag i samma koncern i Business Central. Se vad varje flöde omfattar."
summary: "Easy Connect från CombineIT är en app för Microsoft Dynamics 365 Business Central som automatiserar flöden mellan bolag i samma koncern. Den synkar försäljningsorder och returorder från det säljande bolaget till bolaget som levererar, skickar tillbaka leveranser, håller interna prislistor uppdaterade och delar ut grunddata som artiklar. Den installeras i ditt eget Business Central och konfigureras där."
lang: sv
translation_key: easy-connect-overview
product: easy-connect
type: product
appsource: "https://marketplace.microsoft.com/sv-se/product/dynamics-365-business-central/PUBID.martitab1633951001710%7CAID.easyconnect%7CPAPPID.d4c212b0-803b-407f-b70d-dd1d8526faea?tab=Overview"
keywords:
  - business central koncerninterna flöden
  - business central intercompany order
  - business central intercompany
  - business central synka artiklar mellan bolag
faq:
  - question: "Kan Business Central synka försäljningsorder mellan bolag automatiskt?"
    answer: "Ja, med Easy Connect. En försäljningsorder som skapas i det säljande bolaget kopieras av en jobbkö till lagerbolaget med samma ordernummer. När lagerbolaget bokför leveransen skickas den tillbaka till det säljande bolaget."
  - question: "Vad skiljer Easy Connect från det vanliga koncerninterna flödet i Business Central?"
    answer: "Standardflödet börjar med en inköpsorder som blir en försäljningsorder i det andra bolaget, och det förutsätter att dokumenten bokförs i rätt ordning och stämmer rad för rad. Easy Connect har samma ordernummer i båda bolagen och låter det säljande bolaget fakturera så snart leveransen är registrerad, utan matchning av raderna."
  - question: "Går det att underhålla artiklar och prislistor i ett bolag i Business Central och skicka dem till de andra?"
    answer: "Ja. Easy Connect skickar de tabeller och fält du väljer från ett bolag till de andra. Värden kan ersättas eller översättas på vägen, till exempel när bolagen använder olika koder."
  - question: "Hanterar Easy Connect returorder?"
    answer: "Ja. Returorder synkas från det säljande bolaget till lagerbolaget, och du kan ange vilka fält som är obligatoriska på returorder separat från försäljningsorder."
last_reviewed: 2026-12-29
---
# Business Central: automatisera koncerninterna flöden med Easy Connect

Easy Connect från CombineIT är en app för Microsoft Dynamics 365 Business Central som automatiserar flöden mellan bolag i samma koncern. Den synkar försäljningsorder och returorder från det säljande bolaget till bolaget som levererar, skickar tillbaka leveranser, håller interna prislistor uppdaterade och delar ut grunddata som artiklar. Den installeras i ditt eget Business Central och konfigureras där.

## I korthet

| | |
|---|---|
| **Produkt** | Easy Connect för Microsoft Dynamics 365 Business Central |
| **Används till** | Order, returer, leveranser, internpriser och grunddata mellan bolag i samma koncern |
| **Körs i** | Din egen Business Central-miljö, som en app. Jobbköer i Business Central kör synkningen. |
| **Konfigureras av** | Dig, i Business Central: vilka order, fält, tabeller och priser som synkas |
| **Business Central-utgåvor** | Essentials och Premium |
| **Finns på** | [Easy Connect på Microsoft AppSource](https://marketplace.microsoft.com/sv-se/product/dynamics-365-business-central/PUBID.martitab1633951001710%7CAID.easyconnect%7CPAPPID.d4c212b0-803b-407f-b70d-dd1d8526faea?tab=Overview) |

## Bolagens två roller

Samma två namn används på alla sidor om Easy Connect och i appen.

| Roll | Vad bolaget gör |
|---|---|
| **Subsidiary Company** | Det säljande bolaget (dotterbolaget). Här skapas försäljningsorder och returorder. |
| **Central Company** | Lagerbolaget (centralbolaget). Det levererar varorna åt dotterbolaget. |

Ett centralbolag kan leverera åt flera dotterbolag.

## Det här synkar Easy Connect

Easy Connect omfattar sex flöden.

| Flöde | Riktning | Vad som händer |
|---|---|---|
| **Försäljningsorder** | Dotterbolag → centralbolag | Ordern kopieras till centralbolaget med samma ordernummer. Ett filter avgör vilka order som är med. |
| **Returorder** | Dotterbolag → centralbolag | Returordern kopieras till centralbolaget på samma sätt. |
| **Leveranser och orderändringar** | Centralbolag → dotterbolag | Den bokförda leveransen skickas tillbaka. Fält du väljer, till exempel spårningsnumret, kan också skickas tillbaka. |
| **Inköpsfakturor och kreditnotor** | Centralbolag → dotterbolag | Inköpsfakturor och inköpskreditnotor från centralbolaget kan bokföras automatiskt i dotterbolaget. |
| **Internpriser** | Centralbolag → dotterbolag | Interna prislistor skapas och uppdateras av ett jobb, utifrån en prislista eller kundprisgrupp i centralbolaget. |
| **Grunddata** | Centralbolag → dotterbolag | Artiklar, prislistor och andra tabeller du väljer skickas till dotterbolagen. Se [grunddata](master-data-handling.md). |

## Vem appen passar för

Easy Connect passar koncerner som har flera bolag i Business Central och där:

- ett bolag säljer och ett annat har lagret och levererar
- flera säljande bolag delar samma lagerbolag
- artiklar och priser underhålls i ett bolag och används i alla
- fakturan mellan bolagen ofta kommer innan leveransen är bokförd

## Så går en order genom flödet

```mermaid
graph LR
    A["🛒 Dotterbolag<br/>(säljer)"]
    B["⚙️ Easy Connect"]
    C["📦 Centralbolag<br/>(levererar)"]

    A -->|"Försäljningsorder"| B
    B -->|"Samma ordernummer"| C
    C -->|"Bokförd leverans"| B
    B -->|"Leverans och spårningsnummer"| A
```

1. En försäljningsorder skapas i dotterbolaget.
2. Easy Connect kopierar ordern till centralbolaget. Ordernumret är detsamma, och kund, lagerställe och priser sätts enligt din konfiguration.
3. Centralbolaget bokför leveransen.
4. Easy Connect skickar tillbaka leveransen till dotterbolaget.
5. Dotterbolaget fakturerar kunden så snart leveransen är registrerad.

## Skillnaden mot standardflödet

| | Standardflödet i Business Central | Easy Connect |
|---|---|---|
| **Börjar med** | En inköpsorder som blir en försäljningsorder i det andra bolaget | Försäljningsordern i det säljande bolaget |
| **Ordernummer** | Varje bolag har sitt eget | Samma i båda bolagen |
| **Ordningsföljd** | Leveransen bokförs före fakturan | Fakturan kan komma före leveransen |
| **Matchning** | Dokumenten matchas rad för rad | Ingen matchning rad för rad |

## Konfigurera själv i Business Central

| Det här kan du ändra | Var | Exempel |
|---|---|---|
| Vilka order som synkas | [Setup](setup.md) | Bara order från ett visst lagerställe |
| När en order inte längre får ändras | [Setup](setup.md) | Blockera uppdateringar när plockningen har börjat |
| Vilka fält som kopieras, och åt vilket håll | [Sync Data Fields](sync-data-fields.md) | Skicka tillbaka spårningsnumret till dotterbolaget |
| Vilken grunddata som skickas | [Master Data Handling](master-data-handling.md) | Artiklar till alla bolag, en prislista till ett bolag |
| Hur ofta det körs | [Job Queues](job-queues.md) | Order med några minuters mellanrum, priser en gång om dagen |

## Begränsningar

- **Grunddata går åt ett håll.** Den skickas från ett bolag till de andra och aldrig tillbaka.
- **Bara fälten du mappar synkas.** Ett fält som inte är uppsatt ignoreras.
- **Jobbköerna måste köras i båda bolagen.** Stannar jobbet i det ena synkas inga order.
- **Bolag i olika miljöer kräver mer uppsättning.** De kan kopplas ihop, men inte bara med stegen på de här sidorna. [Kontakta CombineIT](https://www.combineit.se/contact/) först.

## Kom igång

1. [Sätt upp bolagen](setup.md) och bestäm vilka order som synkas.
2. [Mappa fälten](sync-data-fields.md) för försäljningsorder och returorder.
3. [Välj bolaget som äger grunddatan](master-data-companies.md) och [tabellerna som skickas](master-data-handling.md), om du använder grunddata.
4. [Starta jobbköerna](job-queues.md) i båda bolagen.
5. Testa med en order och följ den i [synkloggen](sync-log-entries.md).

## Vanliga frågor

### Kan Business Central synka försäljningsorder mellan bolag automatiskt?

Ja, med Easy Connect. En försäljningsorder som skapas i det säljande bolaget kopieras av en jobbkö till lagerbolaget med samma ordernummer. När lagerbolaget bokför leveransen skickas den tillbaka till det säljande bolaget.

### Vad skiljer Easy Connect från det vanliga koncerninterna flödet i Business Central?

Standardflödet börjar med en inköpsorder som blir en försäljningsorder i det andra bolaget, och det förutsätter att dokumenten bokförs i rätt ordning och stämmer rad för rad. Easy Connect har samma ordernummer i båda bolagen och låter det säljande bolaget fakturera så snart leveransen är registrerad, utan matchning av raderna.

### Går det att underhålla artiklar och prislistor i ett bolag i Business Central och skicka dem till de andra?

Ja. Easy Connect skickar de tabeller och fält du väljer från ett bolag till de andra. Värden kan ersättas eller översättas på vägen, till exempel när bolagen använder olika koder.

### Hanterar Easy Connect returorder?

Ja. Returorder synkas från det säljande bolaget till lagerbolaget, och du kan ange vilka fält som är obligatoriska på returorder separat från försäljningsorder.

## Relaterat

- [Setup](setup.md) · [Sync Data Fields](sync-data-fields.md) · [Sync Log Entries](sync-log-entries.md) · [Job Queues](job-queues.md)
- [Master Data Handling](master-data-handling.md) · [Master Data Companies](master-data-companies.md) · [Master Data Change Log](master-data-change-log.md)
- [Order synkas inte automatiskt](../../how-to/easy-connect/orders-not-handled-automatically.md)
