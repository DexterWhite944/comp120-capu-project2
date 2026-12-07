# COMP120 Project 2 – Simon Says Arduino Memory Game

## Project Overview
The objective of the game is to memorize a randomly generated sequence of LED lights and repeat the sequence using two pushbuttons in the correct order.

The game begins with a sequence of one light. Each time the player successfully repeats the sequence, another randomly selected light is added, increasing the difficulty. The game continues until the player presses the wrong button or fails to respond within the three-second time limit.

The project uses two LEDs, two pushbuttons, and a piezo buzzer to create an interactive memory game with visual and audio feedback.

---

## Hardware Components
The following components are used in this project:
* 1 × Arduino Uno
* 2 × LEDs (Left and Right)
* 2 × Pushbuttons (Left and Right)
* 1 × Piezo buzzer
* 2 × LED current-limiting resistors
* 2 × Pushbutton resistors (if required by the circuit configuration)
* Breadboard
* Jumper wires

---

## Circuit Diagrams & Physical Setup
Here is the schematic/circuit diagram for wiring the components together, alongside a photo of the actual assembled hardware:

### Circuit Diagram
<img width="947" height="828" alt="image" src="https://github.com/user-attachments/assets/d5939146-834a-4b9a-a0aa-cdb68f0f44a3" />


### Assembled Hardware
<img width="495" height="661" alt="image" src="https://github.com/user-attachments/assets/80b68ab1-fd40-4a43-8dec-d43c33b8f2ab" />


---

## How to Play
1. Turn on the Arduino to start the game.
2. Listen to the introductory tune played by the piezo buzzer.
3. Watch the LEDs carefully as they display a random sequence.
4. Repeat the sequence by pressing the corresponding left and right buttons in the same order.
5. You must press each button within three seconds.
6. If the sequence is correct, a sound confirms your success and the next level begins.
7. Each new level adds one additional light to the sequence.
8. If you press the wrong button or fail to respond within three seconds, the game ends and an error and game-over tune are played.
9. After the game ends, the game automatically restarts.

### Example
If the LEDs display the following sequence:  
`L → L → R → L → R`

The player must press:  
`Left → Left → Right → Left → Right`

Pressing any incorrect button results in a game over.

---

## Game Features
* **Random Sequences:** Each round adds a randomly generated left or right LED to the sequence.
* **Increasing Difficulty:** The sequence increases by one light after every successful round.
* **Visual Feedback:** Two LEDs display the sequence for the player to memorize.
* **Audio Feedback:** The piezo buzzer plays different tones for the left and right buttons, successful interactions, the introduction, and the end of the game.
* **Response Time Limit:** Players have three seconds to respond to each light.
* **Button Debouncing:** A debounce delay helps prevent accidental multiple button readings.
* **Automatic Restart:** The game restarts from Level 1 after the player loses.

---

## Software Design
The program is written in Arduino C/C++ and is organized into several functions. Each function is responsible for a specific part of the game.

### Main Functions
| Function | Description |
| :--- | :--- |
| `setup()` | Initializes the LEDs, buttons, buzzer, Serial Monitor, and introductory tune. |
| `loop()` | Controls the main game, generates sequences, tracks levels, and determines whether the player wins or loses. |
| `showSequence()` | Displays the stored LED sequence using the two LEDs and corresponding buzzer tones. |
| `checkPlayerInput()` | Checks whether the player's button presses match the generated sequence. |
| `waitForButton()` | Detects button presses and checks the three-second response time limit. |
| `waitForRelease()` | Waits until the player releases a button before accepting another press. |
| `playErrorSound()` | Plays an error tone when the player makes a mistake. |
| `playIntroTune()` | Plays the introductory tune when the game starts or restarts. |
| `playEndTune()` | Plays the game-over tune when the game ends. |

---

## Programming Concepts
The project demonstrates several important programming concepts covered in COMP120:
* **Arrays:** A byte array stores the randomly generated sequence of left and right LED selections.
* **Functions:** The program is divided into smaller functions to improve organization, readability, and maintainability.
* **Constants:** Constant variables are used for pin assignments, timing values, frequencies, and maximum sequence length.
* **Static Variables:** Static local variables retain the game sequence and current level between calls to `loop()`.
* **Conditional Statements:** `if` and `else` statements determine whether the player's input is correct.
* **Loops:** `for` loops display sequences and check player responses, while `while` loops monitor button presses and releases.
* **Timing Functions:** `millis()` measures the response timeout, while `delay()` controls LED timing and sound duration.
* **Random Number Generation:** `random()` generates the next left or right LED selection.

---

## Serial Monitor
The Serial Monitor operates at 9600 baud and provides additional information about the game.

**Example output:**
```text
Game starting...
Level 1:
LED sequence: L
You pressed: L
Correct! Move to next level!
Level 2:
LED sequence: LR
You pressed: LR
Correct! Move to next level!
Level 3:
LED sequence: LRL
You pressed: LRL
Correct! Move to next level!
Level 4:
LED sequence: LRLR
You pressed: LRLL
Incorrect button!
Wrong or timeout! Game Over!
