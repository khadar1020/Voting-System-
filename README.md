# Voting Machine Project

This project demonstrates an electronic voting machine built around the **ATmega32 microcontroller**.  
It lets users vote using push buttons, shows live counts on an **LCD**, and uses **LEDs** to provide status feedback.

---

## Components Used
1. **ATmega32 Microcontroller**  
   - Works as the main controller.  
   - Reads inputs from buttons, updates counters, and controls the LCD and LEDs.  

2. **LCD Display (LM016L)**  
   - Displays vote totals for each candidate.  
   - Gives prompts and updates during the voting process.  

3. **Buttons**  
   - Allow voters to cast votes and control the system.  
   - **Port B (PB0–PB4):** Four candidate inputs (A–D) and one Enter button  
   - **Port A (PA0–PA1):** Responsible button and Reset button  

4. **LED Indicators**  
   - **Authority LEDs:** Green (D1 on PC4) and Red (D6 on PC5)  
   - **Candidate LEDs:** Four green LEDs (D2–D5 on PC0–PC3) for A, B, C, D  
   - **System LED:** Red LED (D7 on PC6) signals readiness or waiting  

---

## How It Works

### 1. Initialization
- When powered on, the microcontroller sets up the LCD, buttons, and LEDs.  
- The LCD initially shows all candidates’ votes as `0`.  

### 2. Enabling Voting
- Voting begins only when the **Responsible Button** is pressed.  
- LEDs switch on to confirm that voting mode is active.  
- The **Reset Button** clears all votes and resets the display.  

### 3. Selecting Candidates
- Pressing a candidate button increases that candidate’s vote total by `1`.  
- The chosen candidate’s LED lights up.  
- If another candidate is chosen, the previous LED switches off and the new one comes on.  

### 4. Confirming the Vote
- The **Enter Button** finalizes the selection.  
- The LCD refreshes to show the updated totals.  
- The system resets automatically, ready for the next person.  

### 5. Viewing Results
- The LCD always shows the current vote counts in this layout:

A=XX B=XX
C=XX D=XX


- If the Enter button is pressed without selecting a candidate, the LCD shows:


---

## Modes and Feedback
- **User Mode**  
  - Green LEDs highlight the chosen candidate.  
  - Red LED turns on to confirm when the vote is locked in.  

- **Responsible Mode**  
  - Green LED shows the machine is ready for voters.  
  - Red LED indicates either a reset or waiting for authorization.  

---

## Example Voting Session
1. The **Responsible Button** is pressed to allow voting.  
2. A voter chooses a candidate by pressing the respective button.  
3. The **Enter Button** is pressed to finalize the choice.  
4. The LCD updates the vote totals.  
5. The system resets for the next voter.  

---

## Summary
This project provides a working model of an **electronic voting system**, offering:  
- Reliable vote counting  
- Real-time updates through LCD and LEDs  
- A straightforward voting process
