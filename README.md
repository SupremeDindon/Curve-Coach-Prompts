#  Curve Coach — Prompt Development

Curve Coach is a supply-and-demand practice tutor for first-year microeconomics students. The student gets a short market scenario, shifts the right curve on an interactive graph, moves the new equilibrium (E1), and answers a multiple-choice question. Curve Coach then checks each step, names the misconception if there is one, and gives gradual hints or a worked solution. The level adapts: a correct first try leads to a slightly harder question, and a wrong answer leads to a similar question on the same idea.

Built for ARIN 121 (Queen's University, Fall 2026) with Google AI Studio: the system prompt was developed in Playground over 4 test cycles, then the app was built in Build mode.

## Users

First-year microeconomics students who know the supply and demand rules but have trouble applying them to a scenario (which curve moves, which way, shift vs. movement along a curve, surplus vs. shortage). It is extra practice next to lectures and the textbook, not a replacement.

## Files

- system-prompt-initial.md: the first full system prompt, written from the application design, before testing.
- system-prompt-cycle-1.md: Cycle 1. Each mistake is counted once ("Follows from the same mistake"), and retries compare distinct mistakes.
- system-prompt-cycle-2.md: Cycle 2. New "Varying scenarios" rules so questions don't repeat the same textbook example.
- system-prompt-cycle-3.md: Cycle 3. Gradual hints (Hint 1 points to the factor, Hint 2 gives the general rule, one step at a time).
- system-prompt-cycle-4.md: Cycle 4. Feedback explains why a wrong choice doesn't fit without giving the answer away. This is the final prompt used in the app.
- build-prompt.md: the prompt given to AI Studio Build (screens, workflow and look of the app). It uses system-prompt-cycle-4.md as the system instructions.

Each file is the full prompt at that stage. The test inputs, results and decisions for every cycle are in the project workbook.

## Links

- Published app: https://curve-coach.ai.studio/
- Build code repository: LINK_REPO2

## Model

Gemini 4 Hydrogen (Thinking: Medium) in Playground and in the app. In the app, if Gemini 4 Hydrogen is busy after 3 retries, one backup call goes to gemini-3.1-flash-lite.
