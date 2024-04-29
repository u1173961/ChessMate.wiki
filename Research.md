# 2	Foundational Research

## 2.1	Strategy

The problem brief, in essence, is a simple matter of creating an application to host chess games. It is not a unique concept; it has been developed uniquely but many similar systems pre-exist. With this in mind, currently available software has been evaluated, common factors identified and desirable functionality determined. This functionality has been cross-referenced with public opinion ensuring design efforts are appropriately focused. This has been achieved through investigation and experimentation, supported with the aid of Google.
Required research for this project can be loosely categorized as ‘Concept based’, regarding background/context, or ‘Technical’ concerned with system operation. W3Techs has allowed insight into technologies used by competition.
Technical research has various practical aspects, requiring experimentation with technologies e.g. animation, AI, etc. Such areas are also academic, with many journals available on relevant issues.
All academic research has been initially attempted via the university library and Summon tool but a portion of concept research has required more general internet searches. As standard, sources have been assessed for reliability/validity with some lenience toward less academic areas e.g. non-functional requirements.

## 2.2	Concept Design

### 2.2.1	User requirements

As previously mentioned (see section 1.3.2), initial requirements have been extrapolated from the perspective of a virtual client and, as such, have degrees of speculation. 
The chess community and their opinions have been sought in forums hosted either by their preferred sites (Chess.com has the majority of members in excess of ten million) or from more independent sources such as chessforums.org and chessworld.net. Unfortunately, many of the prominent chess forums are no longer open to registration or require premium membership to post topics; the aforementioned independent forums are only useful for gathering opinion on already mooted issues.
For the forums that do allow posts from standard members, a survey regarding user-requirements (see Appendix A) has been compiled using SurveyMonkey.com. Mass polling of the chess community has been attempted on several forums but substantial response data has not been received. Due partly to forum restrictions, desired levels of involvement have not been reached. 
In replacement, existing forum topics have been studied to gauge public opinion. It is apparent that online chess players gravitate towards user-friendly software, with an amicable community of opponents/players (“What are some of the best sites to play chess”, 2012).

### 2.2.2	Ratings systems

In competitive areas, professional or sporting, the ability to track and compare performance is critical to skill development; it is difficult to move forward without knowing where one stands. Such knowledge is of particular use when deeming suitability of opponents, most so when expressed quantitatively.
This applies greatly to the game of chess and, having many ardent advocates, a lot of time and effort has been invested in defining and improving methods for classification. Among the most significant, is the Elo system, developed by Hungarian-American physicist Arpad Elo (Ross, 2007). This system has been adapted many times since its inception in 1959 and is itself based around earlier principles/models. The Bradley-Terry probability model has most relevance offering a means to estimate outcomes from pair-wise comparisons:

![image](https://github.com/u1173961/ChessMate/assets/11053673/19cfe7ea-cd83-4434-b537-dcb0b4679a4b)

 
This is implemented in Elo systems as the probability of player i beating player j being equal to player i’s current rating divided by the summed ratings of the players, where each rating is an exponential function of strength. Stanescu expresses this as:

![Stansecu pairwise comparison](http://elvenator.000webhostapp.com/storage/images/external/cm/image2.png)

with rating for player i: 

![player i rating](http://elvenator.000webhostapp.com/storage/images/external/cm/image3.png)

This is rewritten, for statistical purposes, using the logistic function, as:

![logistic function expression](http://elvenator.000webhostapp.com/storage/images/external/cm/image4.png)
 
where Scale is the difference in player skill (2011, p. 12). 
The Elo system is widely regarded as an acceptable means of assessing skill in various areas of competition. Pertinent to chess, however, Glickman questions the reliability of a player’s rating on initial assignment and after extended periods of inactivity. In proposed solution of this issue, standard deviation, dubbed Rating Deviation (RD) by Glickman, was introduced to the Elo system, as a measure of uncertainty. This addition forms the basis of the Glicko system (2011).
In this project, with the desire to include guest players in rated games, some measure of uncertainty is undoubtedly required. While the Glicko system doesn’t fully address concerns, it suits purposes more closely than Elo and is an appropriate choice for adoption; see Appendix B for formulae.

## 2.3	Technical/Practical

### 2.3.1	Available tools/technologies

Many factors must be considered when selecting appropriate technologies for software development. Professor Spinellis lists programmer productivity, maintainability, efficiency, portability and tool support, of most importance when choosing a programming language (2006, p. 62-63). For this specific project, with many unfamiliar areas, support of tools and technologies has utmost benefit. Prevalence based selection of technologies ensures maximization of support and guarantees readily available assistance e.g. comprehensive documentation, expert advice, etc.
Decisions over optimal technologies have been preliminarily guided by observing choices made by similar solutions: Chess.com, ChessCube.com, ChessAnyTime.com, etc. but determined, ultimately, with research into prevailing trends that suit requirements. This combination has led to the selection of PHP, JavaScript, Ajax, HTML, CSS and MySQL, for use within this project.
Unsurprisingly, there is a strong correlation between predominant technologies and the tools in use by dominant solutions. According to studies by W3Techs (2014), the source for all statistics in this section, PHP is the most common server-side framework, used by 82% of websites, and JavaScript is the most popular client-side language, used by 88% of sites. Many leading online chess providers, including the abovementioned, rely primarily on these two languages with particular use of jQuery, an extension to JavaScript. ChessCube.com utilises Flash in conjunction with JavaScript, improving animations, but this is contrary to trends, used by a mere 12.4% of all websites. With lesser aesthetical demands for this project, JavaScript will suffice to handle animations, as is the case with Chess.com and ChessAnyTime.com. 
All code will be developed using the Eclipse PHP Development Tools IDE under the Symfony2 framework; EGit will be used for version control. With countless similar tools of equal value/validity, these technologies have been accepted based on past experience.
In addition to storing user details and ratings, a database will be required for maintaining a restorable game state, in case a user is disconnected or reloads the page. To minimise time consumption, database communication will be achieved using an Object Relational Mapper. Doctrine2 performs this function, working well with Symfony2. 
In the event of commercial deployment, MySQL may not be an optimal choice with performance known to degrade under greatly increased workloads. In such cases, Bovenzi demonstrates that service rate, service time, and connection latency can diminish unexpectedly (2012, p. 213-218). Among alternatives, NoSQL databases have been shown to address such problems but not without some issues. Nahemen highlights the advantages of NoSQL compared to MySQL but also identifies pitfalls in complexity, reliability, consistency and unfamiliarity (2013, p. 2304-2305). In order to avoid such complications, and as usage should not reach critical levels, MySQL is adequate for this project and will suffice.
Due to pre-existing familiarity and a lack of significant, competitive alternatives, secondary features will be facilitated with CSS (90% usage) for styling and HTML (58.3% usage) as a markup language.

### 2.3.2	Means of animation

Research into JavaScript based animation techniques leads immediately to jQuery UI, a set of user interface interactions, effects, widgets and themes, built on top of jQuery. Determining useful components of jQuery UI has only been possible through practical investigation of provided functionality, while consulting online documentation.
This approach has led to identification of two significant functions, Draggable and Droppable, which, used in conjunction, meet all requirements. HTML elements, such as divisions (divs), can be dragged between locations with constraints added for validation. This can be applied to a chess board composed of divs for squares and pieces. If the target square is not valid for the moved piece, the position is reverted smoothly. This handles drag & drop functionality.
The Draggable interface also allows programmatic specification of an element’s position, providing a means to accommodate point & click functionality. Animation is akin to position being reverted: smooth and consistent. 

### 2.3.3	Move communication

The decision to develop the project as a web application raises a dilemma concerning communication between remote users. HTTP only offers half-duplex transmission, preventing simultaneous communications, and specifies that interactions must be initiated by the client, following a request-response pattern. These two issues cause significant delays when trying to implement real-time functionality.
A number of techniques have been developed to combat such problems but, historically, solutions have been limited. In recent years, better techniques have emerged, most notably the WebSocket protocol. Pimentel provides a concise overview, describing WebSockets as enabling “full-duplex communication between client and remote host over a single TCP socket” but also states that “The WebSocket API is currently a working draft” (2012, p. 46). In the three years since these observations, WebSockets have developed greatly but are still not compatible with a significant number of older browsers (Deveria, 2015). While on the verge of being an ideal solution, concerns over compatibility and stability discourage implementation of the WebSocket protocol. A primary demand of the product is accessibility, diminished if browser support is denied. 
A traditional method, for simulating server-to-client communication, follows the Comet model and includes a technique known as long polling. Repeated Ajax calls, with extended timeouts, can be made to the server, with data only returned when available (Carbou, 2011). This method is inferior to more modern techniques and quickly becoming obsolete; it is however fully compatible with current browsers and can be implemented without concern. 
In order to reduce delays in communication of moves, posted data size and server response time must be minimised. By validating moves with both clients/players, and only invoking the server in the event of disagreement, a substantial portion of work is removed from the request-response cycle; this has the added benefit of reducing server load. Size of posted data can be optimised in a number of ways; the most conventional for a chess program is to use Forsyth-Edwards Notation (FEN) (Petzke, 2013).
FEN condenses the board state into a string representation requiring a maximum of 340 bytes to transport e.g. “rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1”.

### 2.3.4	Artificial Intelligence

The project should include an adept computer opponent, ideally developed uniquely. With proper investigation, it is clear that this is beyond project scope (Rasskin-Gutman & Klosky, 2009, p. 85-168). 
A relatively simple algorithm could be implemented to determine appropriate moves e.g. a best-first combination of a minimax search and alpha-beta pruning (Korf, 1996, p. 300-326), but without substantial time and effort, sophistication would suffer.
Under existing constraints, the most sensible way to include a capable computer opponent is to rely on open source solutions, already developed to high standards. Of available systems, Stockfish is regarded most highly (Hartmann, 2014). As with all prominent chess engines, Stockfish can be invoked using the standard Universal Chess Interface (UCI) protocol (Kahlen, 2004). Observation of UCI conventions, when implementing the computer opponent, allows for the possibility of seamlessly integrating a range of chess engines, should the impulse/impetus arise in future. 
There are several Emscripten powered JavaScript ports of Stockfish available under General Public License; the version provided by exoticorn (2014) has been implemented for this project. 
 
## 2.4	Development strategies

Due to the project’s nature, consideration of development strategies has been limited to Agile methodologies. No single strategy fully suits/matches sensibilities but the benefits of several are recognised. Moniruzzaman and Hossain provide a detailed analysis of available techniques (2013). 
In specific, Extreme Programming is particularly attractive but certain aspects cannot be utilised. Guidelines such as pair-programming and end-user input will not be strictly observed but practices such as expedient design i.e. creating the simplest solution and refactoring over iterations, will be adhered to. Best efforts will also be made to adopt a test-driven approach.