# Ochtendbriefing

Dagelijks overzicht dat elke ochtend om 8:00 als push-notificatie op de telefoon
binnenkomt, met een link naar de volledige pagina.

## Inhoud

1. **Het weer van vandaag** in Nederland — min/max temperatuur, neerslagkans, wind
   en zon, getekend als temperatuurverloop over ochtend, middag en avond.
2. **Vijf korte nieuwsberichten**, één per thema, in deze volgorde:
   economie · geopolitiek · politiek · wereldnieuws · landelijk nieuws.

## Hoe het draait

De briefing wordt niet door code in deze repo gegenereerd, maar door een Routine
(scheduled trigger) op claude.ai. Die start elke ochtend een verse sessie, haalt
nieuws en weer op via websearch, rendert de pagina met de `morning` skill en
stuurt daarna de push-notificatie.

Cron draait op UTC en kent geen zomer- en wintertijd, dus het zijn twee Routines
die elkaar afwisselen per maand. Ze starten om 7:55 lokale tijd, omdat het
opzoeken en opmaken ongeveer vier minuten kost — de notificatie komt dan rond
8:00 binnen.

| Routine | Cron (UTC) | Maanden | Lokaal |
|---|---|---|---|
| `trig_01Suh6DcBCSW6btd8yMFCVKK` — zomertijd | `55 5 * 4-10 *` | apr t/m okt | 7:55 CEST |
| `trig_01WnaE7SuNRv31DVeRVbNmu8` — wintertijd | `55 6 * 11,12,1,2,3 *` | nov t/m mrt | 7:55 CET |

Beide sturen een push-notificatie.

**Let op:** de omschakeling valt op de laatste zondag van maart en oktober, maar
cron kan alleen op hele maanden schakelen. In de laatste dagen van maart komt de
briefing daardoor een uur te laat, en in de laatste dagen van oktober een uur te
vroeg. Dat is met de hand recht te zetten door de maandvelden in die week om te
wisselen.

`brief-voorbeeld.html` is de briefing van 26 augustus 2026, bewaard als
referentie voor de opmaak.
