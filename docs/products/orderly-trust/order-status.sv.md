---
title: "Orderstatus i Business Central med egna regler"
description: "Ge försäljningsordrar i Business Central en status som följer ert eget orderflöde. Orderly Trust sätter den med regler på orderhuvudet och orderraderna."
summary: "Orderly Trust från CombineIT ger varje försäljningsorder i Business Central en status som följer ert eget orderflöde. Du skapar statusar och regler själv, med villkor på orderhuvudet och orderraderna. Statusen kan skickas till externa system, till exempel en e-handelsplattform."
lang: sv
translation_key: orderly-trust-order-status
product: orderly-trust
type: feature
keywords:
  - orderstatus business central
faq:
  - question: "Kan jag skapa egna orderstatusar i Business Central?"
    answer: "Ja, med Orderly Trust. Du skapar statusarna i WCM Order Statuses och bestämmer när var och en sätts med regler och villkor. Ingen utveckling behövs."
  - question: "Kan orderstatusen skickas till en webbshop?"
    answer: "Ja. Varje statusändring skapar en orderstatuspost i Business Central, och Web Connect kan skicka den till webbshoppen."
  - question: "Kan orderstatusen visa returer och återbetalningar?"
    answer: "Nej. Statusen hör till den öppna försäljningsordern. När ordern tas bort efter fakturering tas även dess statusposter bort."
last_reviewed: 2026-12-29
---
# Orderstatus i Business Central med egna regler

Orderly Trust från CombineIT ger varje försäljningsorder i Business Central en status som följer ert eget orderflöde. Du skapar statusar och regler själv, med villkor på orderhuvudet och orderraderna. Statusen kan skickas till externa system, till exempel en e-handelsplattform.

## När du använder det

Standardstatusen på en försäljningsorder visar till exempel om ordern är öppen eller släppt. Den visar inte om ordern plockas, är dellevererad eller väntar på en restorder. Med Orderly Trust definierar du de statusar ni behöver.

Ett exempel på ett orderflöde:

| Status | Betydelse |
|---|---|
| Behandlas | Ordern är släppt |
| Dellevererad med restorder | Något är levererat och resten levereras senare |
| Dellevererad utan restorder | Något är levererat och resten kommer inte att levereras |
| Levererad | Hela ordern är levererad |

## Så fungerar det

1. Varje status har en kod, beskrivningar på svenska och engelska och en stil.
2. Varje status har en regel, och varje regel har ett eller flera villkor på orderhuvudet eller orderraderna.
3. När alla villkor i en regel är uppfyllda får ordern statusen. Om flera regler uppfylls samtidigt avgör **Status Change Sorting** vilken status som vinner.
4. Varje statusändring sparas som en orderstatuspost.

## Sidor

| Sida | Syfte |
|---|---|
| **WCM Order Statuses** | Statusarna: kod, dokumenttyp, beskrivningar, stil och sortering. |
| **Order Status Rules** | En regel per status: trigger och om regeln är aktiv. |
| **Order Status Conditions** | Villkoren i varje regel. |

Följ guiden [Skapa eller ändra en orderstatus och dess villkor (på engelska)](../../how-to/orderly-trust/create-or-edit-order-status.md) för att ställa in dem.

## När statusen uppdateras

| Trigger | När villkoret kontrolleras | Används för |
|---|---|---|
| **On Modify** | När ordern ändras | Fält som lagras på ordern |
| **On Schedule** | När jobbkön kör codeunit **12096920 WCM Update Order Status** | Beräknade fält (FlowFields), till exempel en WMS-status, som ändras utan att ordern ändras |

## Skicka orderstatusen till en webbshop

[Web Connect](../web-connect/README.md) kan skicka statusen till ett externt system. Använd en [utgående synktrigger](../web-connect/general/outgoing-mapping/outgoing-sync-triggers.md) på tabellen **WCM Order Status Entry**, så att ett meddelande skickas varje gång en ny post skapas. En trigger på försäljningsordern räcker inte, eftersom själva ordern inte alltid ändras när statusen ändras.

Ett exempel finns i [Business Central till Norce Commerce: orderstatus](../web-connect/integrations/norce/flows/order-status.md).

> ⚠️ En status som skickas till ett externt system kan utlösa mejl till era kunder. Testa nya statusar och regler i en testmiljö först.

## Begränsningar

- Statusen hör till den öppna försäljningsordern. När ordern tas bort, till exempel efter fakturering, tas även dess statusposter bort.
- Returer och återbetalningar omfattas därför inte.

## Vanliga frågor

### Kan jag skapa egna orderstatusar i Business Central?

Ja, med Orderly Trust. Du skapar statusarna i WCM Order Statuses och bestämmer när var och en sätts med regler och villkor. Ingen utveckling behövs.

### Kan orderstatusen skickas till en webbshop?

Ja. Varje statusändring skapar en orderstatuspost i Business Central, och Web Connect kan skicka den till webbshoppen.

### Kan orderstatusen visa returer och återbetalningar?

Nej. Statusen hör till den öppna försäljningsordern. När ordern tas bort efter fakturering tas även dess statusposter bort.

## Relaterat

- [Orderly Trust för Business Central](README.md)
- [Rensa restordrar](backorders.md)
- [Skapa eller ändra en orderstatus och dess villkor (på engelska)](../../how-to/orderly-trust/create-or-edit-order-status.md)
