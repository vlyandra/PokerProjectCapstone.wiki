CMSC 495 Poker Project <br>
Peer Review 2 <br>
April 21, 2019 Meeting <br>
 <br>
Reviewers:<br>
Vanessa Redman<br>
Robert Edwards<br>
Thomas Corea<br>
Yuko Takegoshi<br>
Keith DeMoura<br>
Eli Cheek<br>
<br>
<br>
Peer Review Guidelines:<br>
<br>
The following are the Rules of Engagement given for the Peer Review:<br>
* Peer review means for you to have your team review the work product and submit recommendations on how the work product can be improved. You can also invite outside team members to participate in your peer reviews.<br>
* Peer reviews can be done interactively using Google Hangout or Skype, or they can be done via email coordination. The choice is up to the Team Lead on how they wish to conduct Peer Reviews.<br>
* Have each reviewer submit their comments to a single person on your team (e.g. Project Manager or Team Lead). This person becomes responsible for collecting the comments and consolidating them into a single document which can be shared with the person whose work is being reviewed (raw form is fine). This document is also the document that gets submitted for the Peer Review grade.<br>
* If the review was done verbally, have someone from the team capture the minutes or action items from the verbal review and submit it along with the Test Plan.<br>
<br>
Week 5 (Phase 1) Goals:<br>
(Keith DeMoura- Tech Lead)<br>
Base calculations of probability<br>
Forming of a basic GUI<br>
String that produces name and number of the card within GUI<br>
<br>
Pull Requests:<br>
<br>
The source code has been properly version controlled using GitHub.  Pull Requests via GitHub are being used to notify all team members of changes to the program and require review before merging into the master branch.  Since 17 April, we had 6 pull requests. All have been merged as of 4/21/19.<br>
<br>
The Github repository was started by Keith DeMoura and transferred to Yuko Takegoshi for administration. A series of initial commits included an initial Netbeans generated GUI (by Keith DeMoura, also later refactored by the same) and a HSQLDB database setup and connection (via JDBC) by Yuko Takegoshi.<br>
<br>
The following are the pull request summaries:<br>
<br>
4/17/19.  Yuko Takegoshi started the first pull request with a discussion on build management and using Maven as a build and dependency management tool. There were multiple discussions about IDE use as a part of this topic as well, including some Google Hangouts audio conversation on 12 April and 20 April. The PR was self-merged without review by Yuko Takegoshi using administrator privileges. 15 changes were made, most of which involved file structure changes to convert the original project to a Maven project. Outside of this first Pull Request, Yuko Takegoshi committed improvements to the JDBC database connections and a refactor to include a main driver class, as well as adding automated code style checking, JUnit unit testing, and improvements to the README to outline the project and development flow.<br>
<br>
4/20/19.  Robert Edwards added files Card.java, Game.java, Hand.java, Player.java, Rank.java, Suit.java as Pull Request 3 (Pull Request 2 was a test).  Yuko Takegoshi reviewed the files and requested changes to place the files in the directory /src/main/java/calculator, according to Maven structure conventions.  The pull request was closed on 4/21.<br>
<br>
4/20/19.  Thomas Corea added the scaffolding of probability algorithm class using Cards, Rank, and Suit classes.  Yuko Takegoshi reviewed and directed the classes to be put in a package.  The changes were added to the package calculator.  The pull request was then successfully merged and closed.<br>
<br>
4/20/19.  Eli Cheek reorganized the GUI to eliminate the generated code that had been created in Netbeans.  There are still some repainting and resizing issues that need to be resolved.  Files were also added to correct Main.  Yuko Takegoshi reviewed and recommended a change to the import of StartCalculator.java.<br>
<br>
4/20/19.  Google Hangouts Audio Meetup.  A continuation of the IDE discussion was made here.  A common IDE possibly needed to be determined to reduce the chance of errors with the integration with Maven (a software project management tool based on the Project Object Model (POM)).  Although several team members have experience with Netbeans, Netbeans generated code does not build well in other environments, which caused issues amongst those who used other IDEs. The primary purpose of this meetup was continuity training of GitHub since several of the members of the team had little to no experience with GitHub.  The discussion was led by Yuko Takegoshi.<br>
<br>
4/21/19.  Robert Edwards added three files as a continuation of the classes added by Thomas Corea.  The files added were Game.java, Hand.java, and Player.java. <br>
<br>
As of 4/21/19, the master branch contains 18 commits (including merge commits); the maven build succeeds, and all unit tests pass. However, checkstyle currently reports 1000+ style violation warnings.
The creator of the Peer Review this week was Vanessa Redman, edited lightly for accuracy by Yuko Takegoshi.
 

