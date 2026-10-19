# Overview
This page records my individual Sprint 4 contributions to gameplay and regression prevention in the project. The work covers a loot-size adjustment, a sliding-stamina bug fix, a guard against health regeneration after death, and bribe/gameplay regression-test corrections.
## Diagram accuracy: 
The flowcharts describe the behaviour in the task summary. The UML diagrams are marked conceptual where explanatory class relationships or method calls are shown.

## Gold Coin Size Fix
Problem: The gold coin appeared too large in the game world.

Change: Updated the relevant loot entity factory code to reduce the coin's size.
Pull request: #424 — Gold coin size and sliding stamina fixes
The change adjusts the coin's in-world presentation without changing its role as loot.

## Sliding Stamina Fix
Problem: Pressing Left Shift while the player was stationary consumed stamina even though no useful slide could occur.

Change: Updated the sliding logic in PlayerActions so a stationary slide attempt does not consume stamina. For a moving player, the intended behaviour checks stamina availability before starting the slide.
Pull request: #424

<img width="915" height="543" alt="image" src="https://github.com/user-attachments/assets/ceb202d7-6b54-4d86-aa0c-9f3115ccb4ab" />

Figure 1. Behavioural flowchart for stationary and moving slide attempts.

<img width="915" height="543" alt="image" src="https://github.com/user-attachments/assets/bb8c18a2-5708-45fb-a5cc-336dd963d5e1" />

Figure 2. Conceptual sequence diagram. The stamina participant is labelled generically 

## Health Regeneration After Death
Problem: Health regeneration continued after the player had died.

Change: Updated PlayerRegenComponent to stop regeneration when the player is dead, and added a regression test for this behaviour.

<img width="915" height="543" alt="image" src="https://github.com/user-attachments/assets/0b596a5a-e6cf-4911-9aab-3edf81688ca0" />

Figure 3. The dead-player path skips healing. The regeneration-timing branch is a behavioural explanation.

<img width="915" height="543" alt="image" src="https://github.com/user-attachments/assets/245ddfe9-6ea5-4aae-89ee-56a84df6a099" />

Figure 4. Conceptual relationship diagram.

## Bribe Regression Test
Contribution: Corrected a regression test related to the bribe functionality so that the test better reflects the expected behaviour.
Pull request: #479

This contributes to regression protection by keeping the bribe behaviour covered by an automated check. 

## Gameplay and Regression Testing
I also contributed gameplay and regression tests intended to verify expected behaviour and help prevent existing bugs from returning.
Pull request: #455

<img width="915" height="543" alt="image" src="https://github.com/user-attachments/assets/995ac573-17d4-44ae-b9c4-4dfde8bbb745" />

Figure 5. High-level verification workflow for the listed fixes. 

<img width="498" height="103" alt="image" src="https://github.com/user-attachments/assets/656bdb8d-55ee-4603-9228-36700a3d96e2" />

Figure 6