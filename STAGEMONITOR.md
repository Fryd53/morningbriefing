# Stagemonitor Q1 2027

Overzicht van meewerkstages met een financieel-economische kern en een startdatum
in januari of februari 2027. Wordt elke drie dagen ververst en komt als
push-notificatie binnen met een link naar de pagina.

De monitor is **één vaste pagina die wordt bijgewerkt**, geen nieuwe pagina per
editie — anders dan de ochtendbriefing, die elke dag een verse pagina met datum
in de titel oplevert. Reden: bij een zoektocht die maanden loopt wil je één
bookmark die altijd actueel is, plus een blok "Nieuw sinds vorige editie" om te
zien wat er sinds de vorige scan is veranderd.

| | |
|---|---|
| Artifact | https://claude.ai/code/artifact/1f4ffc63-521b-43f5-be23-c7ada99700a2 |
| Routine | `trig_01Tg5kLWCUnkmeLoyxFgpsvM` |
| Cron (UTC) | `37 8 */3 * *` |
| Lokaal | 10:37 CEST · 09:37 CET |
| Bezorging | push, server-side én een expliciete `PushNotification` aan het eind van de prompt |

`stagemonitor-editie-1.html` is de bron van editie 1 (28 augustus 2026), bewaard
als referentie voor de opmaak.

## Zoekprofiel

Breed op inhoud, strak op geografie. De inhoudelijke weging gebeurt op de pagina
zelf, waar elke vacature een label kern, sterk of aanpalend krijgt, in plaats van
in de zoekopdracht. De geografische afbakening is wél een filter, en een harde.

- **Geografie, harde afbakening:** alleen Nederland, en daarbinnen alleen de
  Randstad — Den Haag, Amsterdam, Rotterdam, Utrecht en de plaatsen daartussen.
  Standplaatsen daarbuiten vallen af, en het buitenland ook: geen Brussel, geen
  PV EU, geen internationale instellingen. Bij een organisatie met meerdere
  vestigingen telt alleen de Randstad-standplaats, en die wordt er expliciet bij
  genoteerd — het CBS bijvoorbeeld voor Den Haag, niet voor Heerlen.
- Bij voorkeur een meewerkstage op WO-niveau, maar meeloop-, afstudeer- en
  onderzoeksstages worden meegenomen en als zodanig gelabeld.
- Start januari of februari 2027, inclusief "startdatum in overleg", doorlopende
  werving en instroommomenten er vlak omheen (december 2026, maart 2027).
- Geen eisen aan uren of duur.
- Financieel-economisch, met de sterkste voorkeur voor overheidsfinanciën,
  begroting, macro-economie en publieke economie. Aanpalend werk — fiscaal
  beleid, mededingings- en reguleringseconomie, arbeidsmarkteconomie,
  risicomanagement — telt mee als aanpalende treffer.
- Vier categorieën, in volgorde van belang: ministeries (vooral Financiën) →
  planbureaus en toezichthouders (DNB, CPB, AFM, ACM, CBS) → economische bureaus
  van banken → adviesbureaus.

Het volledige profiel staat in de prompt van de Routine; die is de bron van
waarheid. Aanpassen kan met `update_trigger` zonder de Routine opnieuw aan te
maken — anders dan het notificatiekanaal, dat alleen bij het aanmaken in te
stellen is.

## Waarom elke drie dagen, en waarom nu

Twee ankers uit de stageregeling van het Rijk bepalen de kalender:

1. Mei en september zijn de maanden met de meeste stageplaatsingen.
2. Een stagiair wordt uiterlijk **acht weken voor de startdatum** geselecteerd.

Voor een start op 1 februari 2027 betekent dat: keuze rond begin december,
solliciteren in oktober en november, plaatsingen verschijnen vanaf september.
De monitor start dus precies aan het begin van het venster waarin het gebeurt.

DNB en het CPB vallen buiten die cyclus — die werven doorlopend, met bij DNB een
vaste instroom per 1 februari en 1 september.

## Cron: `*/3` op de dag van de maand

`*/3` in het dagveld vuurt op dag 1, 4, 7 … 28, 31 en springt dan terug naar 1.
Aan het eind van de maand valt daardoor een kortere of langere tussenpoos: na
dag 31 volgt dag 1 (één dag later), na dag 28 in februari ook. Een echte
"elke 72 uur"-cadans kent cron niet. Voor een monitor die op weken vooruitkijkt
is die afwijking niet de moeite van het rechtzetten waard.

De tijd staat vast in UTC, dus de lokale bezorging schuift een uur op bij de
overgang naar wintertijd. Anders dan bij de ochtendbriefing is dat hier geen
reden voor twee Routines: 09:37 in plaats van 10:37 maakt voor dit overzicht
niets uit.

## Verificatie: wat wel en niet vaststaat

De egress-proxy van deze omgeving weigert de vacaturesites met een **403
policy denial** — getest op werkenvoornederland.nl, banken.nl en
consultancy.nl, en zichtbaar in `recentRelayFailures` van de proxystatus.
`WebSearch` werkt wel, want die loopt via de Anthropic-API en niet langs de
proxy.

Wat dat oplevert, per vacature nagezocht:

| | |
|---|---|
| **Wel vast te stellen** | dat de vacaturepagina bestaat, plus de inhoud: organisatie, standplaats, uren, taken, vergoeding, duur, eisen |
| **Niet vast te stellen** | of de vacature vandaag open staat, en wat de sluitingsdatum is |

Die twee velden komen niet mee in de zoekresultaten. De monitor gebruikt
daarom statuslabels die het *bewijs* beschrijven in plaats van de status:

- `Code 2026 · status onbekend` — het jaartal uit het vacaturenummer. Bij het
  Rijk is dat het jaar van plaatsing, dus `FIN-2026-…` is vers en
  `FIN-2023-…` is terugkerend of gearchiveerd.
- `Doorlopend werven` — alleen waar de organisatie dat zelf zo formuleert
  (DNB, CPB, AFM, ACM, CBS). Een uitspraak over wervingsbeleid, niet over een
  openstaande vacature.
- `Gesloten volgens de bron` — alleen waar een bron dat letterlijk zegt.
- `Niets gevonden` — waar geen stage is aangetroffen. Dat is een bevinding en
  hoort in het overzicht.

De prompt van de Routine begint elke run met één WebFetch-test op
werkenvoornederland.nl. Slaagt die, dan is het netwerkbeleid verruimd en
schakelt de monitor over op echte statuslabels met sluitingsdatum, en meldt de
banner dat de status die editie wél live is gecontroleerd. Faalt hij, dan
blijven de bewijslabels staan.

**De blokkade is op te heffen.** Ze komt van het netwerkbeleid van de
omgeving, niet van de vacaturesites. Wordt dat beleid verruimd zodat deze
domeinen bereikbaar zijn, dan kan elke editie de status en de sluitingsdatum
per vacature ophalen. Zie
<https://code.claude.com/docs/en/claude-code-on-the-web> voor hoe
omgevingen en hun netwerkbeleid worden ingesteld.
