# Risk Management

## Risk Management Objective
Our risk management plan is a detailed documentation of the risks involved in our project that our team has identified as well as a detailed look at our plans mitigate and manage these risks.

## Risk Inventory
* **Stockfish API Integration**: There is a potential risk with integrating a third-party chess engine, like Stockfish, that could lead to compatibility issues or interruptions to the development process.
* **Technical Debt**: The old codebase from the original project might have some outdated or messy code that could slow down progress.
* **Miscommunication Between Team Members**: Inconsistent communication between team members could lead to misunderstandings about requirements, implementation approaches, or timelines.
* **Dependency on External Tools**: Using specific versions of Java or external build tools could lead to problems if there are version mismatches or compatibility issues.
* **Incomplete Testing**: Limited time or resources might prevent us from testing all features properly, which could lead to bugs after release.
* **Limited Domain Knowledge of Chess**: Some team members have less knowledge about chess, which might make it harder to work efficiently on game features.
* **Poor Architecture of Original Project**: The existing project structure might need significant rework, which could slow down progress.
## Risk Breakdown
For each risk, we outline potential causes, affected areas, and impact severity:

* **Stockfish API Integration**
  - **Potential Causes**: Issues with compatibility of the third-party chess engine, API version changes, or problems with third-party servers.
  - **Affected Areas**: Game features relying on the external engine, such as "Play vs AI".
  - **Impact Severity**: High. Integration failure or instability could affect core features and user experience.

* **Technical Debt**
  - **Potential Causes**: Poor structure in the original project or old code that hasn't been updated
  - **Affected Areas**: The overall ease of maintaining the code and adding new features.
  - **Impact Severity**: Medium. Outdated or messy code could make adding new features harder and lead to bugs during updates.

* **Miscommunication Between Team Members**
  - **Potential Causes**: Lack of documentation, different understandings of requirements, or failure to communicate changes clearly.
  - **Affected Areas**: Task allocation, feature implementation, and quality of deliverables.
  - **Impact Severity**: Medium. Miscommunication could lead to redundant work or conflicting changes.

* **Dependency on External Tools**
  - **Potential Causes**: Issues with Java upgrades or compatibility with other tools.
  - **Affected Areas**: Build process, team workflow, feature compatibility.
  - **Impact Severity**: Medium. Version mismatches may delay development if environments or tools need reconfiguration.

* **Incomplete Testing**
  - **Potential Causes**: Limited time or team availability for testing.
  - **Affected Areas**: Feature quality and overall stability of the project.
  - **Impact Severity**: High. Not testing enough could lead to bugs and reduce user trust in the product.

* **Limited Domain Knowledge of Chess**
  - **Potential Causes**: Different levels of familiarity with chess among team members, which could lead to inefficiency in implementing game features.
  - **Affected Areas**: Development of core game mechanics and accuracy of game rules.
  - **Impact Severity**: Low. To manage this, we assigned tasks involving core game mechanics to members with the most chess knowledge and provided resources to help others learn.

* **Poor Architecture of Original Project**
  - **Potential Causes**: The original project structure might be poorly organized, making it hard to extend or update.
  - **Affected Areas**: Adding new features and keeping the code maintainable.
  - **Impact Severity**: Medium. To handle this, one team member is responsible for inspecting and improving the architecture, and their findings will be documented.

## Effort Estimates
**Poor Architecture of Original Project**: One person is assigned to inspect, document, and rework the existing architecture as needed. \
Effort: _5 story points_ \
Rationale: Small size of the project, likely small refactoring work

**Varying levels of domain knowledge**: assign tasks involving core game mechanics to members with the most knowledge of the game, and include links to chess resources in tickets. \
Effort: _About 1 hour_ \
Rationale: Writing tickets will take slightly longer and delegating tasks has one additional parameter.

**Java Version Compatibility**: upgrade the Java version, ensure that all users are building using the same environment, and update outdated Java code as encountered. \
Effort: _About 4 hours_ \
Rationale: Updating the java version of the project should take no more than an hour, setting up the environment should take a half hour per person, and updating outdated code should be less than an hour of extra work.

**Delayed Project Start**: Tickets which have been deemed to be Nice-to-Have or Low priority may not be addressed in the 3-sprint span of the project. \
Effort: _3-6 additional hours per team member_ \
Rationale: The project currently has 82.5 story points total. Since we lost one of four sprints, we should expect to achieve about 62 points with the same velocity as a normal starting time. Since we only have 11.5 points of a low priority, we aim to fulfill at least 71 points, so we require a greater velocity than initially anticipated. If we each are expecting to work for 6 hours on our tasks each week, the required time would be roughly 7 hours with the new velocity. The estimate is an additional 1-2 hours of work per sprint week, or 3-6 additional hours per team member over the course of the project.

## Risk Owner Assignments
| **Risk** | **Owner** | **Roles** |
| -------- | -------- | -------- |
| Poor Architecture of Original Project | Tony Tam | Lead Developer .Ensure proper documentation of original architecture is established. |
| Varying levels of domain knowledge | Juan Ramirez | Scrum Master .See to lack of domain knowledge not slowing down progress of the project. Provide a method for team members to communicate their domain related questions. Ensure product owner keeps in mind this risk when assigning risks |
| Java Version Compatibility | Juan Ramirez | Scrum Master. Ensure that the Java upgrade takes place and devs can work on the project |
| Delayed Project Start | Fatemeh Omidi | Developer . Ensure that the product owner and scrum master keep in mind the delayed project start negotiating scope if there is not enough time to complete the project |
| Stockfish API Integration | Jacob Pilon | Developer . Lead development of stockfish integration. Ensure along with product owner that related tasks get deserved priority. |
| Incomplete Testing | Matt White | Product Owner. Perform testing feasibility assessment. |
| Technical Debt | Tony Tam | Developer . Track technical debt accumulated along with the developers. |
| Dependency on External Tools | Jacob Pilon | Developer. Maintain an understanding of the dependencies incurred by the team and place mitigation strategies if one is probable to fail. |

## Risk Timeline
**Sprint 1 (October 25th - November 1st)**
| **Risk** | **Description** | **Deadline** |
| -------- | -------- | -------- |
|Third-Party API Integration |Conduct compatibility checks and establish basic API integration |End of sprint 1|
|Technical Debt |Review the old codebase and document areas needing refactoring |End of Sprint 1 |
|Miscommunication Between Team Members |Setup documentation standards, get our stand up meeting times established |Start of sprint 1 |
|Dependency on External Tools |Complete environment setup |Start of sprint 1 |
|Limited Domain Knowledge of Chess |Learn chess properly (if needed) |Start of sprint 1 |

**Sprint 2 (November 1st - November 8th)**
| **Risk** | **Description** | **Deadline** |
| -------- | -------- | -------- |
|Third-Party API Integration |Begin integrating advanced game features using the API |End of sprint 2 |
|Technical Debt |Begin prioritized refactoring based on experience after Sprint 1  and make small updates. | End of sprint 2|
|Incomplete Testing|Define critical test cases and initiate testing on high-priority features |End of sprint 2 |
|Changes in Team Member Availability|Ensure all members are still on task and nothing needs to be moved around (unless requested) |Start of sprint 2|

**Sprint 3 (November 8th - November 15th)**
| **Risk** | **Description** | **Deadline** |
| -------- | -------- | -------- |
|Third-Party API Integration |Complete final testing and integration fixes for any API-related issues. |End of sprint 3 |
|Technical Debt |Finish refactoring impacting current features|End of sprint 3 |
|Incomplete Testing|Complete test cases and conduct final round of testing for any remaining untested areas. |End of sprint 3|
|Poor Architecture of Original Project|Complete final documentation and adjustments to project structure as previously established when going over technical debt |End of sprint 3 |

## Dependencies and Triggers
* **Stockfish API Integration**
  - **Dependencies**: Completion of Stockfish research and validation of compatibility
  - **Triggers**: Incompatibility issues identified during integration, which will need further investigation

* **Technical Debt**
  - **Dependencies**: Existing code review and refactoring tasks, existing knowledge of old codebase.
  - **Triggers**: Poor code reviews or persistent bugs that are caused by technical debt.

* **Miscommunication Between Team Members**
  - **Dependencies**: Project documentation, clear task definitions, and consistent communication channels (e.g., Discord, standups, labs, tutorials).
  - **Triggers**: Missed deadlines, conflicting code merges, or unclear requirement updates may indicate breakdowns in communication. Which should lead to a team meeting to discuss further.

* **Dependency on External Tools**
  - **Dependencies**: All team members using consistent Java versions (Java 8) and other compatible tools.
  - **Triggers**: Tool updates or incompatibility warnings (not using Java 8/Eclipse), or issues with specific Java features in the code.

* **Incomplete Testing**
  - **Dependencies**:  Defined test cases, team members assigned to testing tasks, and sufficient time allocation for QA.
  - **Triggers**: Missed testing milestones or bugs that arise during development.

* **Changes in Team Member Availability**
  - **Dependencies**: Assignment of critical tasks to primary and backup team members, tickets are well documented to ease handoffs.
  - **Triggers**: Personal emergencies, schedule changes, or frequent delays on assigned tasks..

* **Limited Domain Knowledge of Chess**
  - **Dependencies**: knowledge of chess rules, assigning tasks based on team member's experience.
  - **Triggers**: Prolonged development times on chess-specific features or frequent rule misunderstandings.

* **Poor Architecture of Original Project**
  - **Dependencies**: Documentation of the existing architecture, refactoring efforts, and team feedback on current design issues.
  - **Triggers**: Difficulty in implementing new features or persistent bugs tied to the old structure..

## Resolution Criteria
* **Stockfish API Integration**: Resolved when Stockfish is successfully integrated and tested under various conditions, and stable without errors.

* **Technical Debt**: Resolved once code has been refactored properly with maintainability in mind.

* **Miscommunication Between Team Members**: Documentation is complete, we hold our weekly standups and discuss any blockers we may have. Being honest and forward is the best way to avoid miscommunication 

* **Dependency on External Tools**: all team members use consistent, stable tool versions

* **Incomplete Testing**: Resolved when the project has passed all defined test cases, including edge cases, and shows no critical errors.

* **Changes in Team Member Availability**: all tasks are reassigned smoothly in cases of folks not being able to attend to their tasks, with no change in deadlines.

* **Limited Domain Knowledge of Chess**: We play a lot of chess and learn the rules

* **Poor Architecture of Original Project**: Refactored and documentation is created to fully understand all working parts of the chess game itself.


## Review and Approval
Our risk management plan will be sent to and reviewed by the Product Owner for an initial approval. Then we will review our risk timeline at the end of each sprint in order to reflect on the progress of our risk mitigation tasks and to ensure that our risk management plan is on track.