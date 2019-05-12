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
<br>

***
### Requirements Specification
 Hardware Specification:
The application will run on most MAC or PC hardware computer.Processor Speed: 1.6 GhzRam Requirement: 1GB2.2 
Software Specification:<br>
<br>
The application will be created using Java JDK 8.0 or higher and supports Linux Mint, and Ubuntu, Windows 10 Os and Mac OSX High Sierra, and Mojave.
***
### User's Guide
Entering the Users Cards
In-order to enter the users hand. The end-user must use the jcombo box and enter the rank and suit he has and push the add button to add that card. The user can only add two cards at most. 
Entering the Opponents Cards

- Copied from user guide google doc (needs to be updated and more user friendly) <br>

Quick Start
Double click the PokerCalculator.jar file to open and start the program
Enter the cards in your hand
Select and enter the flop, turn, and river cards
Click the “Calculate” button to show win probabilities
Click “New Hand” to reset and start entering cards for a new game

Entering the User’s Cards 
Using the drop down menus, select the card suit and card number for both cards in your hand.

Entering your opponent’s cards
Select the card suit and card numbers from the dropdown menus for each opponent.
Entering Community Cards
Using the dropdown menus, select the card suit and card numbers for the flop, turn, and river cards.
Displaying the probability
At any point, click “Calculate” to display your win probability.

To Reset
Click “New Game” to reset the state and save the previous game.

Viewing History
Click the “History” tab to view your past hands and results.

Deleting Previous Hands
In the “History” tab, select the game to delete and click “Delete.”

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