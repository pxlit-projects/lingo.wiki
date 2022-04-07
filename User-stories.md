# User stories

## User story overzicht

| Story ID           | Naam                                                         |
| :----------------- | :----------------------------------------------------------- |
| [Story 1](#story1) | Als gebruiker kan ik mij registreren.                        |
| [Story 2](#story2) | Als geregistreerde gebruiker kan ik inloggen.                |
| [Story 3](#story3) | Als quizmaster krijg ik een overzicht van alle geregistreerde spelers. |
| [Story 4](#story4) | Als quizmaster start ik een spel voor twee geregistreerde spelers. |
| [Story 5](#story5) | Als speler krijg ik een overzicht van alle spellen die voor mij zijn aangemaakt door de quizmaster.                            |
|                    | Als ingelogde gebruiker wacht ik tot er een spel wordt gestart. |
|                    |                                                              |
|                    |                                                              |
|                    |                                                              |
|                    |                                                              |
|                    |                                                              |
|                    |                                                              |
|                    |                                                              |
|                    |                                                              |
|                    |                                                              |


## User story details

### <a name="story1">User story 1</a>

#### Beschrijving

| Story ID             | 1                                                            |
| :------------------- | :----------------------------------------------------------- |
| Naam                 | Als gebruiker kan ik mij registreren zodat ik toegang krijg tot de spelomgeving. |
| Screen               | Registration screen                                         |
| Type                 | Frontend (backend is reeds volledig)                         |
| Script               | Als gebruiker die zich wenst te registreren vul ik de volgende informatie in:<br />-    E-mailadres  <br/>-    Username <br/>-    Wachtwoord  <br />-    Wachtwoord verificatie<br />Wanneer de gebruiker klikt op de "Registreer"-knop wordt gecontroleerd of alle velden ingevuld zijn. Daarna wordt gecontroleerd of beide ingevulde wachtwoorden identiek zijn en voldoen aan volgende regels:<br />Controleer vooraleer je het wachtwoord doorstuurt naar de backend dat het wachtwoord min. uit 6 karakters bestaat.<br />De ingevulde gegevens worden vervolgens verstuurd naar de backend. Indien de registratie succesvol is verlopen, wordt het login-scherm getoond zodat de gebruiker kan inloggen. Indien er een fout is opgetreden wordt de foutboodschap getoond. |
| Deadline             | week 3                                                       |
| Acceptance  criteria | - Er wordt een foutboodschap getoond indien er gegevens ontbreken.<br />- Er wordt een foutboodschap getoond indien beide paswoorden niet overeenkomen.<br />- Er wordt een foutboodschap getoond indien het wachtwoord te kort is.<br />- Er wordt een foutboodschap getoond indien er een fout is opgetreden in de backend bij het registeren van de gebruiker.<br />- Het login-scherm wordt getoond indien de registratie van de gebruiker correct is verlopen. Het e-mailadres van de geregistreerde gebruiker is reeds ingevuld zodat hij enkel zijn wachtwoord moet invullen. |
| Frontend pagina's    | register.html<br/>js/register.js                             |
| Backend URL          | http://{host}:{port}/api/Authentication/register             |


### <a name="story2">User story 2</a>

#### Beschrijving

| Story  ID           | 2                                                            |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als geregistreerde gebruiker kan ik inloggen in de spelomgeving. |
| Screen              | Login screen                                                 |
| Type                | Frontend (Backend is reeds volledig)                         |
| Script              | Als geregistreerde gebruiker kan ik op de login pagina mijn e-mailadres en wachtwoord invullen. Wanneer ik op de "Inloggen"-knop druk worden mijn inloggegevens gecontroleerd door de backend. Indien de inloggegevens correct zijn word ik doorgestuurd naar de waitingroom pagina. |
| Deadline            | Week 3                                                       |
| Acceptatie criteria | - Er wordt een foutmelding getoond indien er gegevens niet zijn ingevuld.<br />- Er wordt een foutmelding getoond indien de inloggegevens niet correct zijn.<br />- De waitingroom pagina wordt getoond indien de speler correct is ingelogd.<br/> - Wanneer de quizmaster met email *quizmaster@pxl.be* correct is ingelogd wordt de pagina quizmaster.html getoond. |
| Frontend pagina's   | index.html<br/>js/login.js                                   |
| Backend URL         | http://{host}:{port}/api/Authentication/token                |

### <a name="story3">User story 3</a>

#### Beschrijving

| Story ID            | 3                                                            |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als quizmaster krijg ik een overzicht van alle spelers te zien. |
| Screen              | Quizmaster screen                                            |
| Type                | Frontend (Backend is reeds volledig)                               |
| Script              | Als ingelogde quizmaster kan ik op de quizmaster pagina een overzicht zien van alle geregistreerde spelers. |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Wanneer een speler is geregistreerd in het systeem, wordt zijn naam zichtbaar voor de quizmaster. |
| Backend URL         | GET http://{host}:{port}/api/Quizmaster/users                |
| Frontend pagina's   | quizmaster.html<br/>js/quizmaster.js                         |


### <a name="story4">User story 4</a>

#### Beschrijving

| Story ID            | 4                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als quizmaster kan ik een spel aanmaken voor twee spelers.   |
| Screen              | Quizmaster screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als quizmaster kan ik twee spelers selecteren uit de lijst van geregistreerde spelers waarna de knop "Start spel" enabled wordt. Wanneer op de knop "Start spel" wordt ingedrukt, dan wordt in de backend een nieuw Game aangemaakt voor de geselecteerde spelers en opgeslagen in de databank. Er worden 4 puzzels (StandardWordPuzzle) met woorden van 5 letters aangemaakt die tijdens het spel opgelost moeten. Dit zijn de standaardwaarden in de GameSettings. |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - De quizmasters ziet alle geregistreerde spelers.<br/>- De quizmaster selecteert 2 spelers en maakt een nieuw spel aan. Een melding verschijnt wanneer het spel correct is aangemaakt in de backend. |
| Backend URL         | http://{host}:{port}/api/Quizmaster/createGame           |
| Frontend pagina's   | lobby.html<br/>js/quizmaster.js                                   |

#### Backend testen
- PlayerTests
  - [ ] \_01\_ShouldImplementIPlayer
  - [ ] \_02\_Constructor\_ShouldInitializeProperly
- BallPitTests
  - [ ] \_01\_ShouldImplementIBallPit
- CardNumberTests
  - [ ] _01_ShouldHaveAConstructorThatAcceptsANumber
- LingoCardFactoryTests
  - [ ] \ _01_ShouldImplementILingoCardFactory
  - [ ] \_02_CreateNew_ShouldCreateACardWithValidNumbers
 - LingoCardTests
  - [ ] \_01_ShouldImplementILingoCard
  - [ ] \_02_Constructor_EvenNumbers_ShouldRandomlyFillCardWithEvenNumbers
  - [ ] \_03_Constructor_OddNumbers_ShouldRandomlyFillCardWithOddNumbers
- GameTests
  - [ ] \_01\_ShouldImplementIGame
  - [ ] \_02\_Constructor_ShouldInitializeProperly
- GameFactoryTests
  - [ ] \_01\_ShouldImplementIGameFactory
  - [ ] \_02\_CreateStandardGameForUsers\_ShouldCreateGameWith2HumanPlayers
- StandardWordPuzzleTests
  - [ ] \_01\_ShouldImplementIWordPuzzle
  - [ ] \_02\_Type\_ShouldReturnStandardWordPuzzle
  - [ ] \_03\_Constructor\_ShouldGenerateAnId
  - [ ] \_04\_Constructor\_ShouldRevealTheFirstLetterOfTheSolution
  - [ ] \_05\_Constructor_ShouldSetTheWordLength
- PuzzleFactoryTests
  - [ ] \_01\_ShouldImplementIPuzzleFactory
  - [ ] \_02\_CreateStandardWordPuzzle_ShouldRandomlyPickAWordFromTheDictionaryAndCreateAStandardWordPuzzle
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
| Backend URL         | http://{host}:{port}/api/Game/my-scheduled-games       |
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
| Script              | Als speler open ik één van de voor mij aangemaakt vanuit de waiting room. Aan de hand van het gameId worden alle gegevens van het spel opgehaald uit de backend. De speler krijgt de reeds onthulde letters van het te raden woord te zien.|
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - De speler kan ik de details van een spel openen.<br/> - Als speler zie ik de reeds onthulde letters.|
| Backend URL         | http://{host}:{port}/api/Game/{gameId}       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- GameServiceTests
  - [ ] \_02\_GetById\_ShouldUseTheRepository

### <a name="story7">User story 7</a>

#### Beschrijving

| Story ID            | 7                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler kan ik het woord raden als het mijn beurt is.   |
| Screen              | Game screen                                            |
| Type                | Frontend en backend                                          |
| Script              | Als speler zie ik duidelijk of het mijn beurt is om het woord te raden. Ik kan een woord intypen en het versturen naar de backend voor controle.  Dan is ik één van de voor mij aangemaakt vanuit de waiting room. Aan de hand van het gameId worden alle gegevens van het spel opgehaald uit de backend. De speler krijgt de reeds onthulde letters van het te raden woord te zien.|
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Als het mijn beurt is kan ik een een antwoord intypen en doorsturen.<br/> - Als speler zie ik de reeds onthulde letters.|
| Backend URL         | http://{host}:{port}/api/Game/{gameId}/submit-answer       |
| Frontend pagina's   | game.html<br/>js/game.js                   |

#### Backend testen
- WordGuessTests
     _01_Constructor_WordAndSolutionHaveDifferentLengths_ShouldThrowArgumentException
     _02_Constructor_ShouldSetWordPropertyCorrectly
     _03_Constructor_BasicCases_ShouldSetLetterMatchesCorrectly
     _04_Constructor_DuplicateLetterCases_ShouldSetLetterMatchesCorrectly

- GameServiceTests
  - [ ] \_03\_SubmitAnswer\_ShouldRetrieveTheGameAndSubmitTheAnswerOnIt
- GameTests
  - [ ] _03_SubmitAnswer_ItsNotThePlayersTurn_ShouldThrowApplicationException
     _04_SubmitAnswer_PuzzleIsFinished_ShouldThrowApplicationException
     _05_SubmitAnswer_ValidSubmission_ShouldKeepTurn
     _06_SubmitAnswer_SubmissionCausesLosingTurn_ShouldRevealAPartOfThePuzzleAndGiveTurnToOpponent
     _07_SubmitAnswer_SubmissionCausesPuzzleToFinish_ShouldRewardPlayerForSolvingThePuzzle



- StandardWordPuzzleTest
  - [ ]      _09_SubmitAnswer_IncorrectExistingWord_ShouldRegisterAGuessAndIndicateThatTheTurnIsNotLost
     _10_SubmitAnswer_AnswerInLowerCase_ShouldConvertAnswerToUpperCase
     _11_SubmitAnswer_LengthOfAnswerIsNotTheSameAsLengthOfSolution_ShouldNotRegisterAGuessAndIndicateThatTheTurnIsLost
     _12_SubmitAnswer_WordNotInDictionary_ShouldNotRegisterAGuessAndIndicateThatTheTurnIsLost
     _13_SubmitAnswer_Already4GuessesMade_AnswerIsAnIncorrectExistingWord_ShouldRegisterAFifthGuessAndIndicateThatTheTurnIsLost
     _14_SubmitAnswer_Already5GuessesMadeByOpponent_AnswerIsAnIncorrectExistingWord_ShouldRegisterASixthGuessAndKeepTheTurn
     _15_SubmitAnswer_ShouldRevealTheCorrectlyPositionedLetters



