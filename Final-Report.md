## Cover Page (centered):  
Poker Calculator <br>
CMSC 495 7981 Current Trends and Projects in Computer Science (2192) <br>
University of Maryland University College <br>
Yuko Takegoshi <br>
Thomas Corea <br>
Keith DeMoura <br>
Eli Cheek <br>
Robert Edwards <br>
Vanessa Redman <br>

***
## Table Contents
### 1. Overview <br>
1.1  Purpose and Scope <br>
1.2  Goals and Objectives <br>
1.3  Individual Contributions <br>
### 2. Project Plan <br>
### 3. Requirements Specification <br>
### 4. System Specification <br>
### 5. User's Guide <br>
### 6. Test Plan and Results <br>
### 7. Design and Alternate designs <br>
### 8. Development History <br>
### 9. Conclusions <br>

***
## 1 Overview
__Including summary of individual contributions__<br>
__(Primarily copied from original plan:)__<br>
### 1.1 Purpose and Scope<br>
Team 1 wants to create a poker calculator application that will assist professional poker players in making better decisions in the game; whether to raise, fold, or call. Tracking of probabilities and previous hands dealt. The application will compute the probability that the user has on winning.<br>
### 1.2 Goals and objectives<br>
The main objective is to give users the best decision in the blackjack or poker game.<br>
<br>
Project Goals:<br>
1.	Create a UI that displays the look of a playing card<br>
a.	Check boxes and drop down (number, suit)<br>
2.	Calculate on probability of each hand<br>
a.	Flop(3), Turn(1), River(1)<br>
3.	Diary entry of previous hand<br>
a.	Call fold, raise <br>
b.	Track how much is raised off each hand<br>
c.	Win Probability of each hand played<br>
4.	Create an application that functions as expected<br>
5.	Create an algorithm that can give the user the optimal recommendation(raise, fold, call) and the most precise probability on winning and losing.<br>
### 1.3  Individual Contributions (Summary) <br>
#### Project Manager: Yuko Takegoshi<br>
Role: Coordinated communications within group, coordinated communications outside group<br>
#### Phase 1 Lead	Keith Demoura<br>
Primary lead for Phase 1, made decisions for what requirements in phase 1 should become.<br>
#### Phase 2 Lead	Robert Edwards<br>
Role:  Primary lead for Phase 2, made decisions for what requirements in phase 2 should become.<br>
#### Phase 3 Lead:	Vanessa Redman<br>
Role:  Primary lead for Phase 3, made decisions for what requirements in phase 3 should become.<br>
#### Tech Member - Co-lead Phase 3	Eli Cheek<br>
Co-lead for Phase 3, since the hardest part of programming is the final 20% we had multiple people able to collaborate on this phase.<br>
#### Phase 4 Lead:	Thomas Corea<br>
Role:  Primary lead for Phase 4, made decisions for what requirements in phase 4 should become.<br>



<br>


***
### Project Plan

Team 1's plan consists of designing a poker probability calculator where the user is able to select different playing cards to calculate odds of winning. The team's original goal was to create a basic GUI that consists of multiple JComboxBoxes where the user can select different cards. The GUI would then take the cards and process them through a ranking system that populates a winning percentage on a table in the main GUI. <br>
<br>
As the weeks progressed and team discussed how the calculator should look and function and from these discussions the final product was designed. The team decided that a culmination of three JFrames would work best. First would be the welcome frame, this would introduce the user to what the primary function of the program was. The welcome frame displays a title of the project as well as the creators that developed it. The user will be able to click one of two JButtons, go to database or go to calculator. <br>
<br>
If the user selects the poker calculator button, the next JFrame will load onto the screen. At this point the user will be able to select how many players are at the poker table. This will allow the player panels to unlock so that the user can select the cards to calculate. Each player panel has four JComboBoxes, two are used to select the suit of the cards they want to select and the other two are used to select the numbers on the cards. This was broken into two separate drop down boxes so that the user does not have to scroll through many cards to find the one card they are looking for. Once the user has selected the cards they want for all players, the user should then add in the five additional cards in the middle of the table. These consist of three flop cards, one turn card and one river card. As the user starts to select cards within the player panels, the winning percentage will be displayed on the table to the left. This table will update as the user adds in the five additional table cards. At the end of the game, the winning percentages will be updated into the database so the user can review at a later time. The winning percentages are based off a poker probability chart and using that chart will help determine the outs. Thus, through ratio processing and converting that into percentages gives the user the winning probability. <br>
<br>
The database will be the tracking method for all previous games while the program stays open. At any point, the user can press the JButton labeled "poker database" to go to the database frame. This will be populated with all of the games that the user has played while the program is still running. The user can look over the database to see when the odds started to shift. This should give the user a better insight on how to play certain hands when playing in real life. From this frame, the user can go back to the poker calculator or delete a single game or clear the database. <br>

***
### Requirements Specification
 Hardware Specification:
The application will run on most MAC or PC hardware computer.Processor Speed: 1.6 GhzRam Requirement: 1GB 2.2 
Software Specification:<br>
<br>
The application will be created using Java JDK 8.0 or higher and supports Linux Mint, and Ubuntu, Windows 10 Os and Mac OSX High Sierra, and Mojave.

***
### User's Guide
Summary: <br>
In order for the Poker Calculator to run efficiently and effectively, the user needs to make sure all requirements listed above are in place before starting the program.<br>
<br>
Welcome Screen: <br>
The Welcome Screen is the home page for the Poker Calculator. Upon running the program, the welcome screen will be displayed. This is where the authors of the project, as well as the button directory are placed to navigate through the program. Clicking the "Go to Poker Calculator" button will bring you to the Poker table. This is where the user can enter in the cards selected for up to 8 players as well as the tables hand. Clicking on the "Go to Poker Database" button will bring you to the database of all stored games. Initially this will be blank as no hands have yet to be played. The database will store all games even after the program is closed.<br>
<br>
Poker Table: <br>
Adding/removing players to the game: <br>
In order to add players into the game, you must click on the "Add player" button in the player frame. This will add the player to the game and all cards for the players selected will be added to the database. If you choose to remove a player from the current game, press the "Remove player" button. This will remove the player from the current game and any cards that were previously entered will be reset. <br>
<br>
Adding cards to a players hand:<br>
In order to add cards to players hand, you must first add the player to the game. Once the player is added, you will have a total of four mini directories to select options from. Each card has two options that will need to be selected. First will be the card number and second is the cards suit. Each selection must be made in the same row, this is how the system will match card number with the corresponding suit. <br>
<br>
Adding cards to the table:<br>
The table is where the cards for the flop, turn and river cards are selected. The flop requires three cards to be chosen, these cards are listed from left to right. Just as with the players hand, each card has two selections that must be made for both card number and suit. The turn and river cards are just below the flop cards and only require one card entry each. These cards are not removable as every game of poker must incorporate all five cards in order to win. <br>
<br>
Add the current game to the database:<br>
Once all cards have been selected, the user must add the cards to the database. The database is where all of the previous games will be stored to be viewed at a later time. Once all cards are added to the game, which includes all players cards and table cards, the user can press the "Save to Database" button. This will take all of the information from the game and store it to the database. At this point you can either select new cards or clear the table for a new game.<br>
<br>
Starting a new game:<br>
Once all information has been added to the database, you can select new cards with the same amount of players or you can press the "Clear Form" button. The clear form button will reset the game. This allows for the ability to reset all cards and players with one click of a button instead of having to click remove on all players or reset all the table cards by hand. This will not erase any data that has been saved in the database, it will only reset the table for a new game.<br>
<br>
Poker Database:<br>
Understanding the database:<br>
When a game is saved to the database, all of the components of that game will be saved. A table will display the date of when the game was saved to the database, as well of the three flop cards, turn card and river card. The two buttons at the end are clickable ad will perform one of two functions. The "view details" button will bring up an additional window that shows the details of the hand selected and the "delete" button will ask if you would like to delete the hand selected. The table will be listed in descending order so that the newest entry will be at the top of the list.<br>
<br>
Viewing the details of a game:<br>
When viewing the details of a game, a six column table will display. Each row of the table represents a player that was active during the game. The number displayed in each of these columns gives the win percentage at each phase of the game. Hand will display the win percentage at the time of just the hand, these do not include the five table cards. The flop, turn and river cards will show which cards were selected for the table cards. The win percentage will also change as the stages progress from the hand, flop, turn and river card.<br>
<br>
Deleting an entry from the database:<br>
If you find that one of the entries that was calculated was entered incorrectly, the delete button on the far right will erase the entry from the database. This will produce a JOptionsPane and ask if you want to delete this entry from the database. If "No" is selected, you will be brought back to the database screen. If "Yes" is selected the entry will be removed from the database. If an entry is removed, it cannot be recovered and must be entered back in.
***
### Test Plan and Results

***
### Design and Alternate Design
Entity Relationship Model: <br>
![EMR](https://imgur.com/M8JWfiF)
<br>
This is the ERM of our teams design flow. The ERM displays how the different entities of the program communicate with each other.
<br>
<br>
DB Model: <br>
![DB Model](https://imgur.com/C1nedcP)
<br>
The database will be an embedded HyperSQL database, connected to the application through JDBC.
<br>
<br>
Class Diagram: <br>
![Updated UML Diagram](https://imgur.com/RxOAX5r)
<br>
The class diagram was updated for accuracy to the most recent program
<br>
<br>
User Test Flow:<br>
![User Test Flow Diagrams](https://imgur.com/dKBCOT0)
<br>
These user test flows were developed during the design of the program. The first test flow shows how a user can add cards to their game. The second image shows how to clear a hand and start over. This test case was chosen as not an item to implement since the team decided to use two JComboBoxes instead of confirming a card to implement into the hand. This decision added more user control and allowed the user to not have to start from scratch. The third image shows how the user can delete a single history item that was placed within the database.
<br>




***
### Development History
Week 5 (Phase 1) Goals:<br>
(Keith DeMoura- Tech Lead)<br>
-Base calculations of probability<br>
-Forming of a basic GUI<br>
-String that produces name and number of the card within GUI<br>
<br>
The source code has been properly version controlled using GitHub. Pull Requests via GitHub are being used to notify all team members of changes to the program and require review before merging into the master branch. Since 17 April, we had 6 pull requests. All have been merged as of 4/21/19. <br>
<br>
The Github repository was started by Keith DeMoura and transferred to Yuko Takegoshi for administration. A series of initial commits included an initial Netbeans generated GUI (by Keith DeMoura, also later refactored by the same) and a HSQLDB database setup and connection (via JDBC) by Yuko Takegoshi.<br>
<br>
4/17/19. Yuko Takegoshi started the first pull request with a discussion on build management and using Maven as a build and dependency management tool. There were multiple discussions about IDE use as a part of this topic as well, including some Google Hangouts audio conversation on 12 April and 20 April. The PR was self-merged without review by Yuko Takegoshi using administrator privileges. 15 changes were made, most of which involved file structure changes to convert the original project to a Maven project. Outside of this first Pull Request, Yuko Takegoshi committed improvements to the JDBC database connections and a refactor to include a main driver class, as well as adding automated code style checking, JUnit unit testing, and improvements to the README to outline the project and development flow. <br>
<br>
4/20/19. Robert Edwards added files Card.java, Game.java, Hand.java, Player.java, Rank.java, Suit.java as Pull Request 3 (Pull Request 2 was a test). Yuko Takegoshi reviewed the files and requested changes to place the files in the directory /src/main/java/calculator, according to Maven structure conventions. The pull request was closed on 4/21.<br>
<br>
4/20/19. Thomas Corea added the scaffolding of probability algorithm class using Cards, Rank, and Suit classes. Yuko Takegoshi reviewed and directed the classes to be put in a package. The changes were added to the package calculator. The pull request was then successfully merged and closed.<br>
<br>
4/20/19. Eli Cheek reorganized the GUI to eliminate the generated code that had been created in Netbeans. There are still some repainting and resizing issues that need to be resolved. Files were also added to correct Main. Yuko Takegoshi reviewed and recommended a change to the import of StartCalculator.java.<br>
<br>
4/20/19. Google Hangouts Audio Meetup. A continuation of the IDE discussion was made here. A common IDE possibly needed to be determined to reduce the chance of errors with the integration with Maven (a software project management tool based on the Project Object Model (POM)). Although several team members have experience with Netbeans, Netbeans generated code does not build well in other environments, which caused issues amongst those who used other IDEs. The primary purpose of this meetup was continuity training of GitHub since several of the members of the team had little to no experience with GitHub. The discussion was led by Yuko Takegoshi.<br>
<br>
4/21/19. Robert Edwards added three files as a continuation of the classes added by Thomas Corea. The files added were Game.java, Hand.java, and Player.java. <br>
<br>
As of 4/21/19, the master branch contains 18 commits (including merge commits); the maven build succeeds, and all unit tests pass. However, checkstyle currently reports 1000+ style violation warnings. The creator of the Peer Review this week was Vanessa Redman, edited lightly for accuracy by Yuko Takegoshi.<br>
<br>
Week 6 (Phase 2) Goals (4/22/19 - 4/28/19): <br>
In the original Project Plan, this was going to be for creating a separate Blackjack algorithm. Eventually this changed to continue to work on the poker algorithms and to get the database working. This was discussed in the Slack application which was the primary mode of communication for the team. All phases after Phase 1 included "working on coding issues". Some of the other goals with the week included expanding the GUI functionality, adding functionality to the database queries and integrate them into classes. The tech lead for Phase 2 was Robert Edwards. <br>
<br>
Summary of work for Phase 2: <br>
Some members reporting getting compiling errors on 4/25. Keith DeMoura committed to work on the buttons for the GUI. Thomas Corea submitted a commit in GitHub on the "poker evaluation portion of the probability". On 4/26, Robert Edwards reported his progress on cleaning up the code in order to simplify additions to the GUI. Yuko Takegoshi reported on her intent to "expand the database connection class to wrap different kinds of SQL queries, and maybe start integrating them into classes that need them". Eli Cheek declared his goal of working on table sizing for the histories listing. Vanessa Redman assisted Thomas Corea in implementing the probability strategy based on a chart system. On 4/27, Thomas Corea reported creating the hand evaluation process with junit tests for each function, with the help of Vanessa Redman. A note was made by Yuko Takegoshi that error handling will have to be a revolving TODO. On 4/28, a resizing error was reported when running the program and adding a player.<br>
<br>
Pull Requests for Phase 2:<br>
As explained in Peer Review 2, the source code has been properly version controlled using GitHub. Pull Requests via GitHub are being used to notify all team members of changes to the program and require review before merging into the master branch. There were 8 different Pull Requests submitted for Week 6.<br>
<br>
Pull Request Summaries:<br>
4/25/19: Update PokerCalculator.java by Thomas Corea. <br>
One commit was submitted to file PokerCalculator.java. Yuko Takegoshi conducted the initial review and made suggestions to using the Google Java Style Guide, brace style, and Javadoc comments. The pull request was closed on 4/27.<br>
<br>
4/27/19: Poker Game by Robert Edwards. <br>
3 commits were submitted under this pull request, affecting a total of 54 files. Most of those file were the .jpg files of each card. Specifically, Robert "added a Deck class to simulate a deck of cards using a stack". A new GameMain class was also added to eventual merge with the current Game class. The game could now check for most poker hands, but additional checks needed to be created for a full house and straight flush. The line of code pointing to the the card directory was also needed as future change. Yuko Takegoshi acknowledged the additions but deferred review until after additional GUI functionality was implemented. The pull request was closed on 4/27.<br>
<br>
4/27/19: Edited GUI Frames by Keith DeMoura. <br>
One commit was submitted, affecting 11 file changes. Corrections were made to the GUI frames, including adding authors, sizing, and formatting, with a note that alignment of the Welcome Screen would be needed in the future. Yuko Takegoshi reviewed and approved the changes, merging the changes to master on 4/27.<br>
<br>
4/27/19: Added SQL query wrappers to DBConnection by Yuko Takegoshi. <br>
One commit was submitted, affecting 3 files. The changes included adding query wrappers to simplify executing SQL queries in the application. Specifically, these wrappers were for SELECT, INSERT, CREATE, UPDATE, and DELETE queries. The pull request was reviewed and approved by Eli Cheek. Yuko Takegoshi merged the changes with master on 4/28.<br>
<br>
4/27/19: Completed hand evaluation and testing completed by Thomas Corea. <br>
This pull request consisted of 5 commits involving two file changes. The hand evaluation process was completed, which will help with accurate percentages after the addition of the ratio chart. The Junit tests were also included showing the evaluation process is functional and accurate. Yuko Takegoshi reviewed and conflicts were discussed. Corrections were made by Thomas Corea on 4/27 and he closed the pull request on 5/4.<br>
<br>
4/27/19: Patch 1, conflicts removed by Thomas Corea. <br>
An additional pull request was completed for the conflict resolution needed from the previous pull request. This involved 4 commits, changing one file. Yuko Takegoshi reviewed and minor adjustments were made before it was merged with master on 4/28.<br>
<br>
4/27/19: GUI Sharpening by Eli Cheek. <br>
3 commits were submitted, changing 5 files. The GUI was modified to have two panels. One of the panels were for static control buttons, and the other was changed for viewing. These were reviewed, approved, and merged to master by Yuko Takegoshi on 4/28.<br>

4/28/19: GUI changes and Data saving by Eli Cheek. <br>
One commit was submitted to change 3 files. The Calculator Panel was reworked. Adding additional players was restricted to Combobox. Modifications to the diary entry method were made to in order to convert table data into strings. Code was added to the database, with a note that additional coding was needed for populating the history. Yuko Takegoshi reviewed the request and merged to the master, with suggestions for future adjustments.<br>
<br>
Week 7 (Phase 3) Goals (4/29 - 5/5):<br>
In the original project plan, Phase 3 was dedicated to putting everything together and dealing with editing issues. Vanessa Redman and Eli Cheek were co-Tech Leads for this phase because it was estimated the most work would be completed in this week. <br>
<br>
Summary of work for Phase 3:<br>
On 5/1, Eli Cheek identified work needed in the probability section and the database. He also suggested a different layout manager, such as Spring. Thomas Corea declared working on "setting up the probability percentages of winning by using the poker odds chart" provided by Vanessa Redman. Yuko Takegoshi suggested working on error handling with friendly error messaging and options for the user to escape. <br>
<br>
A question was raised about database connections/error catching and how to handle errors in an integrated database by Robert Edwards. Yuko Takegoshi explained that potential for SQLExceptions, such as data type mismatch and database transaction issues. Additional suggestions were made about error logging for debugging. It was re-iterated that error handling was needed everywhere. Robert Edwards volunteered to add error checking to DBConnection and card selecting. He also suggested the addition of a text file detailing timestamp, exception, and message. On 5/2, Robert Edwards updated the error handling discussion with a theory of using a Logger and file handler to print a log file for error checking. He was still working on an overwrite issue before submitting a pull request.<br>
<br>
Pull Requests for Phase 3:<br>
Two pull requests were submitted for Week 7.<br>
<br>
5/1/19: Database Integration into Classes by Yuko Takegoshi.<br>
4 commits were submitted, changing 9 files. Use of DbUtils was implemented for ease of use. Methods were added to Player, Game and Hand for getting and setting up the database. Additional modifications were made to update the code to style guide rules. Notes were made regarding missing functionality in places and the need for more testing and javadoc comments. Eli Cheek reviewed, approved, and merged the changes to master on 5/1.<br>
<br>
5/1/19: Basic Setup for Database Connections by Eli Cheek. <br>
This pull request was made referencing the previous database integration pull request. All of the data types were changed to work with the database changes from the previous pull request. Changes were also made to the Comboboxes to hold the enumerations of the the rank and suit classes. Two methods were created to handle the writing and reading of the database: "Writing:PokerPanel.addDiaryEntry(), Reading:PokerHistory.addData()". Yuko Takegoshi reviewed and commented on some style conflicts, and suggested some modifications, such as using data structures and loops. There was concern about the number of lines of code and the need to potentially consolidate and simplify. This pull request is currently still open.<br>
<br>
5/2/19: Integration of PokerChart Class to be used with Poker Evaluator class by Thomas Corea.<br>
This pull request includes 6 commits, changing 6 files. The PokerChart class has the most common poker odds in the game. "The poker calculator gets information from the user about its hand and community board and tries to then calculate the probability using outs, loss, and unknowns and turning it into a ratio and then converts that into a percentage which is our output. The Tostring method will have output, but must call calculations method to get it." Yuko Takegoshi reviewed the pull request and made some style suggestions as well as asked clarifying questions for additional adjustments that were necessary. A version conflict was also discovered, but later resolved. Yuko Takegoshi approved and merged to master on 5/9.<br>
<br>
Week 8 (Phase 4) Goals (5/6 - 5/12): This phase encompasses final testing before the submission of the finished projected. Thomas Corea was the tech lead for this phase. <br>
Summary of work for Phase 4:<br>
Robert Edwards worked on code to "actually read from the comboboxes and use the selections to point to a card" as well as created a PokerCalculator object for distinguishing hands. A review of previous pull requests was requested to guarantee that duplicate work was not being done. Discussions were started by Vanessa Redman on documentation requirements as well as Peer Review 3 and Final Report were created in the wiki portion of GitHub for shared and group editing capabilities. Required items were added to the Final Report as headers so as not to be forgotten. The details of the report was started by Vanessa Redman with early additions made by Keith DeMoura and Thomas Corea. Robert Edwards raised a questions about assigned values from the Comboboxes, which started a conversation about some possible conflicts with other classes.<br>
<br>
Pull Requests for Phase 4:<br>
5/9/19: Correcting Straight Flush Logic by Yuko Takegoshi.<br>
This pull request involves 1 commit, changing 2 files. The straight flush logic has been found to be incorrect. An error was found in which a straight and a flush was available, but not a straight flush.<br>
<br>
5/11/19: Variables setup, Layout Manager Changed by Eli Cheek. <br>
The PokerPanel was corrected to properly access the hand, game, player, rank, and suit classes. A note was made to check the correctness in the makeDiaryEntry() method accessing the database. An issue that uncovered with the hand constructor in the playerPanelFactory and the array of cards, as well as the need to look at the container holding the panel. The gridbadLayout manager was removed and changed to Spring. Yuko Takegoshi reviewed, approved, and merged the commit, affecting four changed files.<br>
<br>
5/11/19: Allow for saving games in the database by Yuko Takegoshi. <br>
A GUI refractor/redesign was requested to allow for the addition and removal of players. This was 3 commits to change 20 files. It corrected an issue with PokerPanel collecting game data, which fixed the saving to the database. Other notes of future work included error handling things like 0 players (which should not be possible) and some calculation functionality. Keith DeMoura reviewed and approved, with Robert Edwards also reviewing. Yuko Takegoshi merged to master on 5/12.<br>
<br>
5/12/19: Logger by Robert Edwards. <br>
A logger was added to the main Start class and the PokerPanel class. A logger was attempted to other classes but there were issues with "creating multiple log files with the same name when class constructors are called multiple times". The request involved 3 commits, changing 5 files. <br>
<br>
5/12/19: Make a button to clear the form by Yuko Takegoshi. <br>
This request involved a clear form that reset the form (previously it did not correctly reset the form). Additional refractoring was also made. This request was one commit with changes to one file. Robert Edwards reviewed and approved the pull request, with Yuko Takegoshi merging to master on 5/12.<br>
<br>
5/12/19: Populate the history panel with games and game details by Yuko Takegoshi. <br>
Additional adjustments, enabling the addition of players and cards, save games, and review games in the history panel. This pull request was 5 commits, changing 14 files. Keith DeMoura reviewed and Eli Cheek added two commits which updated the table column widths, and a change to the toString() for display name corrections. Yuko Takegoshi admin merged to master on 5/12.<br>
***
### Conclusions
including lessons learned, design strengths, limitations and suggestions for future improvement
- Each person should right a quick one paragraph conclusion so we have everyone's input. This can even be identical to the weekly discussion board from this week
<br>
Eli Cheek<br>
This project has been one of the most interesting that I have worked on. I have never worked within a group before and having to discuss the project with everyone was a very different way to go about development. I had originally had the idea that this would be something that was done on mostly though google hangouts and possibly using Github. I have used google hangouts and I had a baseline idea of how Github worked, but had only ever worked on it my own. This was the first time I got to see what all was involved in loading new work and seeing these merge conflicts have to get resolved. The only thing I would change is that I wish we had more time to get everything going. I also feel that remotely trying to work on a project has some difficulties that could be fixed by seeing a physical person asking them questions. I am thankful that the group I was with worked well together and all contributed to make it work. Our group leader was also great at pointing us in the direction that we needed to go and also gave great suggestions on what tools could help complete our tasks. <br>

<br>
Robert Edwards<br>
I gained a lot of valuable experience working on this project for the past 8 weeks. I knew very little about working with Github and Maven before this project. Luckily, we had a group member with a lot of experience with these tools and she was willing to answer questions about how they work (Thanks Yuko!). The thing that stuck with me the most from this course has been the importance of communication within a group. Simple misunderstandings quickly result in useless code, missed deadlines, and wasted time. One limitation I had personally was dealing with different ways of completing the same task and being comfortable enough to work with other people's code. For example, there were parts of the first GUI version created with layouts that I had very little experience with. In that case, it took me quite a while to figure out what each statement was doing and how to manipulate things. Overall, my only suggestion is to try and have at least one group member with some experience working in these kinds of situations. <br>

<br>
Keith DeMoura <br>
For me this has been one of the strangest courses I have take. I learned a lot from my classmates and I learned a lot about products that I could be using in the future such as Github and Maven. One of the big lessons that I have learned is is the fact that I like to work in an office around people. I found I got the most benefits from this class when the team held discussions. I like to talk to my team and hear what people have to say instead of trying to guess what someone is referring to. The project outline is also a learning experience for me as I have never gone as far indepth with my projects outline before starting a project. This really surprised me as I have never thought to create a user manual or create a UML diagram before starting my coding. I personally feel that this course could be improved if UMUC was to give students the ability to work on group projects before it came to the capstone. It felt odd trying to talk to someone about their coding process or going into someone else's code to alter it. I feel that this could have been a much more productive process if group projects were introduced earlier on in the UMUC course curriculum. <br>

<br>
Yuko Takegoshi<br>
"The Mythical Man-Month" truly does not lie. I've experienced the phenomenon in the past, but I was reminded of it again. Coordinating a group of people collectively attempting to work on a project without duplicating work or missing work is difficult at best. We were lax about tracking issues in a formal manner, instead operating on the assumption that as a small enough group we could communicate to each other who was working on what to work most efficiently. That was unfortunately not the case and we had cases of both duplicated work and missing functionality. I regret not using github issues or Trello or some other tool to track feature progress. We were definitely optimistic about what we could produce in 4 weeks, especially because the UMUC curriculum doesn't cover some of the skills required for this project, such as source control. Had there been smaller group projects throughout the curriculum, we may have struggled less with the challenges of working as a remote team. Working on a codebase with other people is a crucial skill to have as a developer, and it seems strange that the only experience people get is in their capstone, where it feels like a struggle. As for the codebase itself, we more or less were able to produce a very basic MVP, which I'm relieved about. There's definitely more work that could and should be done on it, such as better documentation, cleaner code, more testing, better error handling, more stability, better performance, more scalability, and more. Nevertheless, we as a group were able to build a working project so I feel that's something to be proud of.<br>
<br>
Thomas Corea<br>
I have gained a lot of experience in working in a group and collaborating. I learned the basics of Github and had alot of help from team mates in getting this project done. Also, I learned to use google hangout, github, and slacker as way to communicate and implement software projects. When our team were able to get together and discuss our issues, and goals I was able to have better direction and understanding of what was needed. Being able to work on a software project and to actually work as a team is something im proud of doing. <br>
<br>
Vanessa Redman<br>
The online working group was a wake up call to me.  The dynamic of a group project that is entirely virtual is quite different than one with a physical presence.  Whereas in the past I might have been annoyed at this construct (because I found it unrealistic), I realize this is how many working groups operate in the community, and there is little room for failure.  We must find ways to make these groups work because this is the future.  Much of what I consider to be my skills in a group environment are heavily drawn from body language and audience analysis-- things that I can't "see" in the same way through text or a phone call.  Finding ones place in a group when you are not a primary member (such as a non-coder) increases those challenges.  <br>
<br>