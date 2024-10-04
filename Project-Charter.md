## Objectives
**Main Feature**: Add Play vs. AI mode to ChessOOP
- Integrate Stockfish, an open-source chess AI, into ChessOOP
  - Game mechanics must be updated to support Stockfish's expected chess rules:
    - Castling
    - En Passant
    - Promotion
    - Stalemate
    - Drawing Conditions:
      - 3-Fold Repetition
      - 50 Move Rule
      - Dead Position
- Update player statistics to work with this new game mode
- User Interface:
  - Selecting the game mode
  - Setting the difficulty of the AI

## Scope
### **Within Scope:**
- Added improved chess functionality (Checkmate, Draw, En Passant, etc)
- Stockfish AI implementation successfully
- Player statistics are tracked properly
- Improving upon the java codebase and refactoring poorly written functions
### **Out of Scope:**
- Advanced AI features (e.g., advanced chess algorithms to evaluate the best move)
- Online play (should stay only local multiplayer)
- Mobile compatibility (we want it to stay only on desktops)
- User accounts

## Team Roles and Responsibilities
### Product Owner
Matt White
#### Responsibilities
* Point of contact for ChessOOP inquiries and knowledge
* Ensures the quality and efficiency of product development
* Maintains and communicates a clear vision of the project trajectory
* Prioritizes tasks in order of importance
* Ensures the most valuable tasks are being done first

### Scrum Master
Juan Ramirez
#### Responsibilities
* Facilitator of the scrum process
* Organize, lead, and schedule scrum meetings - daily stand up, sprint retrospective, sprint review, sprint planning.

### Developers
Tony Tam\
Jacob Pilon\
Fatemeh Omidi
#### Responsibilities
**Tony Tam**
- **Primary Focus:** Game Logic & Feature Implementation  
  - Implement missing chess rules like Castling, En Passant, and Promotion.  
  - Manage draw conditions, including 3-fold repetition and the 50-move rule.  
  - Ensure compatibility and correctness of gameplay rules within the existing codebase.

**Jacob Pilon** 
- **Primary Focus:** Stockfish AI Integration  
  - Integrate the Stockfish engine to enable "Play vs AI" functionality.  
  - Handle communication between the game logic and AI, ensuring moves are validated.  
  - Implement player statistics updates based on AI matches.  

**Fatemeh Omidi**  
- **Primary Focus:** UI/UX Enhancement  
  - Develop the UI for "Play vs AI" mode, ensuring intuitive player interaction.  
  - Refine and update existing UI components for improved functionality.  
  - Conduct usability testing and gather feedback for continuous improvement. 

### Key Stakeholders
#### Responsibilities
- **Professor (Course Instructor):** Provides feedback and final approval of the project.
- **Teaching Assistant (TA):** Offers guidance and evaluates project deliverables.
- **ChessOOP Users (Students and Developers):** End users who benefit from the new AI feature and UI improvements.
- **Team Members:** Impacted by the development process and responsible for project success.

## Risk Assessment
| Risk | Probability of Occurrence | Potential Impact | Potential Mitigation Strategies |
| -------- | -------- | -------- | -------- |
| Poor architecture of original project | Medium | Medium | <ul><li>Create architecture documents to get a better understanding of current architecture.</li></ul> |
| Varying levels of domain knowledge | Medium | Low | <ul><li>Have team members with higher domain knowledge take on tasks that require a deeper understanding of the domain.</li><li>Identify resources for team members to learn more about the domain</li></ul> |
| Java Version Compatibility | Medium | Low | <ul><li>Assign a team member early in the process upgrade the Java version of the project to a current stable version.</li></ul> |

## Success Criteria
### **Feature Completion Metrics:**
- Being able to play a game that ends in a stalemate
- Having the option to castle when it is a legal move
- Having the option to promote a pawn when it reaches the other side
- Being able to select an option to play against an AI in the GUI
- Being able to play a full game against Stockfish.
- Being able to draw a game through completing the conditions of a draw condition (eg. 50 move rule, dead position, 3 fold repetition)
### **Product Quality:**
- Ensure proper software architecture practices are implemented
- Ensure that appropriate testing is performed on the code.
- Ensure that proper Java naming conventions and practices are used when creating and modifying the code.
### **Stakeholder Approval:**
- Schedule a demonstration with the stakeholder to verify the satisfaction of their criteria and features.

## Timeline/Release Plan
| Week | Release |
| ------------- | ------------- |
| Oct 9th | Product Backlog is finalized |
| Oct 23rd | Sprint planning document |
| Oct 30th | <ul><li>Risk Management plan</li><li>Initial feature implementation or user story completion</li><li>Development begins</li></ul> |
| Nov 6th | Continued development and integration |
| Nov 13th | Finalization of feature implementation and testing |
| Nov 20th | Full integration and final release |

## Communication Plan
| Artifact | Participants | Purpose | Frequency | Method of Delivery | Notes |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Daily Scrum | <ul><li>Matt White</li><li>Juan Ramirez</li><li>Tony Tam</li><li>Jacob Pilon</li><li>Fatemeh Omidi</li></ul>| Determine current progress on the various tasks assigned to each team member. <br><br>Determine blockers and start steps to address them. | Once a week | Message updates on team discord | Due to the team not being expected to work on the project every day a daily scrum would be redundant. Thus a less frequent meeting was decided. Furthermore, since the team can work on the project at any time and the team’s schedule varies based on classes, jobs, and other responsibilities, a flexible update mechanism was deemed more appropriate. |
| Sprint Retrospective | <ul><li>Matt White</li><li>Juan Ramirez</li><li>Tony Tam</li><li>Jacob Pilon</li><li>Fatemeh Omidi</li></ul>| Decide on improvements to the sprint process. <br><br>Document decisions and reasoning for changes to the scrum process. | Once a week, during lab session | In person | |
| Sprint Planning | <ul><li>Matt White</li><li>Juan Ramirez</li><li>Tony Tam</li><li>Jacob Pilon</li><li>Fatemeh Omidi</li></ul>| Agree on a sprint goal. <br><br>Determine tasks from the backlog for the next sprint. | Once a week, during lab session | In person | |
| Sprint Review | <ul><li>Matt White</li><li>Juan Ramirez</li><li>Tony Tam</li><li>Jacob Pilon</li><li>Fatemeh Omidi</li></ul>| Update product backlog based on the experience of previous sprint or event. | Once a week, during lab session | In person | |
| Project Update | <ul><li>Matt White</li><li>Juan Ramirez</li><li>Tony Tam</li><li>Jacob Pilon</li><li>Fatemeh Omidi</li></ul><li>Shabnam Hassaniahari</li></ul>| Give the TA an update on the status of the project. <br><br>Provide a space for team members to clarify any questions for the TA. | Once a week, during lab session | In person | |

## Tools & Resources
| Tool   | Purpose   |  
|---|---|
|   Git | Version and Source Code Control  |   
|  GitHub |  Repository hosting and merging tools, documentation | 
| Jira | Issue tracking and task management | 
| Java | Language in which the project is programmed | 
| Stockfish | Open-source AI chess bot | 
| Eclipse IDE | Java IDE for programming | 