# Project Charter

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
TODO: Copy from other page

## Risk Assessment

## Project Stakeholders
Professor and Dev Team (delete this section?)

## Success Criteria
### **Feature Completion Metrics:**
- Being able to play a game that ends in a stalemate
- Having the option to castle when it is a legal move
- Having the option to promote a pawn when it reaches the other side
- Being able to select an option to play against an AI in the GUI
- Being able to play a full game against Stockfish.
- Being able to draw a game through completing the conditions of a draw condition (eg. 50 move rule, dead position, 3 fold rep)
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


## Tools & Resources