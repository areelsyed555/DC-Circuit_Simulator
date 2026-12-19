# DC Circuit Simulator – Project Status Report

**Student:** Syed Areel Hassan Gardazi  
**Registration Number:** 2026-EE-142  
**Project:** DC Circuit Simulator  
**Technologies:** HTML, CSS, JavaScript  
**AI Assistant:** Claude

---

## Week 1 – Project Setup (26 Nov – 2 Dec)

### Completed Tasks
- Created GitHub account and repository.
- Created the main simulator file (`index.html`).
- Uploaded project files to GitHub.
- Enabled GitHub Pages.
- Published the live simulator website.
- Created README.md documentation.
- Created PROMPTS.md for recording AI prompts.
- Added series, parallel, and mixed circuit examples.
- Sent collaborator invitation to the instructor.
- Built the initial 12 V circuit with two 1 kΩ resistors.
- Verified the circuit current through hand calculations.

### Week 1 Verification
- Supply voltage: 12 V
- Total resistance: 2 kΩ
- Calculated current: 6 mA
- Total power balance: 0 W

**Status: Completed**

---

## Week 2 – Circuit Solver (3 Dec – 9 Dec)

### Completed Tasks
- Implemented circuit-solving functionality.
- Added nodal analysis using the matrix equation G × V = I.
- Implemented node-voltage calculations.
- Implemented branch-current calculations.
- Added support for DC voltage sources.
- Added support for current sources.
- Added power calculations.
- Tested different circuit configurations.
- Improved solver error handling.

### Solver Verification
- Series-parallel circuit.
- Circuit containing two voltage sources.
- Bridge circuit.
- Component editing and deletion.
- Missing ground detection.
- Unconnected resistor-end detection.
- Shorted voltage-source detection.

**Status: Solver developed; further verification and improvements completed in Part 1 checklist.**

---

## Week 3 – Circuit Editor (10 Dec – 16 Dec)

### Completed Tasks
- Developed the schematic editor.
- Added component placement.
- Added resistor and voltage-source support.
- Added wire connections.
- Added component editing.
- Added component deletion.
- Improved circuit editing functionality.
- Added light and dark themes.

### Editor Verification
- Tested component editing.
- Tested component deletion.
- Changed a 1 kΩ resistor to 2 kΩ.
- Verified the resulting current of 4 mA in the 12 V test circuit.

**Status: Core editor features implemented; further improvements may continue.**

---

## Week 4 – Animation and Improvements (17 Dec – 23 Dec)

### Completed Tasks
- Reviewed the teacher's project feedback.
- Updated PROMPTS.md with actual AI prompts and their results.
- Improved error handling for unconnected resistor ends.
- Tested the required Part 1 Solver circuits.
- Checked the expected numerical results.
- Updated the project documentation.
- Improved the simulator's user interface.

### Part 1 – Solver Checklist

1. **Series-Parallel Circuit**
   - Supply: 12 V
   - Total current: 8 mA
   - Branch currents: 4 mA each
   - Parallel combination voltage: 4 V

2. **Two Voltage Sources**
   - Node A: 8.33 V
   - Branch currents: 1.67 mA and 6.67 mA

3. **Bridge Circuit**
   - Upper node: 6.86 V
   - Lower node: 5.14 V
   - Bridge current: 1.71 mA
   - Total current: 8.57 mA

4. **Error Handling**
   - Missing ground.
   - Unconnected resistor end.
   - Shorted voltage source.

5. **Edit and Delete**
   - Changed one 1 kΩ resistor to 2 kΩ.
   - Verified current: 4 mA.

**Part 1 Solver Checklist: Completed**

### Remaining Week 4 Work
- Improve current-flow animation.
- Test animation with different circuits.
- Complete remaining improvements.
- Continue circuit verification.

**Status: In Progress**

---

## Project Technologies

- HTML
- CSS
- JavaScript

## Main Project Features

- DC circuit schematic editor.
- DC voltage sources.
- DC current sources.
- Resistors and wires.
- Circuit connections.
- Nodal analysis solver.
- Node-voltage calculations.
- Branch-current calculations.
- Power calculations.
- Error handling.
- Component editing and deletion.
- Light and dark themes.
- Current-flow animation (improvements ongoing).

## Live Project

https://areelsyed555.github.io/DC-Circuit_Simulator/

## GitHub Repository

https://github.com/areelsyed555/DC-Circuit_Simulator

## Project Documentation

- README.md – Project introduction and instructions.
- PROMPTS.md – AI prompts and their results.
- PROJECT-STATUS.md – Weekly project progress.

## Upcoming Work

- Complete current-flow animation.
- Test additional DC circuits.
- Verify calculations through hand calculations.
- Prepare the final project report.
- Prepare for the project viva.
- Complete final documentation and demonstration.

## Overall Project Status

| Project Phase | Status |
|---|---|
| Week 1 – Setup | Completed |
| Week 2 – Solver | Developed |
| Week 3 – Circuit Editor | Core features implemented |
| Week 4 – Animation | In Progress |
| Part 1 – Solver Checklist | Completed |
| Final Project | In Progress |
