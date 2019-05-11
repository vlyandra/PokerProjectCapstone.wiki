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
In the original Project Plan, this was going to be for creating a separate Blackjack algorithm.  Eventually this changed to continue to work on the poker algorithms and to get the database working.  This was discussed in the Slack application which was the primary mode of communication for the team.  All phases after Phase 1 included "working on coding issues".  Some of the other goals with the week included expanding the GUI functionality, adding functionality to the database queries and integrate them into classes (Takegoshi).  The tech lead for Phase 2 was Robert Edwards.  <br>
<br>
Summary of work for Phase 2: <br>
Some members reporting getting compiling errors on 4/25. Keith DeMoura committed to work on the buttons for the GUI.  Thomas Corea submitted a commit in GitHub on the "poker evaluation portion of the probability".  On 4/26, Robert Edwards reported his progress on cleaning up the code in order to simplify additions to the GUI.  Yuko Takegoshi reported on her intent to "expand the database connection class to wrap different kinds of SQL queries, and maybe start integrating them into classes that need them".  Eli Cheek declared his goal of working on table sizing for the histories listing.  Vanessa Redman assisted Thomas Corea in implementing the probability strategy based on a chart system. On 4/27, Thomas Corea reported creating the hand evaluation process with junit tests for each function, with the help of Vanessa Redman.  A note was made by Yuko Takegoshi that error handling will have to be a revolving TODO.  On 4/28, a resizing error was reported when running the program and adding a player.<br>
<br>
Pull Requests for Phase 2:<br>
As explained in Peer Review 2, he source code has been properly version controlled using GitHub. Pull Requests via GitHub are being used to notify all team members of changes to the program and require review before merging into the master branch.  There were 8 different Pull Requests submitted for Week 6.<br>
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


