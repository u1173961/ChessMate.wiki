# 3	Methodology/Analysis

## 3.1	Planning

### 3.1.1	Identification of required skills

The following skills have been identified as relevant to successful project completion. Knowledge/skills that were yet to be acquired were marked T.L. (To Learn), skills that needed improvement were marked T.D. (To Develop). Remaining skills were preexisting.

Preliminary Skills:-
Research abilities
oIdentify general requirements
oLocate appropriate resources
oExtract relevant/dismiss irrelevant information (T.D.)
Polling Abilities
oSurvey creation
oSurvey despatch
oInteraction with target audience (T.D.)
Planning Methods
oAssess/manage risk (T.D.)
oAssign priority/timescales to tasks
oAdhere to schedules or adapt when necessary

Design Skills:-
Conception
oDerive use cases from requirements
oStoryboarding
 Screens/navigation
oUML utilisation
Use case diagrams
Activity diagrams
Sequence diagrams
Class diagrams
Graphic Design
oBasic to modest familiarity with design software e.g. Adobe Photoshop (T.L.)

Development Skills:-
Knowledge of appropriate methodologies (T.D.)
oAspects of Extreme Programming
Iteration
Programming Languages (T.D.)
oPHP
oJavaScript
Animation using JQuery (T.L.)
oAjax
oMySQL
oHTML
oCSS
Twitter Bootstrap
Artificial Intelligence (T.L.)
oExisting chess engines
oGeneral theory

Documentation Skills (T.D.):-
Report Writing
oCollation of research
oPresentation
oUse of language
Evaluation
oAnalytical approach
oAssessment of accomplishment.

### 3.1.2	Task breakdown

![image](https://github.com/u1173961/ChessMate/assets/11053673/ae4433c4-50dd-4d2f-94f7-8adc61401fbd)

### 3.1.3	Ordered tasks
![image](https://github.com/u1173961/ChessMate/assets/11053673/827512ac-6354-45b9-b460-37d3e488929b)

## 3.2	Design Specification

### 3.2.1	MoSCoW 

M – MUST have this 
MSuitable Graphical User Interface
oSimple chess board 
Basic graphics & animation
Legal movement of pieces (according to standard chess)
Drag & Drop
Piece selection, square selection
oCross-platform compatibility
Browser independent (IE10+)
Responsive layout
Support for mobile devices
oMembers area
Accessible with valid login credentials
MMechanism to search/match competitors with games
MComputer opponent for when no match is found (open source at min.)
MAbility to host chess games without error
oAdherence to standard chess rules
oNetwork
Dropped connections handled
oFair-play monitoring e.g. abandoning game, without conclusion 
MUser Management
oGuest/Member accounts with appropriate privileges
Ability to change/reset details
oRating calculation (Glicko-2) and tracking
oDatabase storage (MySQL)




S – Should have this (if at all possible) 
SSophisticated GUI
oIntermediate chess board 
Improved graphics, smoother animation
Identification of possible moves i.e. highlighted paths on board 
Resizable board
SCustomisable matches
oGame length (default 10 min. per player)
oRating level of opponent within range
SText-based communication between opponents
oPrevention of abusive language/offensive topics
SOriginal characteristics to the computer opponent

C – Could have this (if not affecting anything else) 
CAbility to invite specific opponent e.g. by email
CAbility to review games, move by move
CCompletely original computer opponent
CAnalysis of play: strengths, weaknesses etc.

W – Won’t have this time (but would like in future) 
WCommercial standard GUI
oCustomisable interface
Themes
Layout
oHigh standard chess board
Professional graphics
Choice of board & pieces
WAbility to observe games being played by others
WHighly advanced, original, computer opponent
oAbility to learn from human opponent i.e. imitate a real player.

### 3.2.2	Use cases
![image](https://github.com/u1173961/ChessMate/assets/11053673/663f1bab-6525-4d64-afc4-9b9f4161cc63)

### 3.2.3	Entity Relationships 
![image](https://github.com/u1173961/ChessMate/assets/11053673/0997ef3d-170d-4913-a84a-de0bac12612a)

### 3.2.4	Program operation
![image](https://github.com/u1173961/ChessMate/assets/11053673/b6e7b199-17da-4385-8205-04d58d2140f8)

### 3.2.5	Site navigation

On navigation to the website, visitors will be confronted with a basic login screen allowing access as a guest or member.

Entry Point

![image](https://github.com/u1173961/ChessMate/assets/11053673/d0a565f7-95e2-4c51-97ab-db8143099f11)

Main Screen

Once logged in, as a guest or member, visitors will be directed to the Main screen where a game of chess can be commenced.

![image](https://github.com/u1173961/ChessMate/assets/11053673/2bf8d354-d9f8-401e-b04c-657e09406698)

## 3.3	Development

### 3.3.1	Classes

![image](https://github.com/u1173961/ChessMate/assets/11053673/22c26965-525a-46d0-9e56-e0edaa67315f)
![image](https://github.com/u1173961/ChessMate/assets/11053673/c28af179-7986-45dd-9d6c-318962dfb637)
![image](https://github.com/u1173961/ChessMate/assets/11053673/cfb9c19d-8bfe-4006-bf65-d0cfcd95025e)
![image](https://github.com/u1173961/ChessMate/assets/11053673/3e409664-b6f4-45e8-9030-f1b409322a74)
![image](https://github.com/u1173961/ChessMate/assets/11053673/42011d07-d693-4eaf-9825-e5303660fad1)
![image](https://github.com/u1173961/ChessMate/assets/11053673/ad84553d-89c3-4d9b-971f-aacc1f98d79d)

### 3.3.2	Implementation

Relevant source code is split into two bundles, AppBundle and UserBundle, located within ChessMate/src/CM.

Project development has been reasonably well structured, utilising Agile techniques to progress iteratively. Sprints/time-boxes have been set at one week, to coincide with project supervisor meetings. This has allowed regular assessment of status, ensuring development did not stray irrevocably.
All work has been maintained under version control, using a GitHub repository, with regular commits to track changes (see Appendix C). This has proved useful on occasions, when implemented features have required modification or withdrawal e.g. experimentations with WebSockets, AI, etc.
Initial stages of development required foundational infrastructure design, utilising a third party library, FOSUserBundle, to create the user access system i.e. login, registration, password reset, etc. While crucial to the system, this functionality required little developer intervention and will not be discussed in detail. What did require development, however, was a system for including guest accounts in general play. This was achieved by creating Guest accounts on demand, with an average rating. An event listener tracks user requests, identifying periods of inactivity; if a Guest account is inactive for ten minutes, it is made available to new users. This same system is used to determine fair play violations i.e. disconnection midgame.
Following iterations were focussed on implementing a working chess board with validation on movement. The board is composed of divisions (divs), styled with CSS, as are the game pieces, displayed as Unicode characters. Original plans had led to the creation of crudely designed images for pieces, with the intention of future improvement; this idea was discarded after quality comparison with Unicode.
Once board aesthetics were complete, with some time spared from piece design, the issue of animation was approached. Following research into available techniques (see section 2.3.2), a single sprint was allocated to the task of implementing valid movement. With steady work, throughout the iteration, ninety percent of validation checks were completed, the missing ten percent concerned with game over checks i.e. checkmate/stalemate. With other tasks impending, this was deemed an acceptable state for the sprint’s end.
At this point, the current validation implementation was client-side, written in JavaScript, and thought was given to preventing foul play. With modern tools, such as Firebug, client-side scripts can be manipulated with minimal knowledge or expertise. Initial thoughts were to validate moves server-side, in addition to client-side, but this seemed an unnecessary drain on server resources. With consideration of increased traffic it was decided that all heavy lifting should be done client-side when possible. This led to developing a model where moves are jointly validated by both players, on despatch and receipt, with the server only invoked in the event of disagreement. In such cases, hopefully rare, the server assesses the last move to identify the cheat. As challenges to validity are always made by the player receiving the move, if the move was valid, the challenger has cheated, if invalid, the mover has cheated. This leads to immediate game abandonment, with victory granted to the innocent party. Full implementation of this feature consumed several sprints, with contemplation over best practise.
The next significant task was a mechanism for searching/matching games based on specified criteria. This led to some concerns over occurrences where a player may cancel a search after it has been matched. While impossible to remove completely, this issue is semi-resolvable by introducing an additional ‘joining’ stage to the process, prior to starting a game. The ability to ‘relax’ search parameters was also introduced, in case a match cannot be found.
 Middle stages of the project were centred on in-game communication, specifically move-transportation and the requirement of a chat-box. With much indecision over the suitability of Ajax (see section 2.3.3), significant tangential research was conducted. Ultimately, long polling techniques were implemented, with a single ‘listener’ awaiting new data. This is far from ideal, with conceivable situations where a chat message may delay move retrieval. Unfortunately, attempts to integrate alternate solutions raised more problems than they solved.
Increased delays in communication, unsurprisingly, present synchronisation issues, particularly concerning game timing. Each player has countdown clocks, tracking own and opponent time, while the server maintains actual player times in the database. Player clocks could be synchronised by delaying commencements, in relation to server time, but such delays are detrimental to game experience. The chosen, though imperfect, alternative is to increase/decrease timer speeds based on server times provided with responses.
In concurrence with resolving synchronisation issues, peripheral requirements were addressed; game-over checks were completed and the Glicko rating system was implemented (see Appendix B). Derived algorithms are located in the User class.
The final significant challenge was implementation of the computer opponent. Following the decision to use open source software (see section 2.3.4), Stockfish was added to the project, client-side to offset server load.

### 3.3.3	Testing

Originally intended to drive production, testing ultimately took a backseat to development. Unit tests are reasonably complete, passing for all significant functionality (see Appendix D) and implemented for client & server code using QUnit and PHPUnit. Acceptance testing has suffered greater neglect, with no automated aspects.
Despite lack of behavioural tests, product reliability is reasonably assured, having undergone a minimum of thirty hours manual testing. Hundreds of game variations have been played to completion, highlighting many bugs in the progress. To date, all known issues have been resolved.
Although the product should be compatible with mobile devices, testing has been limited to PC access. Firefox provides developer tools to test responsive layouts, simulating various size viewports; display has been tested using such tools (see Appendix E) but functionality has not been trialled on actual devices.

## 3.4	Product Evaluation

### 3.4.1	Client based

From the virtual client’s perspective, with minimal demands on functionality, the developed product meets/exceeds expectations. The layout is relatively user friendly and should be accessible to all; there are possible concerns with mobile compatibility but the product is primarily intended for PC use.
Guest members are included in all main functionality and, of course, there is no advertisement.

### 3.4.2	User based

End user evaluation has been sought from several forums with design of a questionnaire rating features (see Appendix F). Despite best efforts to engage the online chess community, not a single user has offered feedback on the deployed application. While obviously very disappointing, evaluation will be attempted based on personal user experiences.
Site navigation and layout are acceptable in general but display on mobile devices is not perfect. Drag- and-drop piece movement works well but point-and-click occasionally falters. This is due to misinterpretation of the move, as an attempt to drag, and could be resolved by reducing sensitivity.
Game searches generally work well, with accessible controls to relax parameters, play the computer or cancel altogether. An improved implementation may automatically relax parameters or resort to the computer, if no match is found within a set time.
The chess board is generic in appearance. Game pieces are displayed neatly but there is nothing novel about the design. High resolution images would likely attract more attention.
During game-play, timers do not progress consistently; this is not immediately apparent but does expose itself on occasion. The ability to disable/enable chat is useful, with past preference remembered.
Play against the computer opponent is adequate with suitable controls for difficulty and choosing side. Unfortunately, difficulty controls lack significance only affecting search depth. In general, the computer moves too quickly, removing any illusion of playing a real opponent. In contrast, at increased difficulty/search-depth, response is unacceptably slow.

### 3.4.3	Overall

On the surface, the finished product meets expectations, and could be deemed successful, but without evaluation by end users, it is difficult to determine true significance.
In relation to the original specification, a reasonable proportion of MoSCoW requirements have been fulfilled, including all ‘Musts’. All significant ‘Shoulds’ have also been met, with the exception of originality to the computer opponent; this was accepted as beyond project scope. 
Although adequate, the GUI cannot be described as sophisticated, and the board is not resizable, but such shortcomings do not detract greatly from usability. 
Unfortunately, no ‘Could’ requirements have been satisfied, with time constraints impeding development, but excepting AI, all should be implementable in future. The ability to review games and analyse play should be achievable with an additional sprint each whereas the ability to invite players by email could be implemented in a day.

### 3.4.4	Conclusions

The product satisfies all basic requirements but does not particularly excel in any areas. Development to a commercially competitive standard may be an unrealistic demand for a single developer under given time constraints. 
The most significant concern is simulation of real-time when communicating moves; HTTP based solutions have serious shortcomings, being half-duplex. Although the WebSocket protocol is still under development, the performance boosts it creates expose deficiencies of Ajax. To raise the product to highest standards, more modern techniques should be applied.