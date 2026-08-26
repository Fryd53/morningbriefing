# Ochtendbriefing

Dagelijks overzicht dat elke ochtend om 8:00 als push-notificatie op de telefoon
binnenkomt, met een link naar de volledige pagina.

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
| `trig_01H6u2gpykGMbT6eX6SNrWwS` — zomertijd | `55 5 * 4-10 *` | apr t/m okt | 7:55 CEST |
| `trig_01Bm4Ybzt7PiEy9wtTKH3iHd` — wintertijd | `55 6 * 11,12,1,2,3 *` | nov t/m mrt | 7:55 CET |

Beide sturen een push-notificatie én een e-mail.

**Let op:** de omschakeling valt op de laatste zondag van maart en oktober, maar
cron kan alleen op hele maanden schakelen. In de laatste dagen van maart komt de
briefing daardoor een uur te laat, en in de laatste dagen van oktober een uur te
vroeg. Dat is met de hand recht te zetten door de maandvelden in die week om te
wisselen.

`brief-voorbeeld.html` is de briefing van 26 augustus 2026, bewaard als
referentie voor de opmaak. Die dateert van vóór het feitje van de dag, dus die
sectie ontbreekt er nog in.

## Uitgezette Routine

`trig_01Tef4sCdDjHCN9CcsfKuWQt` ("Morning news brief", dagelijks 9:00) is de
voorganger van deze briefing: drie categorieën, geen weer, publiceerde naar een
vaste pagina. Die staat uitgezet — niet verwijderd, dus weer aan te zetten.

## Bezorging

De briefing gaat langs drie wegen de deur uit:

1. **E-mail** — `notifications: {email: true}` op de trigger. De sessie sluit haar
   antwoord af met de volledige briefing in platte tekst, zodat de inhoud in de
   samenvatting terechtkomt en niet alleen achter een link zit.
2. **Push** — `notifications: {push: true}` op de trigger, server-side.
3. **De sessie zelf** — de laatste stap van de prompt roept `PushNotification` aan.

Weg 3 stond eerst als "stuur een push-notificatie" in de prompt, wat een sessie
ook als beschrijvende zin kan lezen in plaats van als tool-aanroep. Nu staat de
toolnaam er letterlijk.

De push zelf bevat geen inhoud meer, alleen een aankondiging plus de
artifact-link ("Je ochtendbriefing van vandaag staat klaar." + url) — weer en
kop stonden er eerst in, maar zolang onduidelijk is óf de melding aankomt heeft
het geen zin om de inhoud daar te herhalen. De volledige inhoud staat op de
pagina zelf en in de e-mail.

E-mail is toegevoegd nadat meerdere pushtests niets afleverden. Later bleek dat
niet aan het toestel te liggen: een andere Routine (AH Bonus) leverde tijdens
haar echte geplande run wél gewoon een push af op hetzelfde toestel. Het
onderscheid zat in hoe de run tot stand kwam, niet in het account:

- **Handmatig afgevuurde testruns** van deze briefing (`fire_trigger`, drie keer
  gedaan tijdens het opzetten) leverden geen push en geen routine-e-mail af.
- **Een echte geplande run** (de AH Bonus-routine, op haar cron-tijdstip) leverde
  wél een push af.
- **Een e-mail rechtstreeks vanuit een sessie** (buiten het routine-notificatie-
  systeem om, via de Gmail-tool) kwam wél aan — bevestigd.

Werkhypothese: de server verstuurt de push/e-mail-melding waarschijnlijk alleen
bij een run die daadwerkelijk op het geplande tijdstip afgaat, niet bij een
handmatige testrun — anders zou elke test tijdens het opzetten al een melding
sturen. Alle drie de mislukte tests waren handmatig afgevuurd, dus ze zijn geen
bewijs dat er iets kapot is. Bevestiging volgt bij de eerste echte geplande run
op 7:55 uur.

Het notificatiekanaal is alleen bij het aanmaken van een trigger in te stellen —
`update_trigger` accepteert het niet. Daarom zijn de routines op een gegeven
moment opnieuw aangemaakt en hebben ze nieuwe id's.
