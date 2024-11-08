# Sprint Execution and Progress Tracking
## Sprint Goal
Finish the Chess Mechanics epic, work on Stockfish integration and AI related UI.

## Sprint Tasks and Assignments
The tasks we allocated for this sprint are as follows:

**CAI-13: As a player, I want to be able play a full game of Chess**
- CAI-12: Implement Dead Position Draw Condition _(Fatemeh)_
- CAI-8: Implement Piece Promotion _(Jacob)_
- CAI-9: Implement Stalemate _(Juan)_
- CAI-11: Implement 50 Move Rule Draw Condition _(Juan)_
- CAI-39: Allow message in draw function call _(Matt)_
- CAI-40: Reset King X and Y values between games _(Tony)_

**CAI-19: As a player, I want to be able to play against an AI**
- CAI-20: Download Stockfish Executable _(Matt)_
- CAI-24: Select Stockfish Difficulty _(Jacob)_
- CAI-41: Generate Chess Notation after each Move _(Matt)_
- CAI-21: Implement Chess Notation Tracking _(Juan)_
- CAI-22: Stockfish Move Execution _(Tony)_

**CAI-15: As a user, I want to be able to navigate the UI/UX easily**
- CAI-42: Add Difficulty Selection for "Play vs AI" _(Jacob)_
- CAI-4: Implement "Play vs AI" Button and AI Mode Layout _(Fatemeh)_

## Task Progress Tracking
The method that we use for tracking the status of each task in our JIRA is as follows. Every task that is assigned in each sprint is put into the "To Do" status. Tasks in this status are ones that should be done this sprint but haven't been started yet. The next status is the "In Progress" status. This is where we put the tasks that we have started from the "To Do" status. The third status is the "In Review" status. This is what we assign to tasks that are finished and require a review from other team members and the product owner. The final status for our tasks is the "Done" status. Once each task has been reviewed and successfully merged into the project we move the task to the "Done" status in order to indicate that it has been completed and no other work needs to be done for it. The statuses of the task are updated by the developer when they think the work that they've done for a task is good enough to be placed in that status. In a case where the developer has forgotten to change the status of their task these are done by the Sprint Manager or Product Owner after some communication with the developer.

## Effort Estimates

The effort estimates for each task are as follows:

**CAI-13: As a player, I want to be able play a full game of Chess**
- CAI-12: Implement Dead Position Draw Condition - 5 story points
- CAI-8: Implement Piece Promotion - 5 story points
- CAI-9: Implement Stalemate - 5 story points
- CAI-11: Implement 50 Move Rule Draw Condition - 5 story points
- CAI-39: Allow message in draw function call - 1 story point
- CAI-40: Reset King X and Y values between games - 2 story points

**CAI-19: As a player, I want to be able to play against an AI**
- CAI-20: Download Stockfish Executable - 1 story point
- CAI-24: Select Stockfish Difficulty - 2 story points
- CAI-41: Generate Chess Notation after each Move - 7 story points
- CAI-21: Implement Chess Notation Tracking - 5 story points
- CAI-22: Stockfish Move Execution - 5 story points

**CAI-15: As a user, I want to be able to navigate the UI/UX easily**
- CAI-42: Add Difficulty Selection for "Play vs AI" - 3 story points
- CAI-4: Implement "Play vs AI" Button and AI Mode Layout - 5 story points

## Burndown Chart

## Daily Stand-Up Summaries

## Dependencies and Blockers
| Issue  | Dependencies|
| ------------- | ------------- |
|  CAI-22 Stockfish Move Execution |  CAI-41 Generate Chess Notation after each Move<br>CAI-21 Implement Chess Notation Tracking<br>CAI-22 Stockfish Move Execution<br>CAI-24 Select Stockfish Difficulty<br>CAI-42 Add Difficulty Selection for "Play vs AI"<br>CAI-4 Implement "Play vs AI" Button and AI Mode Layout<br>CAI-20 Download Stockfish Executable |
| CAI-21 Implement Chess Notation Tracking  | CAI-41 Generate Chess Notation after each Move<br>CAI-8 Implement Piece Promotion |
| CAI-42 Add Difficulty Selection for "Play vs AI" | CAI-4 Implement "Play vs AI" Button and AI Mode Layout |
| CAI-24 Select Stockfish Difficulty | CAI-4 Implement "Play vs AI" Button and AI Mode Layout<br>CAI-42 Add Difficulty Selection for "Play vs AI" |

Some blockers that could impact sprint progress are: team members not completing work on time, time constraints, difficulties with integrating stockfish, difficulties in implementing UI.<br>
Some contingency plans or support strategies we have for team members completing work on time is communicating more with eachother about the issues that are preventing the work to be done as well as being more strict in terms of ensuring the work is being done and the proper time and effort is being allocated to the completion of these tasks.

## Acceptance Criteria Verification

## Sprint Review and Retrospective Preparation

## Stakeholder Feedback and Approval