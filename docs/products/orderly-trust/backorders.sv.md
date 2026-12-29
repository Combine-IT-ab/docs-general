---
title: "Rensa restordrar i Business Central"
description: "Rensa restordrar i Business Central med Orderly Trust. Dellevererade ordrar justeras till levererat antal och de annullerade orderraderna sparas."
summary: "Orderly Trust från CombineIT rensar restordrar i Business Central. Försäljningsordrar med leveranssättet Delvis ingen restorder justeras till det antal som har levererats, och raderna som inte kunde levereras sparas som annullerade orderrader. Ordrar som inte ska levereras alls markeras för annullering och raderas av en egen rapport."
lang: sv
translation_key: orderly-trust-backorders
product: orderly-trust
type: feature
keywords:
  - rensa restordrar business central
  - restorder business central
faq:
  - question: "Hur rensar jag restordrar i Business Central?"
    answer: "Med Orderly Trust sätter du leveranssättet Delvis ingen restorder på försäljningsordern och kör rapporten Rensa restorder. När ordern är dellevererad och fakturerad ändrar rapporten antalet på varje rad till levererat antal, så att ingen restorder finns kvar."
  - question: "Vad händer med en order där inget kan levereras?"
    answer: "Om ordern uppfyller villkoret i Orderly Trust Setup sätter rapporten Rensa restorder fältet Mark for Cancel. En egen rapport i Orderly Trust raderar sedan ordern."
  - question: "Kan webbshoppen få veta vilka rader som annullerats?"
    answer: "Ja. Raderna som inte kunde levereras sparas i en tabell för annullerade orderrader, och Web Connect kan skicka dem till e-handelsplattformen."
last_reviewed: 2026-12-29
---
# Rensa restordrar i Business Central

Orderly Trust från CombineIT rensar restordrar i Business Central. Försäljningsordrar med leveranssättet **Delvis ingen restorder** justeras till det antal som har levererats, och raderna som inte kunde levereras sparas som annullerade orderrader. Ordrar som inte ska levereras alls markeras för annullering och raderas av en egen rapport.

## När du använder det

I Business Central som standard har en försäljningsorder leveranssättet delvis eller fullständig. Med delvis ligger det som inte levererades kvar på ordern som en restorder tills någon hanterar den.

Orderly Trust lägger till ett tredje alternativ, **Delvis ingen restorder** (på engelska Partial no Backorder): leverera det som finns och behåll inte resten. Det passar när ni inte levererar restordrar, till exempel för ordrar från webbshoppen.

## Vad som hanteras

| Situation | Vad Orderly Trust gör | Hur ordern tas bort |
|---|---|---|
| Ordern är dellevererad | Ändrar antalet på raderna till levererat antal | Standardrapporten **Ta bort fakturerade förs.order** (299) |
| Inget på ordern ska levereras | Markerar ordern för annullering | Rapporten i Orderly Trust som tar bort försäljningsordrar |

Restorderhanteringen stöder även överföringsordrar. Om en försäljningsorder har skapats genom ett koncerninternt flöde från ett annat bolags inköpsorder uppdateras även inköpsordern med de nya antalen.

## Fält, inställningar och rapporter

| Namn | Typ | Syfte |
|---|---|---|
| **Leveranssätt** = **Delvis ingen restorder** | Fält på försäljningsordern | Krävs för att ordern ska hanteras när restordrar rensas. |
| **WCM Mark for Cancel** | Fält på försäljningsordern | Visar att hela ordern är annullerad. Sätts av rapporten **Rensa restorder**. |
| Tabellvy för automatisk annullering av förs.order | Inställning i **Orderly Trust Setup** | Villkoret som avgör vilka ordrar som inte kommer att levereras alls. Det bygger vanligtvis på en extern WMS-status. |
| **Rensa restorder** (WCM Clear Back Order, 12096900) | Rapport | Justerar dellevererade ordrar och markerar ordrar för annullering. |
| Ta bort förs.order | Rapport i Orderly Trust | Raderar ordrar som är markerade för annullering. |
| Annullerade orderrader | Tabell i Orderly Trust | Innehåller de orderrader som inte kunde levereras. |

## Dellevererad order

1. Ordern är släppt, har leveranssättet **Delvis ingen restorder** och är delvis levererad och fakturerad.
2. Rapporten **Rensa restorder** ändrar antalet på varje rad till levererat antal. Det ursprungliga antalet sparas på raden som initialt antal.
3. De justerade raderna sparas som annullerade orderrader. En integration kan skicka dem till e-handelsplattformen.
4. Ordern är nu fullständigt levererad. Standardrapporten **Ta bort fakturerade förs.order** (299) tar bort den.

## Order som inte ska levereras alls

1. Ordern uppfyller villkoret för automatisk annullering i **Orderly Trust Setup**.
2. Rapporten **Rensa restorder** sätter **WCM Mark for Cancel** på ordern.
3. En integration kan läsa markeringen och meddela e-handelsplattformen att ordern är annullerad.
4. Rapporten i Orderly Trust för att ta bort försäljningsordrar raderar ordern. En egen rapport behövs eftersom ordern aldrig faktureras, och standardrapporten därför aldrig tar bort den.

> ⚠️ Sätt filtren på rapporten som tar bort försäljningsordrar med omsorg. Använd samma filter som villkoret i Orderly Trust Setup, tillsammans med **WCM Mark for Cancel** = Ja. Annars kan ordrar som ska vara kvar raderas.

> ⚠️ Om en integration skickar annulleringen till ett annat system: schemalägg raderingen så att integrationen hinner köras först.

## Ordrar i två bolag med Easy Connect

När [Easy Connect](../easy-connect/README.md) synkar försäljningsordern mellan ett säljande bolag och ett centralt bolag behöver ordern rensas i båda.

- **Dellevererad order:** stegen är desamma som ovan och görs i båda bolagen.
- **Order som inte ska levereras alls:** villkoret uppfylls i det centrala bolaget, och Easy Connect synkar **WCM Mark for Cancel** till det säljande bolaget. Rapporten som tar bort försäljningsordrar körs i båda bolagen.

Informationen till e-handelsplattformen kan skickas från något av bolagen.

## Vanliga frågor

### Hur rensar jag restordrar i Business Central?

Med Orderly Trust sätter du leveranssättet Delvis ingen restorder på försäljningsordern och kör rapporten Rensa restorder. När ordern är dellevererad och fakturerad ändrar rapporten antalet på varje rad till levererat antal, så att ingen restorder finns kvar.

### Vad händer med en order där inget kan levereras?

Om ordern uppfyller villkoret i Orderly Trust Setup sätter rapporten Rensa restorder fältet Mark for Cancel. En egen rapport i Orderly Trust raderar sedan ordern.

### Kan webbshoppen få veta vilka rader som annullerats?

Ja. Raderna som inte kunde levereras sparas i en tabell för annullerade orderrader, och [Web Connect](../web-connect/README.md) kan skicka dem till e-handelsplattformen.

## Relaterat

- [Orderly Trust för Business Central](README.md)
- [Orderstatus](order-status.md)
- [Easy Connect Sync Data Fields (på engelska)](../easy-connect/sync-data-fields.md)
