# IC-2k23-54-AI-lalit_solanki-test-2
AI Practical Test 2 – Smart Traffic Signal Controller using Prolog with emergency vehicle priority and intelligent traffic management.
# Smart Traffic Signal Controller (Prolog)

## Project Description
A rule-based intelligent traffic signal controller developed using Prolog. The system selects the next road to receive a GREEN signal based on vehicle count, waiting time, and emergency vehicle presence.

## Features
- Considers four roads (A, B, C, and D).
- Detects emergency vehicles.
- Gives highest priority to emergency vehicles.
- Calculates traffic priority scores.
- Handles equal scores using waiting time.
- Uses alphabetical order for final tie-breaking.
- Displays the selected road and reason.

## Priority Rules
1. Emergency vehicles receive the highest priority.
2. If multiple emergency vehicles are present, longer waiting time gets priority.
3. If no emergency vehicle is present, score = (Vehicle Count × 2) + Waiting Time.
4. Higher score wins.
5. If scores are equal, longer waiting time wins.
6. If still tied, alphabetical order is used.

## Requirements
- SWI-Prolog

## How to Run
1. Open SWI-Prolog.
2. Load the file:
   `['smart_traffic_signal.pl'].`
3. Execute:
   `main.`

## Sample Data
- Road A: 15 vehicles, 5 minutes waiting.
- Road B: 8 vehicles, 12 minutes waiting, ambulance present.
- Road C: 25 vehicles, 3 minutes waiting.
- Road D: 5 vehicles, 7 minutes waiting.

## Expected Output
Selected Road: Road B

Signal: GREEN

Reason: An emergency vehicle is waiting on Road B.

## Technology Used
Prolog (Artificial Intelligence)

## Practical
AI Practical – Test 2

**Developer:** Lalit Solanki
