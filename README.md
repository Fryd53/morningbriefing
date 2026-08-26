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

| | |
|---|---|
| Trigger-ID | `trig_01Suh6DcBCSW6btd8yMFCVKK` |
| Naam | Ochtendbriefing 08:00 |
| Cron | `0 6 * * *` (UTC) |
| Notificatie | push |

Cron draait op UTC, dus `06:00 UTC` is 8:00 in de zomertijd. In de wintertijd
komt de briefing daardoor om 7:00 binnen; zet de cron dan op `0 7 * * *`.

`brief-voorbeeld.html` is de briefing van 26 augustus 2026, bewaard als
referentie voor de opmaak.
