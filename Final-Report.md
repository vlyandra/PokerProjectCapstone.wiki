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
The Welcome Screen is the home page for the Poker Calculator. Upon running the program, the welcome screen will be displayed. This is where the authors of the project, as well as the button directory are placed to navigate through the program. Clicking the "Go to Poker Calculator" button will bring you to the Poker table. This is where the user can enter in the cards selected for up to 8 players as well as the tables hand. Clicking on the "Go to Poker Database" button will bring you to the database of all stored games. Initially this will be blank as no hands have yet to be played. <br>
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
When a game is saved to the database, a table with seven columns will be displayed. The columns listed are: player number, date/time of the game, player hand, flop, turn, river cards and finally the result of the hand. The first column displays the players name, this shows which player was competing in the game. The date and time column are used for the purpose of tracking which players played during certain games and gives a reference to what the outcome was for certain games. Player hand will display which cards were selected for that player within their player frame, these do not include the five table cards. The flop, turn and river cards will show which cards were selected for the table cards. Reminder that the flop contains three cards while the turn and river cards contain one each. Finally the results will display the winner of the game.<br>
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
Post Peer reviews here as these give our timelines of what happened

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
"The Mythical Man-Month" truly does not lie. I've experienced the phenomenon in the past, but I was reminded of it again. Coordinating a group of people collectively attempting to work on a project without duplicating work or missing work is difficult at best. We were lax about tracking issues in a formal manner, instead operating on the assumption that as a small enough group we could communicate to each other who was working on what to work most efficiently. That was unfortunately not the case and we had cases of both duplicated work and missing functionality. I regret not using github issues or Trello or some other tool to track feature progress. We were definitely optimistic about what we could produce in 4 weeks, especially because the UMUC curriculum doesn't cover some of the skills required for this project, such as source control. Had there been smaller group projects throughout the curriculum, we may have struggled less with the challenges of working as a remote team. Working on a codebase with other people is a crucial skill to have as a developer, and it seems strange that the only experience people get is in their capstone, where it feels like a struggle. As for the codebase itself, we more or less were able to produce a very basic MVP, which I'm relieved about. There's definitely more work that could and should be done on it, such as better documentation, cleaner code, more testing, better error handling, more stability, better performance, more scalability, and more. Nevertheless, we as a group were able to build a working project so I feel that's something to be proud of.