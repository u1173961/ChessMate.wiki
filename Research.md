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

![pairwise comparison](http://elvenator.000webhostapp.com/storage/images/external/cm/image1.png)
 
This is implemented in Elo systems as the probability of player i beating player j being equal to player i’s current rating divided by the summed ratings of the players, where each rating is an exponential function of strength. Stanescu expresses this as:

![Stansecu pairwise comparison](http://elvenator.000webhostapp.com/storage/images/external/cm/image2.png)

with rating for player i: 

![player i rating](http://elvenator.000webhostapp.com/storage/images/external/cm/image3.png)

This is rewritten, for statistical purposes, using the logistic function, as:

![logistic function expression](http://elvenator.000webhostapp.com/storage/images/external/cm/image4.png)
 
where Scale is the difference in player skill (2011, p. 12). 
The Elo system is widely regarded as an acceptable means of assessing skill in various areas of competition. Pertinent to chess, however, Glickman questions the reliability of a player’s rating on initial assignment and after extended periods of inactivity. In proposed solution of this issue, standard deviation, dubbed Rating Deviation (RD) by Glickman, was introduced to the Elo system, as a measure of uncertainty. This addition forms the basis of the Glicko system (2011).
In this project, with the desire to include guest players in rated games, some measure of uncertainty is undoubtedly required. While the Glicko system doesn’t fully address concerns, it suits purposes more closely than Elo and is an appropriate choice for adoption; see Appendix B for formulae.
