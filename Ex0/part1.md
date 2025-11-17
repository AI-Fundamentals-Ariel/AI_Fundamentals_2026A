# Assignment: Elevator Scheduling – Part 1  
### Problem Modeling, Algorithms & Class Design (No Implementation)

---

## **Overview**
This assignment serves as preparation for the upcoming AI course projects.  

Your task is to **analyze, model, and design** a smart elevator system for a multi-floor building.  
**No code is required in Part 1.**

---

# **1. Problem Description – Smart Elevator System**

We consider a building with:
- A minimum floor (may be negative)
- A maximum floor
- Every floor in between exists  
- Floors ≤ 0 are entrance/exit floors  
- Floors ≥ 1 are residential/office floors

The building contains **one or more elevators**.  
For simplicity, each elevator can reach every floor.

Each elevator has:
- Start movement time  
- Stop time  
- Speed (floors per second)  
- A current state: `UP`, `DOWN`, or `REST`

Users select their **destination floor outside the elevator** (smart elevator behavior).  
The system must assign the best elevator for each call.

---

# **2. Optimization Goal**
Given a stream of elevator calls (source → destination):

> **Assign an elevator to each call such that the total arrival time is minimized.**

Arrival time = seconds from the moment a call is created until the elevator reaches the destination.

This is an **online scheduling problem**, where decisions must be made immediately.

---

# **3. General Notes**
- Elevators may stop at intermediate floors only if it does not "overshoot" the required direction.
- When an elevator is idle, it remains at its current floor in `REST` mode.
- A call is classified as:
  - **UP call** if destination > source  
  - **DOWN call** if destination < source
- In a full online solution, once an elevator is assigned to a call, it **cannot be changed**.

---

# **4. Assignment Tasks – Part 1 (No Code)**

## **Task 1 — Literature Review**
Find at least **three** relevant research works, articles, or project descriptions related to elevator optimization or scheduling.
For each reference include:
- Title
- Link
- 2–3 sentences explaining its relevance

---

## **Task 2 — Offline vs Online Algorithms**
Explain the difference between:
- **Offline algorithm**: full input known in advance  
- **Online algorithm**: input arrives in real-time; decision must be immediate

Then:

### **Write a clear OFFLINE algorithm**  
for assigning calls to elevators assuming all calls are known beforehand.

---

## **Task 3 — Online Algorithm**
Write a clear and simple **ONLINE algorithm**  
that assigns an elevator for each call immediately upon receiving it,  
without the ability to change past decisions.

---

## **Task 4 — UML Class Diagram (Design Only, No Code)**
Define the main classes needed for the solution.  
Examples may include:
- `Building`
- `Elevator`
- `ElevatorCall`
- `Scheduler` or `Dispatcher`
- Additional helper classes as needed

For each class, specify in UML:
- Attributes (fields)
- Methods
- Relationships (association / inheritance / composition)

---

## **Task 5 — JUnit Test Planning (No Code)**
Describe how you would test the system once implemented:
- Which classes should be tested?
- What should be validated?
- Example test ideas:
  - Elevator travel time calculation  
  - Correct scheduling of a single call  
  - Handling multiple simultaneous calls  
  - State transitions (`UP`, `DOWN`, `REST`)  
  - Comparing online vs offline strategies  

No need to write real JUnit code—only test planning.

---

# **5. Submission Instructions**
Submit a **single PDF** containing all 5 tasks.  
At the top of the document write:
- **Full names of all participants**
- **ID numbers**

Submit the PDF through **Moodle**.

---

# **Appendix A — Input/Output Format**

Input is provided as CSV files representing elevator calls.  
Each line includes:

Name, Time, s, d, f, a


Relevant input columns:
- **Time** – time (seconds) when the call was made  
- **s** – source floor  
- **d** – destination floor  

Other fields:
- **f** – status flag (ignore)  
- **a** – assigned elevator (your output)

### **Output Format**
Return a CSV with the same structure, except:
- Column **a** (currently `-1`) must contain your assigned elevator index.

#### Example:
Elevator call, 0.4374, 0, 1, 0, -1

---

