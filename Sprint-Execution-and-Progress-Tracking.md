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

### Sprint 1 Burndown Chart
![image](https://github.com/user-attachments/assets/fa74eb00-123b-492c-b0ad-630441b0a80d)

### Sprint 2 Burndown Chart
![image](https://github.com/user-attachments/assets/8723fb43-6cb2-4db1-972d-04c2d2078708)

_Please note that sprint 2 was not completed at the time of writing this document_

In sprint 1 and sprint 2 we observe that the majority of the work is completed at the end of the sprint. Since we are working in small sprints and team members are not working everyday on the project it makes sense a lot of the work is completed in bulk. Since the team is made up of students it makes sense that a majority of the work is done before the end of sprint since it is likely that they were focusing on responsibilities for other classes at the start of the sprint with a closer deadline. 

In sprint 1 and 2 we can also observe a lot of work not being completed. Part of the reason for this is a quirk of the way story points were assigned in Jira. The user stories and tasks both had story points assigned to them so the amount of story point was doubled (because the user stories were the sum of the tasks). In the tables below you can view the amount of story points completed and not completed. In order to prevent this for the last sprint story points estimations was removed for use stories. However some work was still not completed for both sprints. This is a consequence of the reduced time frame the team is working under due to missing one sprint. In order to mitigate this while still achieving the project goals in the next sprint we will focus on the most important project features and we will leave nice to have user stories out of scope (user statistics, and UI enhancements).

**Sprint 1 Incomplete Issues**
![image](https://github.com/user-attachments/assets/7c36972d-52a9-4cdb-a2c5-76848733cc44)

**Sprint 1 Completed Issues**
![image](https://github.com/user-attachments/assets/0b5ff75d-2dc3-499c-aa6a-4bb68a8ef9fc)

**Sprint 2 Incomplete Issues**
![image](https://github.com/user-attachments/assets/916545f3-8b56-41f7-a612-47ab39960b10)

**Sprint 2 Completed Issues**
![image](https://github.com/user-attachments/assets/9ac66c2b-a81d-407e-8687-05f031f94ba9)

## Daily Stand-Up Summaries
View our daily stand-ups [here](https://github.com/mwhit176/SEG4105-G08/wiki/Daily-stand%E2%80%90up-notes)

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
To ensure that each task meets its defined acceptance criteria, the following process is followed:

- **Definition of Acceptance Criteria**: Every user story in the sprint has specific acceptance criteria clearly defined before the task is started. These criteria are used as the benchmark for completion.
- **Verification Steps**: For each task, the developer must perform a self-check to ensure all acceptance criteria are met. This peer review is conducted through a Pull Request (PR) in GitHub, where team members check the code and provide comments directly under the PR for further improvements if needed.

- **Product Owner Review**: Once the peer review is complete, the Product Owner reviews the completed task to ensure it meets all acceptance criteria. If any gaps are identified, the task is moved back to "In Progress" for corrections.
- **Documentation**: Verification results, including test outcomes and reviewer notes, are documented in JIRA under the respective task. This provides the traceability of the verification process.

## Sprint Review and Retrospective Preparation
View our Sprint reviews and retrospectives [here](https://github.com/mwhit176/SEG4105-G08/wiki/Sprint-Review-and-Retro)

## Stakeholder Feedback and Approval
To align the deliverables with stakeholder expectations and ensure quality, the following approach is taken:

- **Regular Updates to Product Owner**: Throughout the sprint, we keep the Product Owner informed with regular updates. This allows us to get early feedback and make sure our work is on track with project goals.

- **Weekly Lab Meetings with TA**: We also meet with the TA in the lab each week to show our sprint progress, get feedback, and address any issues as they come up.

- **Feedback Collection**: Stakeholders give feedback in the sprint review meeting. We organize their feedback by priority, and any critical points that impact the project’s scope or quality are handled right away.

- **Approval**: Once we address all feedback, we get formal approval from the Product Owner to mark tasks as "Done," ensuring stakeholders are happy with the quality and functionality.

- **Continuous Improvement**: Stakeholder feedback is also reviewed in the sprint retrospective. This helps us improve our process and outcomes for future sprints.