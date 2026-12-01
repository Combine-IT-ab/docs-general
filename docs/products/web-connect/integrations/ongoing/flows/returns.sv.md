---
title: "Business Central och Ongoing WMS: returer"
description: "Web Connect skickar försäljningsreturorder från Business Central till Ongoing WMS, kopplade till originalordern, och bokför returinleveransen när varorna kommer in."
summary: "En kundretur registreras som en försäljningsreturorder i Business Central, kopierad från den bokförda leveransen eller fakturan. Web Connect skickar den till Ongoing WMS, antingen som en returorder kopplad till originalordern i Ongoing eller som en inleveransorder. När lagret har tagit emot varorna bokförs returinleveransen i Business Central, så att återbetalning, moms och lagersaldo följer den ursprungliga försäljningen."
lang: sv
translation_key: integration-ongoing-returns
product: web-connect
type: integration-flow
system: "Ongoing WMS"
system_category: "warehouse (WMS)"
keywords:
  - business central ongoing returns
  - ongoing wms return order business central
faq:
  - question: "Ska returer skickas som returorder eller som inleveransorder i Ongoing?"
    answer: "Båda är CombineIT:s standard. Inleveransorder är förvalet och fungerar oavsett var originalordern skickades från. Returorder är standard när ni vill ha riktiga returer i Ongoing, kopplade till originalordern och dess rader. Ongoing tar bara emot en returorder när originalordern skickades från Ongoing. Skickas en del order från ett annat lager eller som direktleverans, skicka returerna som inleveransorder i stället."
last_reviewed: 2026-12-01
---

# Business Central och Ongoing WMS: returer

En kundretur registreras som en försäljningsreturorder i Business Central, kopierad från den bokförda leveransen eller fakturan. Web Connect skickar den till Ongoing WMS, antingen som en returorder kopplad till originalordern i Ongoing eller som en inleveransorder. När lagret har tagit emot varorna bokförs returinleveransen i Business Central, så att återbetalning, moms och lagersaldo följer den ursprungliga försäljningen.

| | |
|---|---|
| **Riktning** | Business Central → Ongoing WMS, och tillbaka |
| **Startas av** | Försäljningsreturordern släpps i Business Central. Inleveransen kommer tillbaka med en webhook från Ongoing |
| **Resultat** | En returorder eller inleveransorder i Ongoing, och en bokförd returinleverans i Business Central |
| **Del av** | [Business Central och Ongoing WMS: integration](../overview.md) |

## Steg för steg

1. Kundtjänst skapar en försäljningsreturorder från den bokförda leveransen eller fakturan, med en returorsak på varje rad (Business Central).
2. Returordern släpps och skickas till Ongoing (Web Connect).
   - **Som returorder:** skickas till `returnorders/` med Ongoing-id:t för originalordern och för varje ursprunglig orderrad.
   - **Som inleveransorder:** skickas på samma sätt som en inköpsorder.
3. Lagret tar emot varorna (Ongoing).
4. Ongoing rapporterar de mottagna antalen, på samma sätt som för en inköpsorder (Ongoing, Web Connect).
5. Returinleveransen bokförs om bokföring av returer är på i logistikinställningarna. Kreditnotan hanteras sedan i Business Central (Business Central).

**Returorder kräver den ursprungliga leveransen.** Originalordern måste ha gått till Ongoing genom integrationen, och leveransen måste ha kommit tillbaka och bokförts i Business Central. Ongoings order-id och rad-id sparas på den bokförda leveransen, och returordern hämtar dem därifrån. Varje returrad matchas mot raden den kopierades från på samma leverans, aldrig mot en rad på en annan order.

```mermaid
sequenceDiagram
    participant BC as 🔄 Business Central
    participant WC as ⚙️ Web Connect
    participant OG as 📦 Ongoing WMS

    BC-->>WC: Försäljningsreturorder släppt
    alt Originalordern skickades från Ongoing
        WC->>OG: Returorder kopplad till originalordern
    else Annars
        WC->>OG: Inleveransorder
    end
    OG-->>WC: Webhook: mottagen
    WC->>OG: GET status och antal
    OG-->>WC: Mottagna antal
    WC->>BC: Bokför returinleverans
```

## Mappning av data

Returorder i Ongoing:

| Fält i Ongoing | Källa i Business Central | Kommentar |
|---|---|---|
| `returnOrderNumber` | Returorderns nummer | |
| `customerOrder.orderId` | Ongoings order-id för originalordern | Hämtas från originalorderns bokförda leverans |
| `returnOrderLines.returnOrderRowNumber` | Radnummer | |
| `returnOrderLines.customerOrderLine.orderLineId` | Ongoings rad-id för den ursprungliga orderraden | Hämtas från motsvarande rad på samma leverans |
| `returnOrderLines.toBeReturnedNumberOfItems` | Antal | |
| `returnOrderLines.returnCause` | Returorsak | Mappas med [orsakskoder för WMS-returer](../../../general/wms-return-reason-codes.md) |
| `tracking.waybill`, `tracking.trackingUrl` | Fraktsedelsnummer och spårningslänk för returen | |

Inleveransorder i Ongoing: samma fält som för en [inköpsorder](purchase-order.md), med returorsakskoden från returraden på varje rad.

## Objekt i Web Connect

| Objekt | Roll |
|---|---|
| `ONGOING-RETURNORDER` | Skickar returen som en returorder kopplad till originalordern. Det är standard när returer ska vara returorder i Ongoing |
| `ONGOING-CUSTOMERORDER` | Hämtar Ongoings order-id från originalorderns bokförda leverans |
| `ONGOING-RETURNORDERLINES`, `ONGOING-CUSTOMERORDERLINE`, `ONGOING-RETURNCAUSE` | Returrader, ursprunglig orderrad och returorsak |
| `ONGOING-TRACKING1` | Fraktsedel och spårningslänk för returen |
| `ONGOING-PURCHASEORDER` | Skickar returen som en inleveransorder. Det är CombineIT:s standard och används när inget returobjekt är valt i logistikinställningarna |
| `ONGOING-INSTATUSCHANGE`, `ONGOING-INSTATUS` | Tar emot och hämtar statusen för de mottagna varorna |

## Felhantering

| Situation | Vad som händer | Gör så här |
|---|---|---|
| En returorder hänvisar till en order som inte skickades från Ongoing | Ongoing avvisar den | Skicka returer som inleveransorder, eller hantera den returen utanför integrationen |
| Returordern kopierades inte från en bokförd leverans eller faktura | Kopplingen till originalordern i Ongoing saknas | Skapa returordern med Copy Document från det bokförda dokumentet |
| Den ursprungliga leveransen kom aldrig tillbaka genom integrationen, så inget order-id från Ongoing finns sparat | Returordern skickas utan `customerOrder` och Ongoing svarar `Unknown error` | Kontrollera att originalordern gick till Ongoing och att leveransen bokfördes av integrationen. Skicka annars returen som inleveransorder |
| En returrad saknar motsvarande rad på den ursprungliga leveransen i Ongoing, till exempel frakt eller en annan tjänsterad | Ongoing avvisar raden med `OrderRowNotFound` | Ta bort raden från returordern. Bara artikelrader returneras genom Ongoing |

## Vanliga frågor

### Ska returer skickas som returorder eller som inleveransorder i Ongoing?

Båda är CombineIT:s standard. Inleveransorder är förvalet och fungerar oavsett var originalordern skickades från. Returorder är standard när ni vill ha riktiga returer i Ongoing, kopplade till originalordern och dess rader. Ongoing tar bara emot en returorder när originalordern skickades från Ongoing. Skickas en del order från ett annat lager eller som direktleverans, skicka returerna som inleveransorder i stället.

## Relaterat

- [Business Central och Ongoing WMS: integration](../overview.md)
- [Inleveranser](receipt.md) · [Leveranser](shipment.md) · [Inköpsorder](purchase-order.md)
- [Orsakskoder för WMS-returer](../../../general/wms-return-reason-codes.md)
