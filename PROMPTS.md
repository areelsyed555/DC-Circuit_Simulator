# PROMPTS: DC Circuit Simulator

| | |
|---|---|
| **Student** | Syed Areel Hassan Gardazi (2026-EE-142) |
| **Project** | Semester project: DC Circuit Simulator (runs in a web browser) |
| **Repository** | https://github.com/areelsyed555/DC-Circuit_Simulator |
| **Live website** | https://areelsyed555.github.io/DC-Circuit_Simulator/ |
| **AI assistant** | Claude (chat) |

This file lists the prompts I used to build the DC Circuit Simulator, in order, week by week. Each prompt is shown in a box with its date and the full prompt in clear English: my request, plus the context, attachments and requirements that came with it. Directly under it is a second, green box with the AI's response and whether it worked. Prompts are written in clear English; where I originally typed in another language they were translated and tidied without changing what I asked. Short questions about GitHub and uploading files are grouped in one box at the end.

## Weekly summary

| Week | Dates | Phase | Prompts | Main outcome |
|---|---|---|---|---|
| 1 | 26 Nov - 2 Dec | Setup | 1 - 4 (plus the 4 earlier ones) | Project understood; first working simulator built and tested on 5 circuits |
| 2 | 3 - 9 Dec | Solver | 5 | Repository shared, teacher added as collaborator, light/dark theme built |
| 3 | 10 - 16 Dec | Editor | none | No prompts used this week |
| 4 | 17 - 23 Dec | Animation | 6 - 13 | Marks reviewed, teacher's checklist tested, unconnected-end error added, prompt log and README written |
| 5 | 24 - 30 Dec | Finish | 14 - 15 | Part 2 checklist (editor and animation) tested; dot speed follows the actual current; rotate keeps wires connected; Move tool added |

## How I worked with the AI

1. Understand the project and its rules first (Prompts 1 and 2).
2. Ask the AI to build the simulator from the project brief and test it against hand calculations (Prompt 3).
3. Review the code against the requirements, then against my teacher's feedback checklist (Prompts 4 and 6).
4. Fix what the tests find (Prompts 8, 14 and 15) and extend the app (Prompt 5).
5. Keep the documentation up to date: prompt log and README (Prompts 7 and 9 to 13).
6. Where a request went against the project rules (AC components), the AI explained why it was not added.

---

# Week 1 (26 Nov - 2 Dec): Setup

### Earlier prompts (first version of this file, committed 30 Nov)

| Earlier prompts | Details |
|---|---|
| **Prompt A1** | Create a web-based DC Circuit Simulator using HTML, CSS, and JavaScript. |
| **Prompt A2** | Add voltage source, resistors, current source, switch, ground, and wires. |
| **Prompt A3** | Implement DC circuit simulation and calculate voltage and current. |
| **Prompt A4** | Create a simple and user-friendly interface for students. |
| **Result** | Not recorded at the time. The working simulator in this repository came from Prompt 3 below. |

| Prompt 1 | Understand the project |
|---|---|
| **Date** | 30 Nov 2026, 5:09 pm |
| **Prompt** | **Request:** This is my semester project. Read the attached brief and tell me what I have to do. Please explain it in Roman Urdu.<br>**Attached:** the project brief (PDF), “Semester Project: DC Circuit Simulator”, announced on 26 Nov 2026 by my teacher.<br>**What the brief says:**<br>• I must build a working DC circuit simulator that runs in a web browser, by describing what I want in plain English to an AI coding assistant.<br>• It lists what to build (a schematic editor, a solver, an animation and two extras), five milestones from 26 Nov to 2 Jan, the rules, the grading table, and a first prompt for the AI.<br>**What I need:** a clear explanation of what I have to do, so that I know where to start. |

| AI response | to Prompt 1 |
|---|---|
| **Response** | • **What to build:** a DC circuit simulator that runs in a web browser: a schematic editor, a nodal-analysis solver with clear errors (floating node, shorted source, missing ground), an animation (moving current dots, live labels, a switch that flips while it runs) and two extras of my choice.<br>• **Milestones:** Setup 26 Nov - 2 Dec, Solver 3 - 9 Dec, Editor 10 - 16 Dec, Animation 17 - 23 Dec, Finish 24 Dec - 2 Jan; graded in the lab on 2 Jan 2027.<br>• **Rules:** individual project, any AI allowed, a GitHub repository with a commit every week, a graded PROMPTS.md, a 10-minute viva explaining the solver, and every demo circuit must match a hand calculation.<br>• **Grading (40% of the course):** working simulator 40%, report with ten hand-checked circuits 20%, prompt log and repository 15%, viva 15%, demo day 10%.<br>• **Week one steps:** create the repository and add the teacher, give the first prompt, test 12 V with two 1 kΩ resistors (6 mA), commit and start PROMPTS.md. |
| **Result** | **Worked.**  |

| Prompt 2 | Get the first prompt from the brief |
|---|---|
| **Date** | 30 Nov 2026, 5:10 pm |
| **Prompt** | **Request:** The brief gives a first prompt to use with the AI assistant. Write out that prompt, exactly as it is mentioned in the PDF.<br>**Context:** the prompt is on page 3 of the brief, in step 2 of “Start this week”. Please give me the exact text. |

| AI response | to Prompt 2 |
|---|---|
| **Response** | • Copied the exact first prompt from page 3 of the brief: “Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it.”<br>• Listed what to do after using it: read the code structure, test 12 V with two 1 kΩ resistors (must give 6 mA), and log the prompt in PROMPTS.md. |
| **Result** | **Worked.**  |

| Prompt 3 | Build the complete simulator |
|---|---|
| **Date** | 30 Nov 2026, 5:13 pm |
| **Prompt** | **Request:** Using the project brief I attached, design and build the complete DC Circuit Simulator for me, exactly as the brief requires, as a website / web application that runs in the browser. It must contain no mistakes, because this is a very important project.<br>**Requirements from the brief:**<br>• **Schematic editor:** place a DC source, resistors, wires, ground and a switch on a grid; connect them, set values, rotate, delete, undo, save and load.<br>• **Solver:** nodal analysis (G·V = I) that gives every node voltage and branch current, with clear errors for a floating node, a shorted source and a missing ground.<br>• **Animation:** moving dots on wires showing the direction and size of the current, live voltage and current labels, and a switch that can be flipped while the simulation runs.<br>• **Two extras of my choice:** current source, ammeter and voltmeter, power table, “check my answer” mode, image export, or a library of course circuits.<br>• **DC only:** no capacitors, inductors or AC. Plain HTML, CSS and JavaScript are recommended.<br>• **Correctness first:** every circuit must match a hand calculation. The first test is 12 V with two 1 kΩ resistors in series, which must give 6 mA. |

| AI response | to Prompt 3 |
|---|---|
| **Response** | • Built one self-contained `index.html` (about 900 lines of plain HTML, CSS and JavaScript).<br>• **Editor:** a grid where parts are placed by dragging: voltage source, resistor, switch, current source, ground and wires. Values can be typed with prefixes (4.7k, 10m, 100u). Rotate (R), delete (Del), undo and redo (Ctrl+Z / Ctrl+Y), save and load as a JSON file, and an examples menu.<br>• **Solver:** modified nodal analysis. Grid points joined by wires become nodes. Each node gets one KCL equation (a resistor adds conductance 1/R, a current source goes to the right-hand side). Each voltage source or closed switch adds one equation V(a) - V(b) = V. The system is solved by Gaussian elimination.<br>• **Errors:** missing ground, floating node (no path to ground), shorted source, invalid or zero resistance.<br>• **Animation:** moving dots on wires and parts showing direction and size of current, live node-voltage and current labels, and a switch that can be clicked while the simulation runs.<br>• **Two extras:** a current source and a power table (power absorbed or supplied by each part; the total must be 0).<br>• **Tests by the AI, all matching hand calculation:**<br>• 12 V, 1 kΩ + 1 kΩ in series: 6 mA, nodes at 12 V and 6 V.<br>• 12 V, 1 kΩ ‖ 2 kΩ: 12 mA + 6 mA = 18 mA.<br>• 10 V, 1 kΩ + (2 kΩ ‖ 2 kΩ): 5 mA, 2.5 mA in each parallel branch.<br>• 2 mA current source into 1 kΩ ‖ 2 kΩ: 1.333 V.<br>• 12 V, switch, 1 kΩ: 12 mA closed, 0 mA open. |
| **Result** | **Worked.** The AI’s tests passed. For the report I still recheck these circuits by hand, and I read the `solveCircuit` function so I can explain it in the viva. |

| Prompt 4 | Review the code against the requirements |
|---|---|
| **Date** | 30 Nov 2026, 6:07 pm |
| **Prompt** | **Request:** Review the existing DC Circuit Simulator against my project requirements. Do not rebuild the project.<br>**Step 1:** First inspect the existing code and identify which features are implemented and which are missing or not working.<br>**Step 2:** Check each of these:<br>• nodal analysis<br>• floating-node errors, shorted-source errors and missing-ground errors<br>• component rotation<br>• save and load<br>• undo<br>• switch operation during simulation<br>• current animation<br>**Step 3:** Give me a detailed checklist before making any changes.<br>**Context:** the simulator is the single file `index.html` built in Prompt 3. |

| AI response | to Prompt 4 |
|---|---|
| **Response** | • Read all of `index.html` and the project brief again.<br>• The written checklist was not finished in that session. |
| **Result** | **Partly.** The checklist was completed later, using my teacher’s feedback checklist (Prompt 6). |

---

# Week 2 (3 - 9 Dec): Solver

| Prompt 5 | Light/dark theme and AC components |
|---|---|
| **Date** | 9 Dec 2026, 10:42 pm |
| **Prompt** | **Request:** In the simulator we built, I want to make a change. While a circuit simulation is running, there should be an option to choose between a light theme and a dark theme.<br>**Keep as it is:** all the other components are fine and should stay as they are.<br>**Also add:** some AC components.<br>**Context:** the simulator is the single file `index.html` built in Prompt 3. |

| AI response | to Prompt 5 |
|---|---|
| **Response** | • Added a light/dark theme button. It works while the simulation is running, remembers my choice, and starts in the computer’s own theme the first time.<br>• Tests checked that the colours change on the page and on the drawing, that the solver results are unchanged, and that the older tests still pass.<br>• Did **not** add AC components: the project brief says “DC only. No capacitors, inductors or AC”, and a DC solver would give wrong results for AC. An ammeter and voltmeter were suggested as allowed extras instead.<br>• The theme was built on 9 Dec; the file was sent to me, and the AC decision explained, on 19 Dec (Prompt 6). |
| **Result** | **Partly.** Theme added; AC components deliberately not added. |

---

# Week 3 (10 - 16 Dec): Editor

No prompts used this week.

---

# Week 4 (17 - 23 Dec): Animation

| Prompt 6 | Marks and my teacher’s feedback checklist |
|---|---|
| **Date** | 19 Dec 2026, 1:31 pm |
| **Prompt** | **Request:** This is this week’s update for the project. I got 13 marks and 2 marks were deducted. Look in the list for my registration number, 2026-EE-142 (name: Syed Areel Hassan Gardazi). The other screenshot is my teacher’s feedback.<br>**Attached, screenshot 1: my teacher’s feedback, “Next checklist”, Part 1 (solver, by Tue 22 Dec).** It says: build each circuit, check the answer, and tick the box when it works.<br>• Series-parallel: 12 V → 1 kΩ → (1 kΩ ‖ 1 kΩ). Expect 8 mA, 4 mA per branch, 4 V across the pair.<br>• Two sources: 10 V, 1 kΩ, node A, 1 kΩ, 15 V, and 1 kΩ from A to ground. Expect A = 8.33 V; 1.67 mA and 6.67 mA.<br>• Bridge: 12 V; 1 kΩ / 2 kΩ on one side, 2 kΩ / 1 kΩ on the other, 1 kΩ across. Expect 6.86 V, 5.14 V, 1.71 mA across, 8.57 mA total.<br>• Clear errors (no NaN or crash) for: no ground, an unconnected resistor end, a shorted source.<br>• Edit and delete: change one 1 kΩ to 2 kΩ in the 6 mA circuit and get 4 mA.<br>**Attached, screenshot 2: the marks list, “Week 1 Marks”.** Each week is Simulator 10 + Prompts (PROMPTS.md) 3 + Repo (commits) 2 = 15. |

| AI response | to Prompt 6 |
|---|---|
| **Response** | • Found my row: simulator 10, prompts 1 of 3, repository 2, total 13. The 2 lost marks were for PROMPTS.md (generic prompts, and no “worked or not”).<br>• Tested all 5 checklist items on the simulator without changing it:<br>• Series-parallel, 12 V → 1 kΩ → (1 kΩ ‖ 1 kΩ): 8 mA, 4 mA per branch, 4 V across the pair. Pass.<br>• Two sources (10 V and 15 V, 1 kΩ each, 1 kΩ from A to ground): A = 8.33 V, 1.67 mA and 6.67 mA. Pass.<br>• Bridge (12 V; 1 kΩ/2 kΩ and 2 kΩ/1 kΩ; 1 kΩ across): 6.86 V, 5.14 V, 1.71 mA, 8.57 mA. Pass.<br>• Edit and delete: changing one 1 kΩ to 2 kΩ in the 6 mA circuit gives 4 mA; delete and undo work. Pass.<br>• Errors: no ground and shorted source give clear messages with no NaN or crash. Pass. An unconnected resistor end was solved silently with zero current instead of giving an error. Not passed.<br>• Sent the updated `index.html` (with the theme button) and a first PROMPTS.md draft. |
| **Result** | **Worked.** One problem found; fixed in Prompt 8. |

| Prompt 7 | Weekly prompt log and commits |
|---|---|
| **Date** | 19 Dec 2026, 1:38 pm |
| **Prompt** | **Request:** My teacher sent a voice message. It says I must add my prompts to the prompts file every week, and also commit every week. Please do the commits and everything for me.<br>**Also tell me:** where to upload these files, so that everything shows in my repository.<br>**Also write:** all the prompts, in full detail.<br>**Context:** my repository is https://github.com/areelsyed555/DC-Circuit_Simulator. |

| AI response | to Prompt 7 |
|---|---|
| **Response** | • Rewrote PROMPTS.md week by week with every prompt in detail.<br>• Could not commit or push: no GitHub account is linked to the AI session. Gave the upload steps instead: Add file, Upload files, put the files in the main folder of the repository, commit to main, then check the live link. |
| **Result** | **Partly.** The prompt log was written; I make the commits myself on GitHub. |

| Prompt 8 | Fix the unconnected resistor end |
|---|---|
| **Date** | 19 Dec 2026, 1:43 pm |
| **Prompt** | **Request:** Yes. (My answer to the AI’s question: should the fix for the unconnected resistor end be included in the update?)<br>**Context:** my teacher’s checklist asks for a clear error, with no NaN and no crash, for an unconnected resistor end. The AI’s test in Prompt 6 had found that the simulator solved this case silently, with zero current. |

| AI response | to Prompt 8 |
|---|---|
| **Response** | • Added a solver check: if a part has an end that touches nothing else and is not grounded, the simulator shows “Unconnected end: R2 has an end at column 12, row 4 that is not connected to anything else...” with a red circle at that point, instead of silently showing zero current.<br>• Wires and grounded ends are ignored, and an open switch still counts as a connection, so flipping a switch never causes this error.<br>• Order of the error checks: empty circuit, missing ground, invalid value, unconnected end, floating node, shorted source.<br>• Tests: all four unconnected-end cases (hanging resistor, gap in the loop, loop opened, lone resistor) give the new error; a missing ground is still reported first; the five built-in examples, the switch open and closed, all 5 checklist circuits, the light/dark theme and the editor tests still pass. |
| **Result** | **Worked.**  |

| Prompt 9 | A good, final prompts file |
|---|---|
| **Date** | 19 Dec 2026, 2:14 pm |
| **Prompt** | **Request:** Make me one good prompts file. It must be very good, because I will upload it directly to my repository.<br>**Condition:** do not write Hindi in the middle of the file.<br>**Context:** this file is the PROMPTS.md in my repository, which my teacher grades (3 of the 15 marks each week). |

| AI response | to Prompt 9 |
|---|---|
| **Response** | • Rewrote the file in clean English: an info table at the top, a weekly summary, and every prompt numbered in order with its date, the prompt, the AI’s response and the result. |
| **Result** | **Worked.**  |

| Prompt 10 | The same file in English, as a Word file |
|---|---|
| **Date** | 19 Dec 2026, 2:28 pm |
| **Prompt** | **Request:** Make the file so that it works in WPS (a Word file).<br>**Condition 1:** do not write my Urdu in the middle.<br>**Condition 2:** make exactly the same file. Only remove my Urdu wording and write something more efficient in its place. |

| AI response | to Prompt 10 |
|---|---|
| **Response** | • Kept the same weeks, dates and results, and replaced the Roman Urdu and Hindi wording with clear English translations that keep the original meaning.<br>• Made a Word file (`PROMPTS.docx`) that opens in WPS Office. The repository keeps the Markdown file `PROMPTS.md`, because the project rules ask for a file with that name. |
| **Result** | **Worked.**  |

| Prompt 11 | A good README in English |
|---|---|
| **Date** | 19 Dec 2026, 2:40 pm |
| **Prompt** | **Request:** Now make a very good README in English too, so that I can update that as well.<br>**Context:** the README in my repository is a short one from 30 Nov: a feature list and the live website link. The project files are `index.html`, `README.md` and `PROMPTS.md`. |

| AI response | to Prompt 11 |
|---|---|
| **Response** | • Wrote `README.md`: overview with a live link, a screenshot of the running simulator (taken in a real browser), features, how to use it, how the solver works, the error messages, tested circuits with hand-calculated results, and limitations.<br>• Saved the screenshot as `screenshot.png`, which must be uploaded next to `README.md`. |
| **Result** | **Worked.**  |

| Prompt 12 | Rebuild the prompts file in boxes |
|---|---|
| **Date** | 20 Dec 2026, 8:31 pm |
| **Prompt** | **Request:** The prompts file you made also includes our normal conversation. Make a better file from the beginning, with the same pattern.<br>**It must be:** detailed, in the shape of boxes, and very efficient, with detailed prompts written clearly in English.<br>**Condition:** do not write what I said in Urdu.<br>**Also:** make a good file from your side, and write the AI’s response with each prompt. |

| AI response | to Prompt 12 |
|---|---|
| **Response** | • Rebuilt the file: one box per project prompt (date, prompt, AI response, result), the four earlier prompts in one box, and the short GitHub and upload questions grouped in one box at the end instead of one box each.<br>• Made the Word file and the Markdown file from the same text, so they always match. |
| **Result** | **Worked.** This version had prompts that were too short (see Prompt 13). |

| Prompt 13 | Longer, detailed prompts with the response after each |
|---|---|
| **Date** | 20 Dec 2026, 8:37 pm |
| **Prompt** | **Request:** In this file you wrote too few lines for the prompts. Write the prompts in detail, with more lines.<br>**Layout:** make boxes, and write the AI’s response in front of each prompt, so that every prompt has its detailed response. |

| AI response | to Prompt 13 |
|---|---|
| **Response** | • Rewrote every prompt in full, with several lines each: the request, the context, what was attached, and the requirements the AI had to follow. Only details that were really part of that prompt were added.<br>• Each prompt now has two boxes: the prompt box, and directly under it a green AI response box with the response and the result.<br>• The Word file and the Markdown file are made from the same text, so they match exactly. |
| **Result** | **Worked.**  |

---

# Week 5 (24 - 30 Dec): Finish

| Prompt 14 | Teacher checklist, Part 2: editor and animation |
|---|---|
| **Date** | 25 Dec 2026, 5:49 pm |
| **Prompt** | **Request:** This is what I have to do this week. Check my simulator against it and fix whatever does not pass.<br>**Attached:** a screenshot of my running simulator (dark theme, a 12 V loop with a switch, a 1 kΩ and a 5 kΩ resistor), and my teacher’s checklist “Part 2, by Mon 28 Dec: editor and animation”:<br>• Rotate, Delete and Undo; Save, reload, Load (same circuit, same answer).<br>• Switch: open 0 mA, closed 6 mA, flips while running.<br>• Moving current dots (direction, faster for more current) and live V/I labels.<br>• One extra: current source, meters, power table, “check my answer”, image export or circuit library.<br>• Commit at least once in every part, and keep PROMPTS.md up to date (each prompt and whether it worked). |

| AI response | to Prompt 14 |
|---|---|
| **Response** | • Checked the screenshot by hand first: 12 V / (1 kΩ + 5 kΩ) = 2 mA, 2 V across R2, N3 = 10 V. It matched the screen.<br>• Tested every checklist item through the real interface code: rotate (4 turns return to the start), delete and undo/redo, save then load for 5 circuits (same node voltages and currents), and a 12 V / 2 kΩ circuit with a switch (closed 6 mA, open 0 mA, flipped while running, also in a real Chromium browser with no errors).<br>• Found one real problem: the dot speed was scaled by the largest current in the circuit, so in a series loop editing 1 kΩ to 2 kΩ did not change the speed. Fixed: speed now depends on the actual current (1 mA slow, 6 mA faster, 18 mA fastest), and the dot size likewise.<br>• Extras already in the app: current source, power table (power balance shown), circuit library (examples menu) and the light/dark theme.<br>• Re-ran all earlier tests (solver, interface, theme, Part 1 checklist): all pass. Known limit, listed in the README: rotating a part that is already wired does not move its wires. |
| **Result** | **Worked.**  |

| Prompt 15 | Fix the remaining limits: rotate with wires, and a Move tool |
|---|---|
| **Date** | 25 Dec 2026, 5:57 pm |
| **Prompt** | **Request:** Fix those limits too (rotating a connected part does not move its wires, and parts cannot be moved). Then update the prompts file with everything.<br>**Context:** this follows Prompt 14. The AI had listed the known limits of the simulator: rotating a wired part breaks its connections, there is no Move tool, wires that cross are connected, the ground symbol can be clipped at the bottom edge, and extreme resistance values are untested. |

| AI response | to Prompt 15 |
|---|---|
| **Response** | • Rotate now keeps the circuit connected: the part turns about its first terminal and short wires are added from the old end point to the new one. If that route is blocked, it turns the other way; if both are blocked, nothing changes and a message explains why.<br>• Added a Move tool: drag a part or ground and the wires that were attached are extended, so the circuit stays electrically the same.<br>• Tested every part of every example circuit: all 16 rotations worked and gave the same currents as before, 42 moves gave the same currents, and refused moves left the circuit unchanged. Undo reverses a move. Also tried in a real browser with no errors. All earlier tests still pass.<br>• Updated the README (tools, keys, limitations) and this prompt log. Remaining limits: crossing wires always connect, and the drawing can look untidy after many moves. |
| **Result** | **Worked.**  |

---

# Supporting questions (GitHub and files)

| Date | Question | Outcome |
|---|---|---|
| 9 Dec | How do I give you access to my website so you can make changes? | No access is needed: the project is one file (`index.html`). Changes are made to it and sent back. |
| 9 Dec | What is my username, and how do I share the repository link? | The AI could not look the username up (no GitHub account linked); it explained how to find it and copy the link. |
| 9 Dec | Here is my repository link; I have to send it to my teacher. | Repository checked read-only: `index.html` matched, one commit. Warned about the PROMPTS.md content, weekly commits, adding the teacher, and the live link. |
| 9 Dec | How do I add collaborators, and can I add more from here? | Steps given. The teacher (`habibwajid`) then showed as a Collaborator. |
| 9 Dec | My repository is public; nobody can change it, right? | Only the owner and collaborators can change files; others can only fork it or send a pull request that I must approve. |
| 19 Dec | Where do I upload these files on GitHub? | Upload steps: Add file, Upload files, main folder, commit to main, check the live link. |
| 19 Dec | I allow you to open my repository and update it yourself. | Not possible (account not linked); explained how to connect GitHub safely and never to share a password or token. |
| 19 Dec | How do I give you access, step by step? | Seven steps: Claude settings, Connectors, GitHub, log in, authorize, choose only this repository, tell the AI. |
| 19 Dec | Should the old prompts file stay as it is or be changed? | Replace it with the new file of the same name; the four old prompts are kept inside. |
| 19 Dec | Which of the two files should I download? | `PROMPTS.md` for GitHub; `PROMPTS.docx` only for my own use. |
| 25 Dec | Which limits does the simulator still have? | Listed five: rotating a wired part, no Move tool, crossing wires connect, the ground symbol can be clipped at the bottom edge, extreme resistance values untested. The first two were fixed in Prompt 15. |
| 25 Dec | What commit message should I use for `index.html`? | Suggested a short message, for example “Update index.html: dot speed, rotate and Move tool”; the README and PROMPTS.md go in a second commit. |
