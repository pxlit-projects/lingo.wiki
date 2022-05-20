# Lingo

In dit project bouwen jullie een eigen versie van het bekende TV-programma **Lingo**. In dit spel probeer je vijfletterwoorden te raden, waarbij je telkens info krijgt over de letters uit de vorige geraden woorden. Het spel wordt met 2 spelers gespeeld. 

De volledige regels die we in dit project toepassen, staan samengevat op [deze pagina](Spelregels).

<img src='images/lingo_front.jpg' width='500px' />


## Backend

De backend moet ervoor zorgen dat alle nodige data beschikbaar is voor de frontend. Enkele zaken waarvoor de backend zorgt: gebruikers registreren, gebruikers bijhouden in de database, checken van login gegevens, matchmaking, actieve spelletjes bijhouden, het communiceren van acties tijdens deze spelletjes, ...

Jullie moeten deze component in .NET ontwikkelen. We hebben al een groot stuk van de backend voor jullie voorzien, waarbij jullie het vervolg zelf moeten uitwerken. In deze git repository (zie 'Backend/Source') vinden jullie een skelet waarin jullie _**enkele gaten**_ moeten opvullen. 
In deze Wiki geven we wat [uitleg over de werking die we verwachten van de backend](Backend).

De backend zal in eerste instantie lokaal gehost worden. Spelers zullen in dat geval enkel tegen elkaar kunnen spelen als ze op dezelfde laptop elk een eigen browser-tab openen en gebruiken. Als extra kunnen jullie er eventueel voor zorgen dat de applicatie ook echt online gespeeld kan worden.

## Frontend

De [frontend](Frontend) zal gemaakt worden met webtechnologie. (HTML, CSS, JavaScript) Jullie hebben hiervoor de nodige kennis opgedaan in de vakken **Web Essentials** en **Web Scripting**.
Jullie bepalen als team zelf hoe de applicatie er precies uit zal zien. Houd hierbij rekening dat de applicatie intuïtief en gebruiksvriendelijk moet zijn voor de spelers. Ga bijvoorbeeld eens kijken bij andere online versies van het spel om wat inspiratie op te doen. Overleg met je team welke elementen er in de layout moeten zitten en waar die best geplaatst worden.

Pas zo goed mogelijk de aangeleerde methoden uit de twee bovenstaande vakken toe om een robuuste applicatie te bouwen. De code moet leesbaar en makkelijk uitbreidbaar zijn, zodat je teamgenoten er steeds aan kunnen verder werken.

Op de pagina over de [frontend](Frontend) kan je nog wat extra tips vinden.

## Het spel

Een speler kan een account aanmaken en hiermee inloggen. Een quizmaster (apart bestaand account) kan zoeken naar geregistreerde spelers en een spel starten tussen twee van deze spelers.

Een speler kan zien in welke spelen hij/zij momenteel actief is. Typisch zal dit er eentje zijn. Uiteraard heeft de speler dan de mogelijkheid om dit spel te *joinen* en mee te spelen. Voor het exacte verloop van het spel, ga naar [de spelregels](Spelregels). 

Bij het spelen van het spel moet de gebruiker correcte info krijgen over de status van het spel. Het moet bijvoorbeeld ten alle tijden duidelijk zijn welke speler aan de beurt is. Bij het raden van woorden moeten de letters de juiste kleur krijgen en moet het duidelijk zijn hoeveel pogingen de speler nog over heeft. Wanneer de beurt naar de andere speler gaat, moet dat zichtbaar zijn en moet het ook duidelijk zijn ***waarom*** dat het geval is. (ongeldig woord of geen pogingen meer)

Bij het rapen van een bal moet de speler zien wel type bal (en eventueel welk nummer) er geraapt werd en wat het effect op de Lingokaart is.

Een speler kan tijdens het spel punten verdienen door een puzzel op te lossen (25 punten) of een LINGO op de kaart te halen (100 punten). 
Nadat alle puzzels (4 puzzels voor de minimale vereisten) opgelost zijn, stopt het spel en wint de speler met de meeste punten. Het moet duidelijk getoond worden wie de winnaar is.

Na afloop van het spel wordt de speler terug gebracht naar het hoofdscherm met de mogelijkheid om een nieuw spel te starten. Eventueel kan er eerst nog een overzicht van het afgelopen spel getoond worden.

De precieze invulling van al deze features mag bepaald worden door de teams. Er mogen visuals, animaties of audio gebruikt worden. Zorg vooral dat het geheel gebruiksvriendelijk is.

## Minimale vereisten

We geven een overzicht van de minimale vereisten voor dit project. Als deze minimale vereisten aanwezig zijn bij de [eindpresentatie](#eindpresentatie) leveren ze 15 punten op voor een team met 4 leden. 3 punten hiervan zijn al te verdienen tijdens de [tussentijdse deadlines](#opvolging).

* Registratie van nieuwe gebruiker.
* Inloggen met bestaande gebruiker.
* De quizmaster kan een nieuw spel opstarten door te zoeken naar geregistreerde spelers en er 2 te selecteren voor een nieuw spel.
* Wachtruimte waar een gewone speler de spelen (typisch 1) te zien krijgt waar hij aan kan deelnemen.
* Standaard spel: vijfletterwoorden raden, ballen rapen, Lingokaarten van 25 cijfers en 2 types van ballen(blauw met cijfer, rood), 5 pogingen, ongeldige woorden herkennen, geen tijdslimiet voor poging.
* Voldoende foutmeldingen en feedback naar de gebruiker.
* Einde van het spel: winnaar tonen en terug naar startscherm.

**Een meer gedetailleerde omschrijving van de requirements vind je in de [user stories](User-stories).**

## Extra's

Wanneer de minimale vereisten van hierboven voldaan zijn, kunnen er extra's naar keuze toegevoegd worden. Hiermee kan je je als team onderscheiden van de rest en extra punten scoren.

**Begin pas aan de extra's als alle minimale vereisten klaar zijn.** Je krijgt geen punten voor extra's als de minimale vereisten niet aanwezig zijn.

We geven enkele ideeën, maar jullie zijn zeker vrij om - in samenspraak met de docenten - een eigen idee als extra te implementeren.

* Custom game met allerlei settings voor lengte van woorden, aantal puzzels, ... (1-2 punten)
* Speciale puzzels toevoegen aan het spel (bv. 10-letter woord waarbij de letters 1 voor 1 verschijnen) (1-3 punten, afhankelijk van de complexiteit van de puzzel)
* Speciale ballen toevoegen (bv. 3 groene ballen = bonus, blauwe bal met vraagteken = nummer kiezen om weg te strepen, ...) (1-2 punten)
* Beperkte tijd om te antwoorden (1 punt)
* Animatie bij het tonen van de overeenkomende letters (verschijnen, geluid) (1 punt)
* Het "kraken": de tegenspeler kan 1x in het spel de beurt van de tegenspeler kapen en een antwoord geven op de huidige puzzel (2 punten)
* Ranking van spelers bijhouden (1-2 punten, afhankelijk van de complexiteit van het ranking algoritme)
  * In _GameService.cs_ zal je gebruik kunnen maken van de _AdjustRankingAfterGame_ methode van de _IUserRepository_ die geïnjecteerd wordt in de constructor. De implementatie van _IUserRepository_, namelijk _UserDbRepository_ (in het Infrastructure project) verzorgt het ophalen van de gebruikers van een spel en alle gebruikers met een ranking tussen die twee gebruikers. De methode gebruikt een _IRangingStrategy_ implementatie die de ranking van de gebruikers wijzigt. Vervolgens worden alle wijzigingen opgeslagen in de databank. Wat jij nog moet doen is de logica in _RankingStrategy_ implementeren.
* Spelen tegen een AI (2-5 punten, afhankelijk van de intelligentie van de AI)
* De applicatie hosten op een server (al dan niet met behulp van Docker containers)  (2 punten)
  * Indien het niet lukt om te hosten op een server, maar wel lokaal de applicatie in containers te laten draaien, verdien je 1 punt (i.p.v. 2)
* Chatfunctie (2 punten)
* Visualiseren van de lopende spelen voor de quizmaster (1 punt)
* Responsiveness. De UI past zich aan de grote van het scherm aan. (1-2 punten)
* ...

### Wat met kleinere of grotere teams?
In uitzonderlijke gevallen kan het voorvallen dat een team niet uit 4 personen bestaat. In dat geval is de puntenverdeling als volgt:
* 2 leden: de minimale vereisten leveren 19 punten op. Het overige punt kan met een extra verdiend worden.
* 3 leden: de minimale vereisten leveren 17 punten op. De 3 overige punten kunnen met extra's verdiend worden.
* 5 leden: de minimale vereisten leveren 13 punten op. De 7 overige punten kunnen met extra's verdiend worden.

## Projectverloop

Aangezien jullie in team gaan werken, zullen jullie een git repository gebruiken om de laatste versie van jullie project voor iedereen beschikbaar te maken. Jullie hebben in het vak Web Essentials enkele opdrachten in git moeten uitvoeren, dus hebben al enige kennis hiervoor. Meer uitleg over het werken met git voor dit project vind je op de [Git pagina](Git)

Als communicatietool voor het team maken jullie gebruik van MS Teams. Dit gaat vooral handig zijn buiten de contacturen. Je maakt hiervoor een team "Lingo[nn]" waaraan je de lector van jouw klas ook aan toevoegd.

Om jullie een duidelijk overzicht te geven van de verschillende componenten die geïmplementeerd moeten worden, hebben we al een lijst met [user stories](User-stories) voorzien. Neem zeker eens een kijkje, het hele project wordt opgedeeld in een aantal subtaken, om het geheel **overzichtelijk** en **opdeelbaar** te maken.

We raden zeker aan om af en toe aan pair programming te doen, waarbij één student code schrijft en de andere mee volgt om zo mee te denken en onmiddellijk fouten op te sporen. Dit is een vaak gebruikte techniek die zeker nuttig kan zijn.
Probeer te voorkomen dat het hele team op één scherm bezig is. Dit vertraagt het project omdat er maar één persoon actief bezig is. Het is beter om jullie op te delen in twee paren (bv. front- en backend) en zo aan pair programming te doen. 

## Verplichte aanwezigheid

Iedereen is **verplicht aanwezig** op alle begeleide projectsessies, voor de **volledige duur** van de sessie!

Bij gewettigde afwezigheid, moet je dit zo snel mogelijk melden aan je teamleden en de docent.
Wanneer je te vaak afwezig bent (zelfs gewettigd), kan je niet slagen voor het project.

Precieze info kan je vinden in de [studiegids](https://ibamaflexweb.pxl.be/BMFUIDetailxOLOD.aspx?b=1&c=1&a=68733).

## <a name="opvolging"></a>Opvolging

Er zullen enkele tussentijdse deadlines plaatsvinden, om jullie vooruitgang beter in te kunnen schatten. 
Jullie kunnen hier telkens al een punt mee verdienen dat in het eindresultaat meegeteld zal worden.

**Deadline 1 - Week 3:** Registratie en login moet werken. (1 punt)

**Deadline 2 - Week 5:** Spel aanmaken (quizmaster), 1 woordpuzzel kunnen spelen. (2 punten)

**Finale versie - Week 7:** Eindpresentatie. Resultaat afgewerkte applicatie/game.

**Belangrijk:** Bij elke deadline krijg je enkel punten voor features die van front to back werken. M.a.w. groene testen in de backend maar geen frontend die er aan gekoppeld is => 0 op die feature. We willen zo de studenten stimuleren om feature per feature te werken.

## <a name="eindpresentatie"></a>Eindpresentatie

Na afloop van het project wordt er een eindpresentatie gegeven door het hele team. Hierin wordt een demo gegeven van de geïmplementeerde applicatie. Er worden ook enkele inhoudelijke en technische vragen gesteld door de vaklectoren. Elk teamlid moet kunnen antwoorden op vragen uit elk component van de oplossing.

## Evaluatie

Het team krijgt een groepscijfer op 20 (grootste deel op basis van de 
 eindpresentatie, deels tussentijdse deadlines, deels backend tests). Dat cijfer kan nadien in positieve of negatieve zin bijgestuurd worden door een peer-evaluatie. Bijvoorbeeld 12/20 voor het team, kan individueel  16/20 worden of 7/20. Daarnaast kunnen de lectoren het cijfer ook bijsturen op basis van vaststellingen, zoals studenten die geen bijdrage leveren, geen *git commits* doen, ...

Zoals eerder aangehaald werd, worden de punten als volgt toegekend:
* 15/20 te behalen met minimale vereisten
  * 3 punten hiervan te verdienen tijdens tussentijdse deadlines
* Rest van de punten te verdienen met geïmplementeerde [extra's](#extras)
