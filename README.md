# Ochtendbriefing

Dagelijks overzicht dat elke ochtend om 8:00 als push-notificatie op de telefoon
binnenkomt, met een link naar de volledige pagina. De pagina zelf krijgt als
`<title>` "Ochtendbriefing" plus de datum van die dag, zodat losse briefings in
een lijst uit elkaar te houden zijn.

## Inhoud

1. **Het weer van vandaag** in Nederland — min/max temperatuur, neerslagkans, wind
   en zon, getekend als temperatuurverloop over ochtend, middag en avond.
2. **Vijf korte nieuwsberichten**, één per thema, in deze volgorde:
   economie · geopolitiek · politiek · wereldnieuws · landelijk nieuws.
3. **Een feitje van de dag**, onderaan de pagina.

Het feitje rouleert over vijf vakgebieden. Een verse sessie weet niet welk thema
gisteren aan de beurt was, dus het thema volgt uit de datum in plaats van uit
geheugen — het dagnummer in het jaar modulo 5:

| Rest | Thema |
|---|---|
| 0 | economie |
| 1 | geschiedenis |
| 2 | geopolitiek |
| 3 | aardrijkskunde |
| 4 | politiek |

Een gewoon jaar telt 365 dagen, precies deelbaar door 5, dus de rotatie loopt
zonder onderbreking door over de jaarwisseling. Alleen na een schrikkeljaar komt
hetzelfde thema twee ochtenden achter elkaar terug (31 december is dan dag 366,
en 1 januari weer dag 1 — allebei rest 1). Dat gebeurt eens in de vier jaar.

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
| `trig_01E82b6Lez3xhBSHmtckxN53` — zomertijd | `55 5 * 4-10 *` | apr t/m okt | 7:55 CEST |
| `trig_01Lu5ewsSswcsz5VbHGSBBbM` — wintertijd | `55 6 * 11,12,1,2,3 *` | nov t/m mrt | 7:55 CET |

Beide sturen alleen een push-notificatie, geen e-mail meer (zie Bezorging
hieronder).

**Let op:** de omschakeling valt op de laatste zondag van maart en oktober, maar
cron kan alleen op hele maanden schakelen. In de laatste dagen van maart komt de
briefing daardoor een uur te laat, en in de laatste dagen van oktober een uur te
vroeg. Dat is met de hand recht te zetten door de maandvelden in die week om te
wisselen.

`brief-voorbeeld.html` is de briefing van 26 augustus 2026, bewaard als
referentie voor de opmaak. Die dateert van vóór het feitje van de dag, dus die
sectie ontbreekt er nog in.

## Andere routines in deze repo

- [Stagemonitor Q1 2027](STAGEMONITOR.md) — driedaags overzicht van
  financieel-economische meewerkstages, `trig_01Tg5kLWCUnkmeLoyxFgpsvM`.

## Uitgezette Routine

`trig_01Tef4sCdDjHCN9CcsfKuWQt` ("Morning news brief", dagelijks 9:00) is de
voorganger van deze briefing: drie categorieën, geen weer, publiceerde naar een
vaste pagina. Die staat uitgezet — niet verwijderd, dus weer aan te zetten.

## Bezorging

De briefing gaat langs twee wegen de deur uit:

1. **Push, server-side** — `notifications: {push: true}` op de trigger.
2. **Push vanuit de sessie zelf** — de laatste stap van de prompt roept
   `PushNotification` aan. Stond eerst als "stuur een push-notificatie" in de
   prompt, wat een sessie ook als beschrijvende zin kan lezen in plaats van als
   tool-aanroep; nu staat de toolnaam er letterlijk.

De push bevat geen inhoud, alleen een aankondiging plus de artifact-link ("Je
ochtendbriefing van vandaag staat klaar." + url). De volledige inhoud staat op
de pagina zelf.

**Geen e-mail meer.** Tijdens het opzetten leverden drie handmatig afgevuurde
testruns (`fire_trigger`) geen push af, terwijl een andere Routine (AH Bonus)
op haar échte geplande tijdstip wél een push afleverde op hetzelfde toestel. Dat
leidde tijdelijk tot de werkhypothese dat handmatige testruns geen melding
versturen, en tot e-mail als extra kanaal. Die hypothese is inmiddels ontkracht:
een vierde, eveneens handmatig afgevuurde testrun leverde alsnog gewoon een push
af — bevestigd door de gebruiker. De eerdere drie mislukkingen blijven dus
onverklaard (mogelijk tijdelijke haperingen), maar push blijkt op zichzelf
betrouwbaar genoeg, dus is e-mail als vangnet weer verwijderd.

Het notificatiekanaal is alleen bij het aanmaken van een trigger in te stellen —
`update_trigger` accepteert het niet. Daarom zijn de routines meermaals opnieuw
aangemaakt en hebben ze steeds nieuwe id's; de tabel hierboven heeft de actuele.
