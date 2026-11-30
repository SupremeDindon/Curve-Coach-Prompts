Build a web app called Curve Coach, a supply-and-demand practice tutor for first-year microeconomics students.

Use the system instructions from my final Playground prompt (system-prompt-cycle-4.md) as the AI's system instruction, without changing them. They control how the tutor creates scenarios, gives hints, grades answers and writes the summary.

Screens
Start screen: four mode cards (Movement along a curve, One curve shift, Both curves shift, Mixed practice), an optional difficulty dropdown (default Medium) and an optional topic dropdown. A Start button.
Practice screen:
Left side: the question type label, the scenario (market and event) and the Part B multiple-choice options.
Right side: the Part A graph. Price on the vertical axis, quantity on the horizontal axis, with D0, S0 and E0. The student can drag either curve left or right (no rotating) and drag an E1 dot. The original curves stay as faint dashed lines. Add a Reset graph button.
Buttons: Hint (with a 0/2 counter), Submit, Answer, and a heart to save the question.
Feedback: one row per step with a ✓ or ✗. Wrong steps are highlighted in red, "Follows from the same mistake" is grey, and the misconception and mistake count are shown at the bottom. Then Retry, New question, Change mode and Finish session.
Summary: score by question type, what went well, what to review, and the solutions to the questions the student struggled with.
My practice: a button in the header that opens the saved lists ("Liked practice" and "Wrong answers of important concepts"). Clicking a saved question reopens it with the answer hidden.
How it works
To avoid repeated scenarios, the code (not the AI) picks the curve, the direction, the event type and the market at random for each new question, and sends them to the AI.
When the student submits, the app turns the graph into words (for example "Supply shifted left, E1 is up and to the left of E0") and sends it with the Part B choice.
The correct answer stays hidden until the student gets it right or presses Answer.
Style

Clean and simple, with purple as the main colour, green for correct and red for incorrect. On a phone, stack the two sides (scenario first, then the graph) and keep the graph big enough to drag with a finger.
