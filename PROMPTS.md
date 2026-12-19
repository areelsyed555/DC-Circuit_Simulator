# PROMPTS.md: DC Circuit Simulator

| | |
|---|---|
| **Student** | Syed Areel Hassan Gardazi (2026-EE-142) |
| **Project** | Semester project: DC Circuit Simulator (runs in a web browser) |
| **Repository** | https://github.com/areelsyed555/DC-Circuit_Simulator |
| **Live website** | https://areelsyed555.github.io/DC-Circuit_Simulator/ |
| **AI assistant** | Claude (chat), unless a prompt says otherwise |

This file lists every prompt I used, in order, week by week. For each prompt it shows the date, what I asked, what the AI did, and whether it worked. Some prompts are in Roman Urdu, exactly as I typed them; an English meaning is given next to each.

## Weekly summary

| Week | Dates | Phase | Prompts | Main outcome |
|---|---|---|---|---|
| 1 | 26 Nov - 2 Dec | Setup | 1 - 8 | Project understood, first working simulator built and tested on 5 circuits |
| 2 | 3 - 9 Dec | Solver | 9 - 15 | Repository shared, teacher added as collaborator, light/dark theme built |
| 3 | 10 - 16 Dec | Editor | none | No prompts used this week |
| 4 | 17 - 23 Dec | Animation | 16 - 23 | Marks reviewed, teacher's checklist tested, unconnected-end error added, files prepared for GitHub |

## How I worked with the AI

1. First I made sure I understood the project and its rules (Prompts 5 and 6).
2. Then I asked the AI to build the simulator and to test it against hand calculations (Prompt 7).
3. Then I asked for a review against the requirements (Prompt 8) and later used my teacher's feedback checklist as the test list (Prompt 16).
4. When the AI found a problem (an unconnected resistor end was not reported), I asked for it to be fixed and the tests to be run again (Prompt 20).
5. When a request went against the project rules (AC components, which the project says are not allowed), the AI explained why it was not added instead of adding it.

---

# Week 1 (26 Nov - 2 Dec): Setup

## First version of this file (committed 30 Nov)

These four prompts were in the first version of this file. The AI assistant used for them and how each one went were not recorded at the time. The working simulator in this repository came from Prompt 7 below.

### Prompt 1: project creation
> Create a web-based DC Circuit Simulator using HTML, CSS, and JavaScript.

- **Result:** not recorded at the time.

### Prompt 2: circuit components
> Add voltage source, resistors, current source, switch, ground, and wires.

- **Result:** not recorded at the time.

### Prompt 3: circuit simulation
> Implement DC circuit simulation and calculate voltage and current.

- **Result:** not recorded at the time.

### Prompt 4: user interface
> Create a simple and user-friendly interface for students.

- **Result:** not recorded at the time.

## Prompts with Claude

### Prompt 5: understand the project
- **Date:** 30 Nov 2026, 5:09 pm
- **Prompt** (project PDF attached):
  > yh mera semester project ha mujhy btao mh ny kya karna ha in roman urdu
- **English meaning:** "This is my semester project. Tell me what I have to do, in Roman Urdu."
- **What the AI did:** Read the PDF and explained what to build (schematic editor, nodal-analysis solver with clear errors, animation, two extras), the milestones, the rules (individual project, a commit every week, PROMPTS.md, 10-minute viva), the grading split (simulator 40%, report 20%, prompts and repository 15%, viva 15%, demo 10%) and what to do in week one.
- **Result: worked.**

### Prompt 6: get the first prompt from the PDF
- **Date:** 30 Nov 2026, 5:10 pm
- **Prompt:**
  > prompt likho jo pdf mh mention ha
- **English meaning:** "Write the prompt that is mentioned in the PDF."
- **What the AI did:** Copied the exact first prompt from page 3 of the PDF ("Build a single-page web app in plain HTML, CSS and JavaScript ... start with one source and two resistors in series") and listed what to do next: read the code structure, test 12 V with two 1 kΩ resistors (it must give 6 mA), and log the prompt here.
- **Result: worked.**

### Prompt 7: build the whole simulator
- **Date:** 30 Nov 2026, 5:13 pm
- **Prompt:**
  > ab exactly mujhy yh website web application ya software design kar k do aur koi mistake na ho plz plz. bht important project ha
- **English meaning:** "Now design this website / web application / software for me exactly, with no mistakes please. It is a very important project."
- **What the AI did:** Built one self-contained `index.html` (about 900 lines of plain HTML, CSS and JavaScript) with:
  - **Editor:** a grid where I can place a voltage source, resistors, a switch, a current source, ground and wires; drag to place, set values (for example 4.7k or 10m), rotate (R), delete (Del), undo and redo (Ctrl+Z / Ctrl+Y), save and load as a JSON file, and an examples menu.
  - **Solver:** modified nodal analysis. Grid points joined by wires become nodes. Each node gets one KCL equation (a resistor adds conductance 1/R, a current source goes to the right-hand side). Each voltage source or closed switch adds one extra equation V(a) - V(b) = V. The system is solved by Gaussian elimination.
  - **Errors:** missing ground, floating node (no path to ground), shorted source, invalid or zero resistance.
  - **Animation:** moving dots on wires and parts that show the direction and size of current, live node-voltage and current labels, and a switch that can be clicked while the simulation runs.
  - **Two extras:** a current source and a power table (power absorbed or supplied by each part; the total must be 0).
- **Tests run by the AI**, all matching hand calculation:

  | Circuit | Expected result |
  |---|---|
  | 12 V, 1 kΩ + 1 kΩ in series | 6 mA, nodes at 12 V and 6 V |
  | 12 V, 1 kΩ ‖ 2 kΩ | 12 mA + 6 mA = 18 mA |
  | 10 V, 1 kΩ + (2 kΩ ‖ 2 kΩ) | 5 mA, 2.5 mA in each parallel branch |
  | 2 mA current source into 1 kΩ ‖ 2 kΩ | 1.333 V |
  | 12 V, switch, 1 kΩ | 12 mA closed, 0 mA open |

  It also tested the error cases and checked that power supplied equals power absorbed.
- **Result: worked.** For the report I still recheck these circuits by hand, and I read the `solveCircuit` function so I can explain it in the viva.

### Prompt 8: review the code against the requirements
- **Date:** 30 Nov 2026, 6:07 pm
- **Prompt:**
  > Review the existing DC Circuit Simulator against my project requirements. Do not rebuild the project. First inspect the existing code and identify which features are implemented and which are missing or not working. Check nodal analysis, floating-node errors, shorted-source errors, missing-ground errors, component rotation, save/load, undo, switch operation during simulation, and current animation. Give me a detailed checklist before making any changes.
- **What the AI did:** Read all of `index.html` and the project PDF again. The written checklist was not finished in that session.
- **Result: partly.** The checklist was completed later, using my teacher's feedback checklist (Prompt 16).

---

# Week 2 (3 - 9 Dec): Solver

### Prompt 9: give the AI access to the website
- **Date:** 9 Dec 2026, 10:12 pm
- **Prompt:**
  > yr ab mh ap ko apni website ka access kaisay do taky ap andar ja kar kuch aur changes kr saky
- **English meaning:** "How do I give you access to my website so you can go in and make more changes?"
- **What the AI did:** Explained that no website access is needed because the whole project is one file (`index.html`): changes are made to that file and sent back. It also explained how a GitHub repository can be attached to the session, and that the AI cannot log in to my accounts.
- **Result: worked.**

### Prompt 10: my username and how to share the repository link
- **Date:** 9 Dec 2026, 10:13 pm
- **Prompt:**
  > acha abi btao k mera username kya ha aur repo ka link kaisay share karo
- **English meaning:** "Okay, now tell me what my username is and how to share the repository link."
- **What the AI did:** Tried to look up my GitHub account and found that none was linked to the session, so it could not know my username. It explained how to find the username and how to copy the repository link.
- **Result: partly** (it could not look up the username itself, but the steps were correct).

### Prompt 11: share the repository link
- **Date:** 9 Dec 2026, 10:18 pm
- **Prompt:**
  > https://github.com/areelsyed555/DC-Circuit_Simulator dakho link yh ha kyn k yh mh ny sir ko bhjna
- **English meaning:** "Look, this is the link, because I have to send it to sir."
- **What the AI did:** Opened the public repository (read only) and checked it. `index.html` was the same file it had built, `README.md` and `PROMPTS.md` existed, and there was one commit. It warned that the old PROMPTS.md only had generic prompts without "worked or not", that a commit is needed every week, that the teacher must be added as a collaborator, and that the live GitHub Pages link must be checked.
- **Result: worked.**

### Prompt 12: add the teacher as a collaborator
- **Date:** 9 Dec 2026, 10:22 pm
- **Prompt:**
  > do collabortaors aur add karny kaisay karo
- **English meaning:** "How do I add collaborators?"
- **What the AI did:** Gave the steps: repository, Settings, Collaborators, Add people, enter the teacher's username, wait for the invitation to be accepted.
- **Result: worked.** The Manage access page afterwards showed `habibwajid` as a Collaborator.

### Prompt 13: can I add more collaborators
- **Date:** 9 Dec 2026, 10:25 pm
- **Prompt** (photo of the Manage access page attached):
  > Kya edr sy aur collaborator add karo
- **English meaning:** "Can I add more collaborators from here?"
- **What the AI did:** Said yes, with the Add people button, but that nobody else is needed because it is an individual project, and that the teacher's invitation had already been accepted.
- **Result: worked.**

### Prompt 14: is my public repository safe
- **Date:** 9 Dec 2026, 10:39 pm
- **Prompt:**
  > mujhy yh btao nk meri repository public ha koi meri repository mh change tu ni kar sakta na
- **English meaning:** "Tell me: my repository is public, nobody can make changes in it, right?"
- **What the AI did:** Explained that public means anyone can view and copy, but only the owner and collaborators can change files. Other people can only fork it or send a pull request, which I must approve. It advised turning on two-factor authentication and keeping the repository public so the GitHub Pages link works.
- **Result: worked.**

### Prompt 15: light/dark theme and AC components
- **Date:** 9 Dec 2026, 10:42 pm
- **Prompt:**
  > yh tao jo ham ny websote bnai us mh main changing karna chata mh jab circuit simulation ho tu light aur dark theme dono ka option ho baqi componemts sary theek hn bas kuch ac components bi add kar do
- **English meaning:** "About the website we made, I want a change: while the circuit simulation runs there should be a light and a dark theme option. All the other components are fine, just add some AC components too."
- **What the AI did:** Added a light/dark theme button. It works while the simulation is running, remembers my choice, and starts in the computer's own theme the first time. Tests checked that the colours change on the page and on the drawing, that the solver results are unchanged, and that the older tests still pass.
  It did **not** add AC components, because the project PDF says "DC only. No capacitors, inductors or AC", and a DC solver would give wrong answers for AC.
  The theme was built on 9 Dec; the file was sent to me, and the AC decision explained, on 19 Dec (Prompt 16).
- **Result: partly** (theme yes; AC deliberately not added).

---

# Week 3 (10 - 16 Dec): Editor

No prompts used this week.

---

# Week 4 (17 - 23 Dec): Animation

### Prompt 16: my marks and the teacher's feedback checklist
- **Date:** 19 Dec 2026, 1:31 pm
- **Prompt** (two screenshots attached: the Week 1 marks list and the "Next checklist" feedback, Part 1: solver):
  > Es week ki yh update ha es project ki mery 13 marks hn 2 marks detect hwy List mh dakho 2026-EE-142 Mera registration number ha name Syed Areel Hassan Gardazi ha Aur Sath Jo mh ny pic 1 share ki wo feedback ha
- **English meaning:** "This is this week's update for the project: I have 13 marks, 2 were deducted. Look in the list, 2026-EE-142 is my registration number. The picture I shared with it is the feedback."
- **What the AI did:** Found my row (simulator 10, prompts 1 of 3, repository 2, total 13) and explained that the 2 lost marks were for PROMPTS.md. It then tested all 5 items of the teacher's checklist on the simulator without changing it:

  | Checklist item | Expected | Result |
  |---|---|---|
  | Series-parallel, 12 V → 1 kΩ → (1 kΩ ‖ 1 kΩ) | 8 mA, 4 mA per branch, 4 V across the pair | pass |
  | Two sources, 10 V and 15 V with 1 kΩ each, 1 kΩ from A to ground | A = 8.33 V, 1.67 mA and 6.67 mA | pass |
  | Bridge, 12 V, 1 kΩ/2 kΩ and 2 kΩ/1 kΩ, 1 kΩ across | 6.86 V, 5.14 V, 1.71 mA, 8.57 mA | pass |
  | Edit and delete: change one 1 kΩ to 2 kΩ in the 6 mA circuit | 4 mA | pass |
  | Clear errors: no ground, shorted source | message, no NaN or crash | pass |
  | Clear error: unconnected resistor end | message, no NaN or crash | **not reported (fixed in Prompt 20)** |

  It also sent the updated `index.html` (with the theme button) and explained that AC components were not added, suggesting an ammeter and voltmeter as allowed extras instead.
- **Result: worked**, with one problem found.

### Prompt 17: where to upload the files
- **Date:** 19 Dec 2026, 1:35 pm
- **Prompt:**
  > ab yh files kidr oaste karo mh github per
- **English meaning:** "Now where do I paste these files on GitHub?"
- **What the AI did:** Gave the upload steps: Add file, Upload files, choose `index.html` and `PROMPTS.md` in the main folder of the repository, commit to main, then check the live link.
- **Result: worked.**

### Prompt 18: weekly prompts and commits
- **Date:** 19 Dec 2026, 1:38 pm
- **Prompt** (a voice message from my teacher, typed in Hindi, here written in the Latin alphabet):
  > Ek-ek cheez to kyunki jo abhi voice message aaya hai sir ka usmein ye likha hai ki aapne weekly basis mein prompts add karne aur saath commit bhi change karne hain. To commit vagairah bhi sab kuch karke do aur mujhe ye batao ki ye files ab main kidhar upload karun taki mere jo repository hai udhar sab kuch show ho jaye aur prompts sab kuch detail in detail likh kar bhejo.
- **English meaning:** "One thing at a time. My teacher's voice message says I must add prompts every week and also commit. So do the commits and everything, tell me where to upload these files so that everything shows in my repository, and write all the prompts in full detail."
- **What the AI did:** Rewrote this PROMPTS.md week by week with every prompt in detail. It could not commit or push for me, because no GitHub account is linked to the AI session, so I make the commits myself on GitHub.
- **Result: partly** (the detailed prompt log was done; the commits are made by me).

### Prompt 19: let the AI update the repository itself
- **Date:** 19 Dec 2026, 1:41 pm
- **Prompt:**
  > mh ap ko allow karta hoon ap meri repository khol kar khud update kar do website bi simulator bi update kar do
- **English meaning:** "I allow you: open my repository and update it yourself, update the website and the simulator."
- **What the AI did:** Tried to attach the repository with write access and was refused with "link your GitHub account", because no account is linked to the session. It explained how to connect it (claude.ai Settings, Connectors, GitHub, access to this one repository only) and warned me never to send a password or token in the chat. The website (GitHub Pages) updates by itself from the repository, so only the files must be committed.
- **Result: no** (the AI could not push, so I upload the files myself until GitHub is connected).

### Prompt 20: fix the unconnected resistor end
- **Date:** 19 Dec 2026, 1:43 pm
- **Prompt:**
  > yes
- **English meaning:** My answer to the AI's question: "Should the fix for the unconnected resistor end from the teacher's checklist be included in the update?"
- **What the AI did:** Added a new solver check. If a part has an end that touches nothing else and is not grounded, the simulator now shows "Unconnected end: R2 has an end at column 12, row 4 that is not connected to anything else..." with a red circle at that point, instead of silently showing zero current. Wires and grounded ends are ignored, and an open switch still counts as a connection, so flipping a switch never causes this error. The order of the error checks is now: empty circuit, missing ground, invalid value, unconnected end, floating node, shorted source.
  **Tests:** all four unconnected-end cases (hanging resistor, gap in the loop, loop opened, lone resistor) give the new error; a missing ground is still reported first; the five built-in examples, the switch open and closed, all 5 checklist circuits, the light/dark theme and the editor tests still pass.
- **Result: worked.**

### Prompt 21: how to give the AI access, step by step
- **Date:** 19 Dec 2026, 1:47 pm
- **Prompt:**
  > mujhy yh btao step by step mh ap ko kaisay acces do
- **English meaning:** "Tell me step by step how I give you access."
- **What the AI did:** Gave seven steps: open Claude settings, go to Connectors, connect GitHub, log in to GitHub, authorize, choose only the `DC-Circuit_Simulator` repository, then tell the AI in the chat. It repeated that a password must never be shared in the chat.
- **Result: worked** (the steps were given; connecting is done by me).

### Prompt 22: what to do with the old prompts file
- **Date:** 19 Dec 2026, 2:13 pm
- **Prompt:**
  > jo purani wali promts ki file ha wo esi tara ho gi ya change karoo
- **English meaning:** "Will the old prompts file stay as it is, or should it be changed?"
- **What the AI did:** Said the old file must be replaced by the new one with the same name (so there is only one PROMPTS.md), that the four old prompts are kept inside the new file, and that every new prompt gets a new entry under its week.
- **Result: worked.**

### Prompt 23: make a good, final prompts file
- **Date:** 19 Dec 2026, 2:14 pm
- **Prompt:**
  > ap promts ki aik achi si file bana kar do beech mh hindi na likhna bht achi ho jo mh udr hi upload karo
- **English meaning:** "Make me one good prompts file, do not write Hindi in the middle, make it very good, so I can upload it there directly."
- **What the AI did:** Rewrote this file in clean English: one table at the top, a weekly summary, prompts numbered 1 to 23 in order, each with date, prompt, English meaning, what the AI did and the result. The one Hindi prompt (Prompt 18) is written in the Latin alphabet with an English meaning.
- **Result: worked.**
