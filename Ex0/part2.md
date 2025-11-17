# Assignment: Elevator Scheduling – Part 2  
### Classes, Interfaces, Abstraction & Online Algorithm Implementation
---

## 1. Overview

This assignment is a continuation of **Assignment 0 – Part 1**.

- **Part 1**: Problem modeling, planning, UML class diagram, algorithm design (no code).  
- **Part 2**: Implementing the classes, interfaces, and the **online elevator scheduling algorithm** as a working Java project.

  
You will now:
- Implement the **online algorithm** you designed.
- Integrate it into the given simulator project.
- Run experiments on multiple scenarios.
- Analyze performance and document your results.

---

## 2. Problem Reminder – Smart Elevator System

We model a building (`Building`) with:
- A **minimum floor** (can be negative)
- A **maximum floor**
- All floors between them exist

In each building there is **one or more elevators** (`Elevator`).  
For simplicity, **each elevator can reach every floor**.

Each elevator has:
- Stop time (open/close doors)
- Start/stop movement time
- Speed (floors per second)
- State: `UP`, `DOWN`, or `REST`  
- If no calls are assigned → elevator stays in place in `REST` state.

We assume **smart elevators**:
- The user selects the **destination floor outside the elevator**.
- The system must **immediately assign** a specific elevator to handle the call (source → destination).
- The elevator first goes to the **source floor**, then to the **destination floor**.

A call is:
- **UP call** if `destination > source`  
- **DOWN call** if `destination < source`

You may allow elevators to stop at intermediate floors, **as long as** the stop does not "pass" the point where it should have already served its assigned calls.  
For example, if an elevator is going from floor 1 to floor 12, it may stop at floor 5 on the way **if it has not yet passed floor 5**.

---

## 3. Optimization Goal (Same as Part 1)

Given a sequence of elevator calls over time:

> The system should assign elevators to calls in a way that **minimizes the total arrival time**.

- **Arrival time** for a call = time (in seconds) between the moment the call is created and the moment the elevator reaches the **destination floor**.
- We consider **online algorithms only**:
  - When a new call arrives, we must immediately decide which elevator will serve it.
  - Once assigned, the decision **cannot be changed later**.

There is **no need to implement an offline algorithm** in this part.

---

## 4. Relationship to Part 1

Your **Part 1 document** (modeling + UML + algorithms) now becomes the **design document** for this implementation.

In this part you should:
- **Reuse and adapt** your design from Part 1.
- Emphasize the classes that implement your **online scheduling algorithm**.
- Update the UML / design if necessary (e.g., if you refactor or add helper classes).

Your final documentation for this assignment should include:
- The updated description from Part 1 (with any necessary corrections).
- The details of your **implemented algorithm** and its **performance results**.

---

## 5. Setup – Project & Simulator
- 

You are required to:
1. **Download** the project fron the moodle
2. **Import** it as a Java project in your IDE.
3. Notice that some of the code is provided as a **JAR file**.  
   This JAR is the **simulator**, which:
   - Simulates building behaviour.
   - Allows you to run simple algorithms provided with the project.
   - Allows you to test your own algorithm.

Look at the provided `main` file:
- It shows how to:
  - Load input calls.
  - Create a building and elevators.
  - Create a sample algorithm (e.g., "Sabbath Elevator" / simple strategy).
  - Run the simulation for a given time interval.

The simulator prints:
- Scenario number
- Total waiting time
- Average waiting time per call
- Number of uncompleted calls
- Code owners' ID numbers
- A "certificate" (hash) of the results

Example output:

```text
Ex0 - OOP Simulator
Time: start: 0.0,  end: 1000.0,  dt: 1.0
Building: ex0.simulator.Builging_A [-2,10]
0) ex0.simulator.Elevator_A, Elev_0, speed: 1.0, open/close: 2.0,  start/stop: 3.0
1) ex0.simulator.Elevator_A, Elev_1, speed: 1.0, open/close: 2.0,  start/stop: 3.0
Call log: Elevetor log, size: 100
************* Simulation Ended ************
Code Owners,123456789,  Case,2,  Total waiting time: 11785.792822120187,  
average waiting time per call: 117.85792822120187,  unCompleted calls,10,  
certificate, -4231125461
