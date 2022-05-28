# User stories

## User story overzicht

| Story ID           | Naam                                                         |
| :----------------- | :----------------------------------------------------------- |
| [Story 0](#story0) | Als gebruiker krijg ik een overzicht van alle teamleden.     |
| [Story 1](#story1) | Als gebruiker kan ik mij registreren.                        |
| [Story 2](#story2) | Als geregistreerde gebruiker kan ik inloggen.                |
| [Story 3](#story3) | Als quizmaster krijg ik een overzicht van alle geregistreerde spelers. |
| [Story 3b](#story3b) | Als quizmaster kan ik de spelers filteren. |
| [Story 4](#story4) | Als quizmaster kan ik een spel aanmaken voor twee geregistreerde spelers. |
| [Story 5](#story5) | Als speler krijg ik een overzicht van alle spellen die voor mij zijn aangemaakt door de quizmaster. |
| [Story 6](#story6) | Als speler kan ik één van de voor mij aangemaakte spellen openen.  |
| [Story 7](#story7) | Als speler krijg ik 5 pogingen om een woord te raden als het mijn beurt is.        |
| [Story 8](#story8) | Als speler krijg ik een beloning voor het oplossen van een woordpuzzel.   |
| [Story 9](#story9) | Als speler krijg ik de beurt en een extra letter als mijn tegenstander een woordpuzzel niet heeft opgelost. | 
| [Story 10](#story10) |  Als speler zie ik mijn kaart met nummers.                                 |
| [Story 11](#story11) |  Als speler die een woordpuzzel correct oplost, mag ik twee ballen rapen uit de ballenbak.       |
| [Story 12](#story12) | Als speler die een rode bal raapt, verlies ik mijn beurt aan mijn tegenstander.         |
|  [Story 13](#story13)| Als speler die lingo heeft op zijn kaart, win ik 100 punten.                                       |
|  [Story 14](#story14)| Als speler krijg ik informatie als het spel is afgelopen.                              |


## User story details

### <a name="story0">User story 0</a>

#### Beschrijving

| Story ID             | 0                                                           |
| :------------------- | :----------------------------------------------------------- |
| Naam                 | Als gebruiker krijg ik een overzicht van alle teamleden. |
| Screen               | Team screen                                         |
| Type                 | Frontend                       |
| Script               | Als gebruiker kan ik navigeren naar de team-pagina waar alle ontwikkelaars van het team worden voorgesteld. Van ieder teamlid staat een foto met naam op de pagina. Je mag hier ook extra informatie toevoegen. Spendeer nog niet te veel tijd aan deze user story, als je achteraf tijd over hebt kan je deze pagina nog verder afwerken. |
| Deadline             | week 3                                                       |
| Acceptance  criteria | - Vanaf het hoofdscherm (index.html) kan ik navigeren naar de team pagina.<br/>- Een foto met de naam van alle teamleden is aanwezig op de pagina team.html.<br /> |
| Frontend pagina's    | team.html<br/>  |

### <a name="story1">User story 1</a>

#### Beschrijving

| Story ID             | 1                                                            |
| :------------------- | :----------------------------------------------------------- |
| Naam                 | Als gebruiker kan ik mij registreren zodat ik toegang krijg tot de spelomgeving. |
| Screen               | Registration screen                                         |
| Type                 | Frontend (backend is reeds volledig)                         |
| Script               | Als gebruiker die zich wenst te registreren vul ik de volgende informatie in:<br />-    E-mailadres  <br/>-    Username <br/>-    Wachtwoord  <br />-    Wachtwoord verificatie<br />Wanneer de gebruiker klikt op de "Registreer"-knop wordt gecontroleerd of alle velden ingevuld zijn. Daarna wordt gecontroleerd of beide ingevulde wachtwoorden identiek zijn.<br />Controleer vooraleer je het wachtwoord doorstuurt naar de backend dat het wachtwoord uit minstens 6 karakters bestaat.<br />Wanneer de gegevens volledig en correct zijn worden ze vervolgens verstuurd naar de backend. Wanneer de registratie succesvol is verlopen, wordt het login-scherm getoond zodat de gebruiker kan inloggen. Indien er een fout is opgetreden wordt een foutboodschap getoond. |
| Deadline             | week 3                                                       |
| Acceptance  criteria | - Er wordt een foutboodschap getoond indien er gegevens ontbreken.<br />- Er wordt een foutboodschap getoond indien beide paswoorden niet overeenkomen.<br />- Er wordt een foutboodschap getoond indien het wachtwoord te kort is.<br />- Er wordt een foutboodschap getoond indien er een fout is opgetreden in de backend bij het registeren van de gebruiker.<br />- Het login-scherm wordt getoond indien de registratie van de gebruiker correct is verlopen. Het e-mailadres van de geregistreerde gebruiker is reeds ingevuld zodat hij enkel zijn wachtwoord moet invullen. |
| Frontend pagina's    | register.html<br/>js/register.js                             |
| Backend URL          | POST https://{host}:{port}/api/Authentication/register             |


### <a name="story2">User story 2</a>

#### Beschrijving

| Story  ID           | 2                                                            |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als geregistreerde gebruiker kan ik inloggen in de spelomgeving. |
| Screen              | Login screen                                                 |
| Type                | Frontend (Backend is reeds volledig)                         |
| Script              | Als geregistreerde gebruiker kan ik op de login pagina mijn e-mailadres en wachtwoord invullen. Wanneer ik op de "Inloggen"-knop druk worden mijn inloggegevens gecontroleerd door de backend. Indien de inloggegevens correct zijn word ik doorgestuurd naar de waiting room pagina. De quizmaster wordt steeds doorgestuurd naar de quizmaster pagina. |
| Deadline            | Week 3                                                       |
| Acceptatie criteria | - Er wordt een foutmelding getoond indien er gegevens ontbreken.<br />- Er wordt een foutmelding getoond wanneer de inloggegevens niet correct zijn.<br />- De waiting room pagina wordt getoond indien een speler correct is ingelogd.<br/> - Wanneer de quizmaster met email *quizmaster@pxl.be* correct is ingelogd wordt de pagina quizmaster.html getoond. |
| Frontend pagina's   | index.html<br/>js/login.js                                   |
| Backend URL         | POST https://{host}:{port}/api/Authentication/token                |

### <a name="story3">User story 3</a>

#### Beschrijving

| Story ID            | 3                                                            |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als quizmaster krijg ik een overzicht van alle spelers te zien. |
| Screen              | Quizmaster screen                                            |
| Type                | Frontend (Backend is reeds volledig)                               |
| Script              | Als ingelogde quizmaster kan ik op de quizmaster pagina een overzicht zien van alle geregistreerde spelers. |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Alle spelers (behalve de quizmaster) worden getoond als de pagina laad. |
| Backend URL         | GET https://{host}:{port}/api/Quizmaster/users                |
| Frontend pagina's   | quizmaster.html<br/>js/quizmaster.js                         |

### <a name="story3b">User story 3b</a>

#### Beschrijving

| Story ID            | 3b                                                            |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als quizmaster kan ik de spelers filteren. |
| Screen              | Quizmaster screen                                            |
| Type                | Frontend (Backend is reeds volledig)                               |
| Script              | Als ingelogde quizmaster kan ik op de quizmaster pagina de spelers filteren op email en/of gebruikersnaam. |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Door in een invulveld een zoektekst te plaatsen en op een filterknop te klikken, worden enkel de spelers getoond die de zoektekst in hun email of naam hebben. |
| Backend URL         | GET https://{host}:{port}/api/Quizmaster/users?filter={zoektekst}                |
| Frontend pagina's   | quizmaster.html<br/>js/quizmaster.js   

### <a name="story4">User story 4</a>

#### Beschrijving

| Story ID            | 4                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als quizmaster kan ik een spel aanmaken voor twee geregistreerde spelers.   |
| Screen              | Quizmaster screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als quizmaster kan ik twee spelers selecteren uit de lijst van geregistreerde spelers waarna de knop "Start spel" enabled wordt. Wanneer op de knop "Start spel" wordt gedrukt, dan wordt in de backend een nieuw Game aangemaakt voor de geselecteerde spelers en opgeslagen in de databank. Er worden 4 puzzels (StandardWordPuzzle) met woorden van 5 letters aangemaakt die tijdens het spel opgelost moeten worden. Dit zijn de standaardwaarden voor GameSettings. Voor beide spelers wordt een lingo-kaart gegenereerd met nummers. Eén speler krijgt een kaart met even nummers, de andere spelers krijgt een kaart met enkel oneven nummers. |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - De quizmasters ziet alle geregistreerde spelers.<br/>- De quizmaster selecteert 2 spelers en maakt een nieuw spel aan. Een melding verschijnt wanneer het spel correct is aangemaakt in de backend. |
| Backend URL         | POST https://{host}:{port}/api/Quizmaster/createGame           |
| Frontend pagina's   | quizmaster.html<br/>js/quizmaster.js                                   |

#### Backend testen
- PlayerTests
  - [ ] \_01\_ShouldImplementIPlayer
  - [ ] \_02\_Constructor\_ShouldInitializeProperly
- BallPitTests
  - [ ] \_01\_ShouldImplementIBallPit
- CardNumberTests
  - [ ] \_01\_ShouldHaveAConstructorThatAcceptsANumber
- LingoCardFactoryTests
  - [ ] \_01\_ShouldImplementILingoCardFactory
  - [ ] \_02\_CreateNew\_ShouldCreateACardWithValidNumbers
- LingoCardTests
  - [ ] \_01\_ShouldImplementILingoCard
  - [ ] \_02\_Constructor\_EvenNumbers\_ShouldRandomlyFillCardWithEvenNumbers
  - [ ] \_03\_Constructor\_OddNumbers\_ShouldRandomlyFillCardWithOddNumbers
- GameTests
  - [ ] \_01\_ShouldImplementIGame
  - [ ] \_02\_Constructor\_ShouldInitializeProperly
- GameFactoryTests
  - [ ] \_01\_ShouldImplementIGameFactory
  - [ ] \_02\_CreateStandardGameForUsers\_ShouldCreateGameWith2HumanPlayers
- StandardWordPuzzleTests
  - [ ] \_01\_ShouldImplementIWordPuzzle
  - [ ] \_02\_Type\_ShouldReturnStandardWordPuzzle
  - [ ] \_03\_Constructor\_ShouldGenerateAnId
  - [ ] \_04\_Constructor\_ShouldRevealTheFirstLetterOfTheSolution
  - [ ] \_05\_Constructor\_ShouldSetTheWordLength
- PuzzleFactoryTests
  - [ ] \_01\_ShouldImplementIPuzzleFactory
  - [ ] \_02\_CreateStandardWordPuzzle\_ShouldRandomlyPickAWordFromTheDictionaryAndCreateAStandardWordPuzzle
- PuzzleServiceTests
  - [ ] \_01\_CreateStandardWordPuzzle\_ShouldRetrieveAWordDictionaryAndUseItToCreateThePuzzle
- GameServiceTests
  - [ ] \_01\_CreateGameForUsers\_ShouldCreatePuzzlesAGameAndAddItToTheRepository

       
### <a name="story5">User story 5</a>

#### Beschrijving

| Story ID            | 5                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler krijg ik een overzicht van alle spellen die voor mij zijn aangemaakt door de quizmaster.   |
| Screen              | Waitingroom screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als speler zie ik in de waiting room alle spellen die de quizmaster voor mij heeft aangemaakt.  |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - De speler ziet alle spellen die voor hem zijn aangemaakt.|
| Backend URL         | GET https://{host}:{port}/api/Game/my-scheduled-games       |
| Frontend pagina's   | waitingroom.html<br/>js/waitingroom.js                   |

#### Backend testen
- GameServiceTests
  - [ ] \_05\_GetGamesFor\_ShouldUseTheRepository

### <a name="story6">User story 6</a>

#### Beschrijving

| Story ID            | 6                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler kan ik één van de voor mij aangemaakte spellen openen.   |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als speler open ik één van de voor mij aangemaakt vanuit de waiting room pagina. Aan de hand van het gameId worden alle gegevens van het spel opgehaald uit de backend. De speler krijgt de reeds onthulde letters van het huidige te raden woord te zien.|
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - De speler kan ik de details van een spel opvragen.<br/> - Als speler zie ik de reeds onthulde letters van het huidige te raden woord.|
| Backend URL         | GET https://{host}:{port}/api/Game/{gameId}       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- GameServiceTests
  - [ ] \_02\_GetById\_ShouldUseTheRepository

### <a name="story7">User story 7</a>

#### Beschrijving

| Story ID            | 7                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler krijg ik 5 pogingen om een woord te raden als het mijn beurt is.   |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als speler zie ik duidelijk of het mijn beurt is om een woord te raden. Ik kan een woord intypen en het versturen naar de backend ter controle. Indien het woord niet correct is, krijg ik een nieuwe poging om te raden. Ik krijg maximaal 5 pogingen om het woord te raden. Bij iedere gok die ik waag wordt er aangegeven welke letters correct zijn en op de juiste plaats staan én welke letters voorkomen in het te raden woord. |
| Deadline            | Week 5          |
| Acceptatie criteria | - Als het mijn beurt is kan ik een antwoord intypen en doorsturen.<br/> - Als speler zie ik duidelijk welke letters correct zijn en op de juiste plaats staan.<br/> - Als speler zie ik duidelijk welke letters voorkomen in het woord, maar nog niet op de juiste plaats staan.<br/> - Als speler krijg ik maximaal 5 pogingen om het woord te raden.<br/> - Als ik een woord ingeef dat niet bestaat in het woordenboek, gaat de beurt naar de andere speler.|
| Backend URL         | POST https://{host}:{port}/api/Game/{gameId}/submit-answer       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- WordGuessTests
  - [ ] \_01\_Constructor\_WordAndSolutionHaveDifferentLengths\_ShouldThrowArgumentException
  - [ ] \_02\_Constructor\_ShouldSetWordPropertyCorrectly
  - [ ] \_03\_Constructor\_BasicCases\_ShouldSetLetterMatchesCorrectly
  - [ ] \_04\_Constructor\_DuplicateLetterCases\_ShouldSetLetterMatchesCorrectly
- GameServiceTests
  - [ ] \_03\_SubmitAnswer\_ShouldRetrieveTheGameAndSubmitTheAnswerOnIt
- GameTests
  - [ ] \_03\_SubmitAnswer\_ItsNotThePlayersTurn\_ShouldThrowApplicationException
  - [ ] \_04\_SubmitAnswer\_PuzzleIsFinished\_ShouldThrowApplicationException
  - [ ] \_05\_SubmitAnswer\_ValidSubmission\_ShouldKeepTurn
- StandardWordPuzzleTest
  - [ ] \_09\_SubmitAnswer\_IncorrectExistingWord\_ShouldRegisterAGuessAndIndicateThatTheTurnIsNotLost
  - [ ] \_10\_SubmitAnswer\_AnswerInLowerCase\_ShouldConvertAnswerToUpperCase
  - [ ] \_11\_SubmitAnswer\_LengthOfAnswerIsNotTheSameAsLengthOfSolution\_ShouldNotRegisterAGuessAndIndicateThatTheTurnIsLost
  - [ ] \_12\_SubmitAnswer\_WordNotInDictionary\_ShouldNotRegisterAGuessAndIndicateThatTheTurnIsLost
  - [ ] \_15\_SubmitAnswer\_ShouldRevealTheCorrectlyPositionedLetters
  - [ ] \_16\_IsFinished\_WordNotGuessedYetAndLessThan6GuessesMade\_ShouldReturnFalse
  - [ ] \_17\_IsFinished\_WordWasGuessed\_ShouldReturnTrue
  - [ ] \_18\_IsFinished\_WordNotGuessedYetBut6GuessesMade\_ShouldReturnTrue


### <a name="story8">User story 8</a>

#### Beschrijving

| Story ID            | 8                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler krijg ik een beloning voor het oplossen van een woordpuzzel.  |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als speler slaag ik erin om het woord binnen 5 pogingen te raden. Hierdoor scoor ik 25 punten. Op elk moment tijdens het spelen van het spel is mijn score zichtbaar. |
| Deadline            | Week 7                                                      |
| Acceptatie criteria | - Als speler krijg ik 25 punten om binnen 5 pogingen het woord te raden.<br/> - Mijn huidige score is zichtbaar. |
| Backend URL         | POST https://{host}:{port}/api/Game/{gameId}/submit-answer<br/>GET https://{host}:{port}/api/Game/{gameId}   |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- GameTests
  - [ ] \_07\_SubmitAnswer\_SubmissionCausesPuzzleToFinish\_ShouldRewardPlayerForSolvingThePuzzle
- PlayerTests
  - [ ] \_01\_ShouldImplementIPlayer
  - [ ] \_02\_Constructor\_ShouldInitializeProperly
  - [ ] \_03\_RewardForSolvingPuzzle\_PuzzleIsFinishedButScoreEqualToZero\_ShouldDoNothing
  - [ ] \_04\_RewardForSolvingPuzzle\_PuzzleIsNotFinished\_ShouldThrowInvalidOperationException
- StandardWordPuzzleTests
  - [ ] \_06\_Score\_NotAllLettersAreRevealed\_ShouldReturnZero
  - [ ] \_07\_Score\_AllLettersAreRevealed\_ShouldReturn25
 
### <a name="story9">User story 9</a>

#### Beschrijving

| Story ID            | 9                                                          |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler krijg ik de beurt en een extra letter als mijn tegenstander een woordpuzzel niet heeft opgelost.  |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als mijn tegenstander binnen 5 pogingen het woord niet heeft geraden, is het mijn beurt om te raden. Ik krijg een extra letter te zien, met name de eerste letter van het te raden woord die nog niet onthuld is. Als er slechts één letter ontbreekt, wordt er geen extra letter onthuld. Ik krijg maar 1 poging om het woord te raden. |
| Deadline            | Week 7                                                      |
| Acceptatie criteria | - Het is mijn beurt als mijn tegenstander het woord niet in 5 pogingen heeft geraden.<br/> - Er worden geen extra letters onthuld als er nog 1 letter geraden ontbreekt. <br/> - Er wordt een extra letter onthuld als er 2 of meer letters geraden moeten worden. <br/> - Ik krijg 1 poging om het woord te raden. Raad ik het woord, dan krijg ik 25 punten en blijf ik aan de beurt. Raad ik het woord niet, dan behoud ik de beurt maar krijg ik geen punten. |
| Backend URL         | POST https://{host}:{port}/api/Game/{gameId}/submit-answer<br/>GET https://{host}:{port}/api/Game/{gameId}   |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- GameTests
  - [ ] \_06\_SubmitAnswer\_SubmissionCausesLosingTurn\_ShouldRevealAPartOfThePuzzleAndGiveTurnToOpponent
- StandardWordPuzzleTests
  - [ ] \_19\_RevealPart\_ShouldRevealTheFirstLetterThatIsNotRevealedYet
  - [ ] \_20\_RevealPart\_OnlyOneLetterNotRevealed\_ShouldDoNothing
  - [ ] \_13\_SubmitAnswer\_Already4GuessesMade\_AnswerIsAnIncorrectExistingWord\_ShouldRegisterAFifthGuessAndIndicateThatTheTurnIsLost
  - [ ] \_14\_SubmitAnswer\_Already5GuessesMadeByOpponent\_AnswerIsAnIncorrectExistingWord\_ShouldRegisterASixthGuessAndKeepTheTurn

### <a name="story10">User story 10</a>

#### Beschrijving

| Story ID            | 10                                                      |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler zie ik mijn kaart met nummers.  |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als speler zie ik mijn kaart met nummers. De kaart heeft een grootte van 5 x 5. Wanneer een kaart wordt aangemaakt met even of oneven nummers worden er ook 8 nummers reeds weggestreept. Deze weggestreepte nummers mogen geen Lingo vormen (volledige rij, kolom of diagonaal weggestreept). De weggestreepte nummers worden duidelijk weergegeven. |
| Deadline            | Week 7                                                       |
| Acceptatie criteria | - Als speler kan ik mijn kaart met nummer raadplegen.<br/>- Als speler zie ik duidelijk welke nummers reeds zijn weggestreept.|
| Backend URL         | GET https://{host}:{port}/api/Game/{gameId}       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- LingoCardTests
  - [ ] \_08\_Constructor\_ShouldRandomlyCrossOut8Numbers


### <a name="story11">User story 11</a>

#### Beschrijving

| Story ID            | 11                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler die een woordpuzzel correct oplost, mag ik twee ballen rapen uit de ballenbak.  |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Wanneer ik een woordpuzzel correct heb opgelost, krijg ik 2 kansen om een bal te rapen uit mijn ballenbak. Mijn ballenbak bevat blauwe ballen met alle niet-doorkruiste nummers die op mijn kaart staan en 3 rode ballen. Wanneer ik een blauwe bal raap, wordt het nummer van de geraapte bal weggestreept op mijn kaart.  |
| Deadline            | Week 7                                                       |
| Acceptatie criteria | - Als ik een woordpuzzel correct heb opgelost, krijg ik 2 kansen om een bal te rapen uit mijn ballenbak.<br/> - Als ik een bal raap, krijg ik duidelijk te zien welke bal ik heb genomen.<br/> - Het nummer dat op de blauwe bal staat, wordt weggestreept van mijn kaart.|
| Backend URL         | POST https://{host}:{port}/api/Game/{gameId}/grab-ball       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen

- BallTests
  - [ ] \_01\_ShouldHaveAConstructorThatAcceptsATypeAndAValue
  - [ ] \_02\_ValueAndType\_ShouldBeReadOnly
- BallPitTests
  - [ ] \_02\_Constructor\_ShouldInitializeAPrivateFieldThatCanContainTheBalls
  - [ ] \_03\_FillForLingoCard\_NoRedOrBlueBallsInThePit_ShouldAdd3RedBalls
  - [ ] \_04\_FillForLingoCard\_NoRedOrBlueBallsInThePit\_ShouldAddABlueBallForEachNonCrossOutNumber
  - [ ] \_05\_GrabBall\_ShouldRandomlyPickABall
  - [ ] \_06\_GrabBall\_RedBall\_ShouldBeReturnedToThePit
  - [ ] \_07\_FillForLingoCard\_AlreadySomeBallsInThePit\_ShouldRemoveRedAndBlueBallsBeforeFillingThePit
- LingoCardTests 
  - [ ] \_09\_CrossOutNumber\_NumberIsOnCard\_ShouldCrossOutTheNumber
  - [ ] \_10\_CrossOutNumber\_NumberIsNotOnCard\_ShouldDoNothing
- PlayerTests
  - [ ] \_02\_Constructor\_ShouldInitializeProperly
  - [ ] \_05\_Scenario\_PlayerSolvesAPuzzles\_Grabs2BlueBalls\_AndSolvesAnotherPuzzle 
- GameServiceTests
  - [ ] \_04\_GrabBallFromBallPit\_ShouldRetrieveTheGameAndGrabABall 
- GameTests
  - [ ] \_08\_GrabBallFromBallPit\_ItsNotThePlayersTurn\_ShouldThrowApplicationException
  - [ ] \_09\_GrabBallFromBallPit\_PlayerIsNotAllowedToGrabABall\_ShouldThrowApplicationException
  - [ ] \_10\_GrabBallFromBallPit\_FirstBallOf2IsBlue\_ShouldReturnGrabbedBall
  - [ ] \_11\_GrabBallFromBallPit\_SecondBallOf2IsBlue\_ShouldMoveGameToNextPuzzle
  - [ ] \_12\_GrabBallFromBallPit\_RedBall\_ShouldGiveTurnToOpponentAndMoveGameToNextPuzzle


### <a name="story12">User story 12</a>

#### Beschrijving

| Story ID            | 12                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler die een rode bal raapt, verlies ik mijn beurt aan mijn tegenstander. |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als speler mag ik 2 ballen rapen uit mijn ballenbak wanneer ik een woordspel correct heb opgelost. Wanneer ik een rode bal neem uit de ballenbak, dan mag ik geen ballen meer nemen uit de ballenbak en gaat de beurt naar mijn tegenstander. |
| Deadline            | Week 7                                                     |
| Acceptatie criteria | - Als ik een rode bal neem uit de ballenbak, gaat de beurt naar mijn tegenstander.<br/> - Als ik een rode bal neem uit de ballenbak, verlies ik mijn resterende kansen om een bal te rapen uit de ballenbak.|
| Backend URL         | POST https://{host}:{port}/api/Game/{gameId}/grab-ball       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- PlayerTests
  - [ ] \_07\_Scenario\_PlayerSolvesAPuzzles\_GrabsARedBall 

### <a name="story13">User story 13</a>

#### Beschrijving

| Story ID            | 13                                                          |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler die lingo heeft op zijn kaart, win ik 100 punten. |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als speler die een bal mag rapen, kan ik met het rapen van een blauwe bal lingo scoren. Lingo betekent dat alle 5 de nummers op een rij, kolom of diagonaal zijn doorstreept. Wanneer ik lingo scoor krijg ik 100 punten. Vervolgens wordt er een nieuwe kaart aangemaakt waarop weer 8 cijfers worden doorstreept. De 8 doorstreepte cijfers mogen geen lingo geven. |
| Deadline            | Week 7                                                       |
| Acceptatie criteria | - Als speler die ballen mag rapen uit mijn ballenbak, neem ik een bal waardoor ik lingo scoor.<br/> - Door het scoren van lingo krijg ik 100 punten.<br/> - Nadat ik lingo heb gescoord wordt er een nieuwe kaart aangemaakt waarop weer 8 nummers worden weggestreept (die geen lingo vormen). <br/> - Als ik nog resterende beurten heb om ballen te rapen, dan vervallen deze en start een nieuw woord.  |
| Backend URL         | POST https://{host}:{port}/api/Game/{gameId}/grab-ball       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- PlayerTests
  -  \_06\_Scenario\_PlayerSolvesAPuzzles\_GrabsABlueBallThatCreatesALingo
- LingoCardTests
  - [ ] \_04\_HasLingo\_VerticalLingo\_ShouldReturnTrue
  - [ ] \_05\_HasLingo\_HorizontalLingo\_ShouldReturnTrue
  - [ ] \_06\_HasLingo\_DiagonalLingo\_ShouldReturnTrue
  - [ ] \_07\_HasLingo\_NoLingoPresent\_ShouldReturnFalse
 

### <a name="story14">User story 14</a>

#### Beschrijving

| Story ID            | 14                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler krijg ik informatie als het spel is afgelopen. |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Het spel is afgelopen als het vooropgestelde aantal woordspelletjes (default 4) is gespeeld en de spelers geen ballen meer mogen rapen uit hun ballenbak. Zodra het spel is afgelopen krijgen beide spelers hun eindscore en de eindscore van hun tegenstander te zien. De spelers zien duidelijk wie de winnaar is van het spel. |
| Deadline            | Week 7                                                       |
| Acceptatie criteria | - Zodra het spel is afgelopen krijgen de spelers hun eindscore te zien.<br/> - De speler die gewonnen heeft krijgt een duidelijke melding dat hij de winnaar is.<br/> - De speler die het spel verloren heeft, krijgt een duidelijke melding dat hij de verliezer is.<br/>- Een knop wordt beschikbaar gemaakt waarmee de speler kan terugkeren naar de wachtruimte (waiting. room). Verder is er geen interactie meer mogelijk in de spelpagina.|
| Backend URL         | GET https://{host}:{port}/api/Game/{gameId}       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- GameTests
  - [ ] \_13\_Finished\_LastPuzzleIsFinishedAndNoneOfThePlayersCanGrabABall\_ShouldReturnTrue

