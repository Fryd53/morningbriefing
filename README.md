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
| `trig_01Suh6DcBCSW6btd8yMFCVKK` — zomertijd | `55 5 * 4-10 *` | apr t/m okt | 7:55 CEST |
| `trig_01WnaE7SuNRv31DVeRVbNmu8` — wintertijd | `55 6 * 11,12,1,2,3 *` | nov t/m mrt | 7:55 CET |

Beide sturen een push-notificatie.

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

---

# AH Bonus-overzicht

Wekelijks overzicht van de beste Bonus-aanbiedingen van Albert Heijn, elke
maandagochtend rond 8:20 als push-notificatie, met een link naar de volledige
pagina. De bonusweek van AH loopt van maandag tot en met zondag, dus maandag is
de eerste dag van de nieuwe folder.

## De winkel

Het overzicht is toegespitst op **AH Damstraat 37 in Utrecht** (winkelnummer
1320, `ah.nl/winkels/nederland/utrecht/damstraat-37/1320`), open ma t/m za
08:00–22:00 en zo 10:00–21:00. Let op: de Damstraat waar deze AH aan ligt is de
Utrechtse, niet de Amsterdamse — op Damstraat 37 in Amsterdam zit geen Albert
Heijn.

Dit is een stadswinkel met een smaller assortiment dan een AH XL, dus krijgt
elke deal een beschikbaarheidslabel:

| Label | Betekenis |
|---|---|
| Ligt er | Regulier assortiment: vers, zuivel, brood, basiskruidenierswaren |
| Wisselend | Grote merkverpakkingen, specialistischer of seizoensgebonden |
| Waarschijnlijk niet | Voordeelshop en non-food, XL- en bulkverpakkingen, kratten, apparaten |

Deals die in deze winkel vrijwel zeker niet liggen komen apart onderaan te
staan, zodat duidelijk is dat ze bewust zijn afgevallen.

## Inhoud

Acht tot twaalf deals, sterkste bovenaan, gewogen op de werkelijke korting
(doorgerekend naar prijs per kilo, liter of stuk), of het een product is dat je
in een gewone week ook koopt, houdbaarheid, en of de prijs deze week uniek is.
Elke deal noemt zijn bron als link. Prijzen worden nooit geschat: wat niet in
een bron staat, gaat er niet in.

## Hoe het draait

Net als de ochtendbriefing draait dit niet op code in deze repo maar op een
Routine op claude.ai, die maandagochtend een verse sessie start. Zelfde
zomer-/wintertijdtruc, want cron draait op UTC.

| Routine | Cron (UTC) | Maanden | Lokaal |
|---|---|---|---|
| `trig_01Su4HcPXdyAfxequ7LEdh9W` — zomertijd | `20 6 * 4-10 1` | apr t/m okt | ma 8:20 CEST |
| `trig_01Wv8VsD6tuN3FjuRcMSYXxf` — wintertijd | `20 7 * 11,12,1,2,3 1` | nov t/m mrt | ma 8:20 CET |

Beide sturen een push-notificatie met de twee of drie sterkste deals. Dezelfde
kanttekening als bij de briefing geldt hier: in de laatste dagen van maart komt
het overzicht een uur te laat en in de laatste dagen van oktober een uur te
vroeg.

## Openstaand: ah.nl zit achter het egress-beleid

Het netwerkbeleid van de omgeving (`env_01JdQWL1HZu8jGowXscNbha1`) laat alleen
GitHub en de pakketregisters door. `www.ah.nl` en `api.ah.nl` geven 403 op
CONNECT, en dat geldt niet alleen voor de folder-sites (folderz.nl,
foldersnl.com, folderweek.nl, supermarktaanbiedingen.com, dealhunter4u.nl) —
ook grote nieuwssites (NOS, AD, RTL Nieuws, Trouw, Parool), pepper.com, en
zelfs AH's eigen subdomeinen (`static.ah.nl`, `images.ah.nl`) zijn geblokkeerd.
Dit is dus een breed "deny by default"-beleid, geen los mankement aan een paar
sites. `WebFetch` kan daardoor sowieso geen paginainhoud ophalen.

`WebSearch` gaat via een ander kanaal en werkt wel. Een paar brede
zoekopdrachten leveren echter bijna niets op — winst zit in veel specifieke,
per-categorie en merk-specifieke zoekopdrachten (zie de routine-prompt), omdat
titels en snippets van deal-sites soms wél een prijs of kortingstype noemen,
ook al is de pagina zelf niet te openen. Zo kwam de tweede testrun met die
aanpak op meer bevestigde deals dan de eerste (2). Het praktische plafond ligt
zo rond de 4-6 bevestigde deals per week — een volledige folder van 8-12 items
doorzoeken kan niet zonder paginatoegang.

De routine controleert bij elke gevonden deal ook de genoemde geldigheidsdatum
in de snippet, en slaat aanbiedingen over die buiten de huidige bonusweek
vallen. Heeft een deal wel een bevestigd product, kortingstype en actuele
geldigheid maar geen vindbare prijs, dan komt hij er toch in met "prijs niet
teruggevonden" in plaats van een gegokt bedrag.

Het overzicht wordt pas echt volledig als het netwerkbeleid van de omgeving
`www.ah.nl` toelaat (en bij voorkeur ook één folder-site of pepper.com als
achtervang) — dat stelt de gebruiker zelf in bij de omgevingsinstellingen op
claude.ai/code, niet iets dat vanuit een sessie te wijzigen is. Zie de
documentatie over netwerkbeleid voor omgevingen:
https://code.claude.com/docs/en/claude-code-on-the-web
