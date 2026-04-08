# COMPSCI 718 Assignment: Bulls & Cows

### *UML Due Date: 8th or 9th April, Feedback session*
### *Code Due Date: 19th April 23:59*

## Overview
This assignment requires you to develop a simple game called Bulls & Cows. There are six compulsory tasks in this part of the assignment to complete. 

Before starting the assignment, read through and gain an understanding of the requirements.

## Criteria
Your assignment will be marked based on the correctness of your program and your programming style. Here are some questions to consider for the programming style:

* Is the code well-structured?
* Is the code self-explanatory?
* Can you understand the code easily?
* Are all variables properly defined with meaningful and clear code?
* Is there any commented-out code that should be removed?

Marks will be deducted if your code cannot be compiled or has a bad programming style.

No marks will be awarded in the following situations:
* If the implementation contains the use of concepts such as recursion or classes such as Arrays and Collection not taught in the first seven modules of the course unless specified otherwise.
* If you only have one class, excluding the provided Keyboard class, for all tasks in the assignment.
* If you have fewer than five commits and pushes in your project.

## Submission
After completing the assignment, you should have a functional Java program with some number of classes (depending on your own design) and one UML class diagram. You submit your code by ensuring your GitHub repository for this assignment is up-to-date. You should commit and push your code when you have completed a task or when you made any improvements to your code. This will help you to review your changes and document your progress. When you commit your code, make sure the commit message is meaningful. E.g. `Completed Task1, Uploaded UML diagram.` **You may lose marks when your commit messages are non-descriptive, such as `11` or `commit`.** We will download your repository for marking on the due date.

Late submissions are not permitted. You will get a mark of zero if your repository does not contain your submission when we download it.

## Assignment Details
The bulls and cows game is a code-breaking game designed for two or more players. Each player chooses a secret code of 4 digits from 0 to 9. The digits must be all different. The goal of the game is for each player to guess the other player's secret code.

The players in turn present their guesses to the opponents. The opponents respond by telling the players:
1. The number of bulls, i.e. the number of matching digits in their right positions, and
2. The number of cows, i.e. the number of matching digits but in different positions.

For example, if the computer's secret code is 4281, the match responses for the following guesses are shown as follows:

![alt text](bc-first.PNG "Example Output 1")

For more information about the game itself can be found [here](https://en.wikipedia.org/wiki/Bulls_and_Cows).

### Requirements
The main goal of this assignment is to develop the bulls and cows game that allows a single player to play interactively against the computer. The game stores two secret codes, one from the player and one from the computer. The player and the computer will try to guess each other’s secret code. Both the player and the computer only have seven attempts for guessing the secret code. If the player enters an invalid input, the game should ask the player to try again.

For this assignment, you'll complete a series of tasks as you work your way towards a fully functional implementation. As you complete each task, don't forget to save a working version of the program at that point.

## Task One: Design and Feedback (10 marks)
For this assignment, there is very little which is already given to you. Through this assignment, you'll gain experience in designing and building a complex program from scratch. Before starting to code, don't forget to design your classes and methods (i.e. create UML class and sequence diagrams)! You should apply the concepts you have learned so far in the course. You should not have everything in one class, and try to promote code reuse as much as possible.

### Design: 
Using either pen & paper or the diagramming tool of your choice, prepare a UML class diagram which shows all the classes and important methods of your Bulls & Cows implementation. Your class diagram should include the appropriate relationships showing how these classes fit together. You must commit and push the UML diagram (as a PNG or JPEG) to Git repository before **your feedback session**. Failure to upload your initial design will result in zero mark of Task One.

Note: It is OK if your implementation doesn't match your initial design 100% - things do change! You will document this process in the later task. You will include all the feedback received as part of your reflection of this assignment.

### Feedback:
You are required to book a 15-minute meeting with the dedicated tutor(s) at the allocated time. If you are unable to meet at the given time you must have a good reason; if this is the case, requesting your feedback on your design via email to your lecturer is acceptable.

**Before meeting the tutor, you should have the following added to your Git repository:**
* UML class diagram(s) (as a PNG or JPEG)
* A document of your choice to communicate game flow (a sequence diagram, short paragraphs, or any other appropriate means)
* These files should be uploaded to the top level of your repository (i.e. where the README is)


## Task Two: Playing the Game (10 marks)
Implement the game to allow the player to interact with the console. The game starts by letting the player guessing the computer's secret code. The computer randomly generates the secret code at the beginning of the game, which it then lets the player guess. Remember that when generating the computer's secret code, each of the four digits must be different. Note that the player only has seven attempts to guess the secret code. The prompt for player input, results for each guess and the final outcome (i.e. whether the player has won the game or not) should be displayed appropriately to the console.

## Task Three: Playing against the Computer (10 marks)
Modify your code so that the player can choose to play against the computer. That is, when the game begins, the player has two options to play: Single Player, Player vs Computer. When the player chooses to play against the computer, the player must enter a secret code for the computer to guess. The game then determines who goes first randomly. The player and computer each take turns guessing the other's code. When the computer makes a guess, it will simply generate a random (valid) guess. The game ends when either side successfully guesses the other's code (resulting in a win for that side), or when each side has made seven incorrect guesses (resulting in a draw).

## Task Four: Medium AI (5 marks)
Modify your code so that when the player chooses to play against the Computer, they will be asked to select either an easy or medium AI opponent to play against.

If the player chooses to play against an easy AI, the game should proceed in exactly the same manner as in Task Three. However, if a medium AI is selected, the AI should keep track of guesses it has already made. The AI will not make the same guess twice.

## Task Five: Handling user exceptions (10 marks)
In this task, you need to update your game so that it properly handles invalid user input. To do this, you must first create two checked exception classes: `InvalidCodeException` and `InvalidOptionException`.

Modify your code so that it throws the exceptions appropriately:
* `InvalidCodeException` should be thrown when the user enters an invalid code either for the secret code or for their guesses.
* `InvalidOptionException` should be thrown when the user selects an invalid option, such as choosing the option play or selecting a difficulty level.

Whenever one of these exceptions is caught, the user should be informed of the error and allowed to try again. Note that an invalid input should not count toward the seven guess attempts.

## Task Six: Reflection (5 marks)
Now that you have completed the tasks, it's time to reflect upon your design and implementation.

In the [Reflection.md](Reflection.md) file, write two to four paragraphs reflecting on your learning as well as your design and implementation for this assignment. Here are some questions that might help you to reflect on your learning:
* How did the feedback session help you to improve your design?
* After completing this assignment, where do you think your strengths and weaknesses are in programming?
* If you used any external resources such as Generative AI tools, how well did you think the resources have supported you to complete this assignment? How different do you think your work might look like without any use of external resources? Also, list any external resources you have used.