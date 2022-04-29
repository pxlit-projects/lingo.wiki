![Projectstructuur](images/projects.png)

In de solution vind je 9 projecten:

* Lingo.Api -> Dit project is de eigenlijke webapplicatie. 
In de _Controller_ folder vind je enkele classes die methoden bevatten die uitgevoerd worden als er een http request binnenkomt op een bepaalde url. 
Om de minimale vereisten te implementeren is het niet nodig om hier 1 letter code te wijzigen. 
Het gaat wel handig zijn om hier breakpoints te plaatsen om je applicatie te debuggen.
* Lingo.Api.Tests -> Bevat automatische testen voor de Controller classes in het Lingo.Api project. 
Deze testen zijn initieel allemaal groen. Aan jullie om dit zo te houden!
* Lingo.AppLogic -> Bevat enkele service classes die gebruikt worden door de Controller classes in het Lingo.Api project. 
Hierin zal je enkele gaten moeten invullen.
* Lingo.AppLogic.tests -> Bevat automatische testen voor de classes in het Lingo.AppLogic project. 
Gebruik (naast de documentatie) deze testen om te achterhalen hoe je deze classes het best implementeert.
* Lingo.Infrastructure -> Bevat logica die toelaat om data op te slaan in een database of in geheugen. 
Voor deze applicatie worden gebruikers (spelers) opgeslagen in een database. 
Hiervoor moet je geen code schrijven. 
Ook is er een Repository class waarmee de lopende games in geheugen bijgehouden worden. 
Je hoeft geen code te wijzigen in deze class, maar het is niet slecht om de interne werking van _InMemoryGameRepository_ eens te bestuderen.
* Lingo.Domain -> Bevat de domain classes. Deze classes proberen de logica van een Lingo-spel te capteren. Hier zitten de grootste gaten die je zal moeten opvullen.
* Lingo.Domain.Tests -> Bevat automatische testen voor de classes in het Lingo.Domain project. 
Gebruik (naast de documentatie) deze testen om te achterhalen hoe je deze classes het best implementeert.
* Lingo.TestTools -> Bevat enkele classes die gebruikt worden door de testprojecten. Dit project mag je volledig negeren.
* Lingo.Common -> Bevat common classes die binnen de solution worden gebruikt.

## Lingo.Api (Endpoints)

Als je de applicatie start, dan word je automatisch geleid naar https://localhost:5001/swagger/index.html. 

Hier vind je een uitleg over de verschillende http requests die je kan sturen naar endpoints van de backend. 
_(Lees eerst even de documentatie over [client-server architectuur](Client-Server-architectuur) als je nog niet weet wat er met endpoints bedoeld wordt.)_
Je kan hier voor elke request zien welke parameters (json) er verwacht worden en welke responses je mag verwachten. Je kan zelfs de API aanspreken via deze user interface.

![Swagger UI](images/swagger_ui.png)

Wat misschien minder duidelijk is, is welke code er uitgevoerd wordt als er een http request aankomt op een eindpoint van de applicatie.
Hieronder vind je een overzicht van de methodes die worden uitgevoerd:

| Http request                                            | C# methode                | C# class                 | Omschrijving                                                                                                   |
| --------------------------------------------------------| ------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| POST https://localhost:5001/api/authentication/register | Register                  | AuthenticationController | Nieuwe gebruiker registreren                                                                                   |
| POST https://localhost:5001/api/authentication/token    | CreateToken               | AuthenticationController | Een bearer token vragen               
| POST https://localhost:5001/api/quizmaster/create-game  | CreateGame                | QuizmasterController     | Een nieuw spel aanmaken voor 2 (human) spelers                                                                                        |                                            
| GET https://localhost:5001/api/quizmaster/users         | FindUsers                 | QuizmasterController     | Zoek de users die voor een spel kunnen gepland worden                                                                                    |
| GET https://localhost:5001/api/game/my-scheduled-games  | GetMyGames                | GameController           | Haal de games op die de huidige speler kan spelen                                                                                        |
| GET https://localhost:5001/api/game/{id}                | GetGame                   | GameController          | Haalt info op over het spel                                                                                   |
| POST https://localhost:5001/api/games/{id}/submit-answer| SubmitAnswer              | GameController          | Een antwoord geven voor de huidige puzzel van het spel                                                           |
| POST https://localhost:5001/api/games/{id}/grab-ball    | GrabBall                  | GameController          | Een bal rapen uit de ballenbak
| GET https://localhost:5001/api/home/ping                | Ping                      | HomeController           | Endpoint om te controleren of de applicatie nog draait                                                         |


De betekenis van elk end point wordt meer toegelicht in de commentaren die in de code staan. 
**Je hoeft (voor de minimale vereisten) geen code te wijzigen in dit project. 
Wel is het aan te raden om breakpoints te plaatsen in de methodes in bovenstaande tabel om zo al debuggend de flow van de code te analyseren.**

Voor de meeste end points moet de gebruiker zich authenticeren door een (bearer) token mee te sturen in de *Authorization* header van de http request. 
Dit token kan je verkrijgen via het end point *https://localhost:5001/api/authentication/token*. (dit kan je dus eventueel opvragen bij login)

De http header ziet er als volgt uit:
````
Authorization: Bearer {theToken}
````

## Lingo.AppLogic

### GameService

Binnen dit project vind je de class _GameService_. Dit is de class die door de controller classes in het Api project gebruikt wordt om bewerkingen rond een spel (Game) te doen. 
De class coördineert de logica rond:
* het aanmaken van een Game voor gebruikers en dit opslaan in het geheugen
* het ophalen van een Game
* het geven van het antwoord op een puzzel (raden van het woord)
* het rapen van een bal uit de ballenbak
* het ophalen van alle games van een gebruiker

De _GameService_ class coördineert. Dat wil zeggen dat hij veel verantwoordelijkheid doorschuift naar andere classes (in het Lingo.Infrastructure project en Lingo.Domain project).
De _GameService_ doet alles met 3 instanties van objecten die worden doorgegeven via de constructor:
* een instantie van een class die _IGameRepository_ implementeert. 
Hiermee kan een nieuw spel opgeslagen worden in het geheugen en terug opgehaald worden. 
De concrete instantie zal van het type _Lingo.Infrastructure.Storage.InMemoryGameRepository_ zijn.
* een instantie van een class die _IGameFactory_ implementeert. 
Hiermee kan een _Game_ aangemaakt worden. 
De concrete instantie zal van het type _Lingo.Domain.GameFactory_ zijn.
* een instantie van een class die _IPuzzleService_ implementeert. 

De PuzzleService zorgt voor het genereren van de letterpuzzels. 
De _Puzzleservice_ doet alles met 2 instanties van objecten die worden doorgegeven via de constructor
* een instantie van de class die _IWordDictionaryRepository_ implementeert. 
Hiermee worden de dictionaries geladen, deze worden ingelezen uit de WordDictionary txt files. De dictionaries bevatten alle mogelijke woorden die in de puzzel kunnen opgenomen worden.
De concrete instantie zal van het type _Lingo.Infrastructure.Storage.InMemoryWordDictionaryRepository_ zijn.
* een instantie van de class die _IPuzzleFactory_ implementeert.
Hiermee wordt een woordpuzzel gecreëerd. 
De concrete instantie zal van het type _Lingo.Domain.Puzzle.PuzzleFactory_ zijn.

De gegeven code zorgt er al voor dat de juiste instanties van de juiste classes doorgegeven worden aan de constructor. 
Jij moet deze instanties nu nog correct gebruiken. Laat je leiden door de automatische testen...

## Lingo.Infrastructure

In dit project hoef je geen code te wijzigen, maar het is wel aangeraden om de class _InMemoryGameRepository_ en de class _InMemoryWordDictionaryRepository_ eens te bestuderen. 
In de _InMemoryGameRepository_ kan je zien hoe gedurende de levensduur van de web applicatie de verschillende games in geheugen worden bijgehouden. 
In de _InMemoryWordDictionaryRepository kan je zien hoe de verschillende woordcombinaties uit bestanden worden uitgelezen en opgeslagen in het geheugen.

### Database van gebruikers

De geregistreerde gebruikers worden in een database opgeslagen. 
Deze database kan je als volgt vinden:
* Open het venster _Sql Server Object Explorer_ in _Visual Studio_

![View -> Sql Server Object Explorer](images/sql_open_explorer.png)

* Maak een connectie met de lokale database server:
     * Klik op het _+-icoon_
     * Open _Local_
     * Kies voor _MSSQLLocalDb_
     * Klik op _Connect_ zonder iets te wijzigen 

![View -> Sql Server Object Explorer](images/sql_connect_localdb.png)

* Bij het starten van de Api wordt er automatisch een database _LingoDb_ aangemaakt. Deze zou je moeten terugvinden onder _(localdb)\MSSQLLocalDB -> Databases_.

Om de **gebruikers te bekijken** die in de databank zitten doe je het volgende:
* Ga naar _LingoDb -> Tables_
* Klik rechts op _dbo.Users_
* Klik op _View Data_

![View -> Sql Server Object Explorer](images/sql_view_usertable.png)

Als je met een schone lei terug wil starten dan kan je de **database wissen en opnieuw aanmaken** als volgt:
* Klik rechts op _LingoDb_
* Klik op _Delete_
* Vink _Close existing connections_ aan en klik op _Ok_
* Door de Api nu opnieuw te starten zal er automatisch een nieuwe lege databank aangemaakt worden.


## Lingo.Domain

De classes in dit project proberen de logica van een Lingo-spel te capteren. Het gaat hier om een heel aantal klassen. 
Daarom zijn ze ingedeeld in 3 subdomeinen:
* _CardDomain_: classes die Lingokaarten helpen modeleren (_CardNumber, LingoCard, LingoCardFactory_)
* _PitDomain_: classes die een ballenbad modeleren (_Ball, BallPit, BallType)
* _PuzzleDomain_: classes die een Lingo puzzelspel modeleren (_LetterMatch, PuzzleFactory, StandardWordPuzzle, WordGuess_)

Er zijn ook enkele _hulp_ classes die niet tot een specifiek domein horen:
* User: een (menselijke) geregistreerde gebruiker. Je hoeft niets te wijzigen in deze code.
* Game: een volledig Lingo spel van 2 spelers die een aantal puzzels tegen elkaar kunnen spelen
* GameFactory: een class die verantwoordelijk is voor het creëren van een game.
* GameSettings: alle game settings (aantal te spelen woordpuzzels, minimumlengte van het te raden woord, maximumlengte van het te raden woord)
* Player: de speler van het spel 
* SubmissionResult: een class die het resultaat bevat van een speelbeurt van de speler. Ook deze code krijg je cadeau.

### Waar beginnen in het Domain project?

In het domain project zijn veel classes aanwezig. Waar moet je nu beginnen? 

* Werk **feature per feature**. Laat ons hier het voorbeeld "Een nieuw spel starten" nemen. 
     * **Traceer de flow van de code** vanuit het API project. Plaats een breakpoint in de juiste controller methode en gebruik **debugging** technieken om dieper en dieper in de code te stappen. Voor het starten van een nieuw spel plaats je een breakpoint in de _CreateGame_ methode.
     * Vervolledig de methodes / properties die je tegen komt tijdens het debuggen. **Laat je leiden door de automatische testen**. **Methodes en properties die je niet nodig hebt voor de huidige feature laat je voorlopig links liggen**. Bij het aanmaken van een nieuw spel zal je de _CreateGameForUser_ methode van de _GameService_ moeten implementeren. Vervolgens zal je merken dat je de _CreateStandardGameForUsers_ methode van _GameFactory_ zal moeten implementeren, enzovoort.
     * Als de automatische testen aangeven dat een bepaalde methode / property van een andere class nog niet geïmplementeerd is dan implementeer je die eerst.
* **Zorg dat je de gegeven code ook begrijpt**. Neem de tijd om de achterliggende theorie te bestuderen. Als je weet wat je aan het doen bent dan zal je code veel beter zijn en zal het ook aangenamer zijn om te programmeren. 
     * Als er in een class een parameter van een interface type wordt doorgegeven in een constructor, dan ga je ook de class die de interface implementeert moeten aanvullen om de feature aan het werken te krijgen. Tip: als je rechts klikt op een interface type en je selecteert _Go to implementation_ dan kom je uit op de class die de interface implementeert.


