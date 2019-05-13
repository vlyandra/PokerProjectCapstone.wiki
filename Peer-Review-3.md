# CMSC 495 Poker Project <br>
## Peer Review 3 <br>
## May 12, 2019 Meeting <br>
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
Week 6 (Phase 2) Goals (4/22/19 - 4/28/19): <br>
In the original Project Plan, this was going to be for creating a separate Blackjack algorithm.  Eventually this changed to continue to work on the poker algorithms and to get the database working.  This was discussed in the Slack application which was the primary mode of communication for the team.  All phases after Phase 1 included "working on coding issues".  Some of the other goals with the week included expanding the GUI functionality, adding functionality to the database queries and integrate them into classes.  The tech lead for Phase 2 was Robert Edwards.  <br>
<br>
Summary of work for Phase 2: <br>
Some members reporting getting compiling errors on 4/25. Keith DeMoura committed to work on the buttons for the GUI.  Thomas Corea submitted a commit in GitHub on the "poker evaluation portion of the probability".  On 4/26, Robert Edwards reported his progress on cleaning up the code in order to simplify additions to the GUI.  Yuko Takegoshi reported on her intent to "expand the database connection class to wrap different kinds of SQL queries, and maybe start integrating them into classes that need them".  Eli Cheek declared his goal of working on table sizing for the histories listing.  Vanessa Redman assisted Thomas Corea in implementing the probability strategy based on a chart system. On 4/27, Thomas Corea reported creating the hand evaluation process with junit tests for each function, with the help of Vanessa Redman.  A note was made by Yuko Takegoshi that error handling will have to be a revolving TODO.  On 4/28, a resizing error was reported when running the program and adding a player.<br>
<br>
Pull Requests for Phase 2:<br>
As explained in Peer Review 2, the source code has been properly version controlled using GitHub. Pull Requests via GitHub are being used to notify all team members of changes to the program and require review before merging into the master branch.  There were 8 different Pull Requests submitted for Week 6.<br>
<br>
Pull Request Summaries:<br>
4/25/19:  Update PokerCalculator.java by Thomas Corea.  <br>
One commit was submitted to file PokerCalculator.java.  Yuko Takegoshi conducted the initial review and made suggestions to using the Google Java Style Guide, brace style, and Javadoc comments.  The pull request was closed on 4/27.<br>
<br>
4/27/19:  Poker Game by Robert Edwards.  <br>
3 commits were submitted under this pull request, affecting a total of 54 files.  Most of those file were the .jpg files of each card.  Specifically, Robert "added a Deck class to simulate a deck of cards using a stack".  A new GameMain class was also added to eventual merge with the current Game class.  The game could now check for most poker hands, but additional checks needed to be created for a full house and straight flush.  The line of code pointing to the the card directory was also needed as future change.  Yuko Takegoshi acknowledged the additions but deferred review until after additional GUI functionality was implemented.  The pull request was closed on 4/27.<br>
<br>
4/27/19:  Edited GUI Frames by Keith DeMoura.  <br>
One commit was submitted, affecting 11 file changes.  Corrections were made to the GUI frames, including adding authors, sizing, and formatting, with a note that alignment of the Welcome Screen would be needed in the future.  Yuko Takegoshi reviewed and approved the changes, merging the changes to master on 4/27.<br>
<br>
4/27/19:  Added SQL query wrappers to DBConnection by Yuko Takegoshi.  <br>
One commit was submitted, affecting 3 files.  The changes included adding query wrappers to simplify executing SQL queries in the application.  Specifically, these wrappers were for SELECT, INSERT, CREATE, UPDATE, and DELETE queries.  The pull request was reviewed and approved by Eli Cheek.  Yuko Takegoshi merged the changes with master on 4/28.<br>
<br>
4/27/19:  Completed hand evaluation and testing completed by Thomas Corea.  <br>
This pull request consisted of 5 commits involving two file changes.  The hand evaluation process was completed, which will help with accurate percentages after the addition of the ratio chart.  The Junit tests were also included showing the evaluation process is functional and accurate.  Yuko Takegoshi reviewed and conflicts were discussed.  Corrections were made by Thomas Corea on 4/27 and he closed the pull request on 5/4.<br>
<br>
4/27/19:  Patch 1, conflicts removed by Thomas Corea.  <br>
An additional pull request was completed for the conflict resolution needed from the previous pull request.  This involved 4 commits, changing one file.  Yuko Takegoshi reviewed and minor adjustments were made before it was merged with master on 4/28.<br>
<br>
4/27/19:  GUI Sharpening by Eli Cheek.  <br>
3 commits were submitted, changing 5 files.  The GUI was modified to have two panels.  One of the panels were for static control buttons, and the other was changed for viewing.  These were reviewed, approved, and merged to master by Yuko Takegoshi on 4/28.<br>
<br>
4/28/19:  GUI changes and Data saving by Eli Cheek.  <br>
One commit was submitted to change 3 files.  The Calculator Panel was reworked.  Adding additional players was restricted to Combobox.  Modifications to the diary entry method were made to in order to convert table data into strings.  Code was added to the database, with a note that additional coding was needed for populating the history.  Yuko Takegoshi reviewed the request and merged to the master, with suggestions for future adjustments.<br>
<br>
Week 7 (Phase 3) Goals (4/29 - 5/5):<br>
In the original project plan, Phase 3 was dedicated to putting everything together and dealing with editing issues.  Vanessa Redman and Eli Cheek were co-Tech Leads for this phase because it was estimated the most work would be completed in this week.  <br>
<br>
Summary of work for Phase 3:<br>
On 5/1, Eli Cheek identified work needed in the probability section and the database.  He also suggested a different layout manager, such as Spring.  Thomas Corea declared working on "setting up the probability percentages of winning by using the poker odds chart" provided by Vanessa Redman.  Yuko Takegoshi suggested working on error handling with friendly error messaging and options for the user to escape.  <br>
<br>
A question was raised about database connections/error catching and how to handle errors in an integrated database by Robert Edwards.  Yuko Takegoshi explained that potential for SQLExceptions, such as data type mismatch and database transaction issues.  Additional suggestions were made about error logging for debugging.  It was re-iterated that error handling was needed everywhere.  Robert Edwards volunteered to add error checking to DBConnection and card selecting.  He also suggested the addition of a text file detailing timestamp, exeception, and message.  On 5/2, Robert Edwards updated the error handling discussion with a theory of using a Logger and file handler to print a log file for error checking.  He was still working on an overwrite issue before submitting a pull request.<br>
<br>
Pull Requests for Phase 3:<br>
Two pull requests were submitted for Week 7.<br>
<br>
5/1/19:  Database Integration into Classes by Yuko Takegoshi.<br>
4 commits were submitted, changing 9 files.  Use of DbUtils was implemented for ease of use.  Methods were added to Player, Game and Hand for getting and setting up the database.  Additional modifications were made to update the code to style guide rules.  Notes were made regarding missing functionality in places and the need for more testing and javadoc comments.  Eli Cheek reviewed, approved, and merged the changes to master on 5/1.<br>
<br>
5/1/19:  Basic Setup for Database Connections by Eli Cheek.  <br>
This pull request was made referencing the previous database integration pull request.  All of the data types were changed to work with the database changes from the previous pull request.  Changes were also made to the Comboboxes to hold the enumerations of the the rank and suit classes.  Two methods were created to handle the writing and reading of the database:  "Writing:PokerPanel.addDiaryEntry(), Reading:PokerHistory.addData()".  Yuko Takegoshi reviewed and commented on some style conflicts, and suggested some modifications, such as using data structures and loops.  There was concern about the number of lines of code and the need to potentially consolidate and simplify.  This pull request is currently still open.<br>
<br>
5/2/19:  Integration of PokerChart Class to be used with Poker Evaluator class by Thomas Corea.<br>
This pull request includes 6 commits, changing 6 files.  The PokerChart class has the most common poker odds in the game.  "The poker calculator gets information from the user about its hand and community board and tries to then calculate the probability using outs, loss, and unknowns and turning it into a ratio and then converts that into a percentage which is our output. The Tostring method will have output, but must call calculations method to get it."  Yuko Takegoshi reviewed the pull request and made some style suggestions as well as asked clarifying questions for additional adjustments that were necessary.  A version conflict was also discovered, but later resolved.  Yuko Takegoshi approved and merged to master on 5/9.<br>
<br>
Week 8 (Phase 4) Goals (5/6 - 5/12):
This phase encompasses final testing before the submission of the finished projected.  Thomas Corea was the tech lead for this phase.  <br>

Summary of work for Phase 4:<br>
Robert Edwards worked on code to "actually read from the comboboxes and use the selections to point to a card" as well as created a PokerCalculator object for distinguishing hands.  A review of previous pull requests was requested to guarantee that duplicate work was not being done.  Discussions were started by Vanessa Redman on documentation requirements as well as Peer Review 3 and Final Report were created in the wiki portion of GitHub for shared and group editing capabilities.  Required items were added to the Final Report as headers so as not to be forgotten.  The details of the report was started by Vanessa Redman with early additions made by Keith DeMoura and Thomas Corea.  Robert Edwards raised a questions about assigned values from the Comboboxes, which started a conversation about some possible conflicts with other classes.<br>
<br>
Pull Requests for Phase 4:<br>
5/9/19:  Correcting Straight Flush Logic by Yuko Takegoshi.<br>
This pull request involves 1 commit, changing 2 files.  The straight flush logic has been found to be incorrect.  An error was found in which a straight and a flush was available, but not a straight flush.  <br>
<br>
5/11/19:  Variables setup, Layout Manager Changed by Eli Cheek.  <br>
The PokerPanel was corrected to properly access the hand, game, player, rank, and suit classes.  A note was made to check the correctness in the makeDiaryEntry() method accessing the database.  An issue that uncovered with the hand constructor in the playerPanelFactory and the array of cards, as well as the need to look at the container holding the panel.  The gridbadLayout manager was removed and changed to Spring.  Yuko Takegoshi reviewed, approved, and merged the commit, affecting four changed files.<br>
<br>
5/11/19:  Allow for saving games in the database by Yuko Takegoshi.  <br>
A GUI refractor/redesign was requested to allow for the addition and removal of players.  This was 3 commits to change 20 files.  It corrected an issue with PokerPanel collecting game data, which fixed the saving to the database.  Other notes of future work included error handling things like 0 players (which should not be possible) and some calculation functionality.  Keith DeMoura reviewed and approved, with Robert Edwards also reviewing.  Yuko Takegoshi merged to master on 5/12.<br>
<br>
5/12/19:  Logger by Robert Edwards.  <br>
A logger was added to the main Start class and the PokerPanel class.  A logger was attempted to other classes but there were issues with "creating multiple log files with the same name when class constructors are called multiple times".  The request involved 3 commits, changing 5 files.  <br>
<br>
5/12/19:  Make a button to clear the form by Yuko Takegoshi.  <br>
This request involved a clear form that reset the form (previously it did not correctly reset the form).  Additional refractoring was also made.  This request was one commit with changes to one file.  Robert Edwards reviewed and approved the pull request, with Yuko Takegoshi merging to master on 5/12.<br>
<br>
5/12/19:  Populate the history panel with games and game details by Yuko Takegoshi. <br>
Additional adjustments, enabling the addition of players and cards, save games, and review games in the history panel.  This pull request was 5 commits, changing 14 files.  Keith DeMoura reviewed and Eli Cheek added two commits which updated the table column widths, and a change to the toString() for display name corrections.  Yuko Takegoshi admin merged to master on 5/12.<br>
<br>
5/12/19:  Cleanup Calculator Panel by Yuko Takegoshi. <br>
This pull request consisted on two commits, changing 5 files.  Adding and removing community cards was improved.  The probability calculator was made functional, and the added feature in which you can only save when all community cards have been selected (for reporting purposes) was added.  Keith DeMoura reviewed and approved, with a merge to master by Yuko Takegoshi on 5/12.<br>
