# Multilevel_feedback_queue
Operation systems Multilevel Feedback Queue Scheduling Algorithm

This project implements a Multi-Level Feedback Queue (MLFQ) CPU scheduling algorithm in C++, simulating how modern operating systems schedule processes using multiple priority queues, time quanta, aging, and preemption.

The program takes process arrival and burst times as input, executes them using MLFQ rules, and outputs:

Queue transitions

Execution timeline

Gantt Chart

Turnaround Time, Waiting Time, and Response Time

Features

Three-level priority queues

1.Q1 (Highest Priority) – Time Quantum = 8

2.Q2 (Medium Priority) – Time Quantum = 16

3.Q3 (Lowest Priority) – FCFS (no time quantum)

**Dynamic priority adjustment**

Processes move down if they exhaust their time quantum
Processes move up (aging) if they wait too long

**Aging mechanism**

Q3 → Q2 after 20 units
Q2 → Q1 after 30 units

**Detailed console output**

Queue states at every time unit
Process execution logs
Queue movement notifications
Gantt Chart visualization
Performance metrics
Completion Time
Response Time (RT)
Average values for all metrics

**Algorithm Overview**

New processes always enter Q1

CPU always selects the highest-priority non-empty queue

**Execution rules:**

Q1 → executes for 8 units
Q2 → executes for 16 units
Q3 → executes until completion

If a process does not finish:
Q1 → Q2
Q2 → Q3

Aging prevents starvation
Long-waiting processes are promoted to higher queues
Simulation continues until all processes complete

**How to Run**
1️⃣ Compile the program-g++ main.cpp -o mlfq
2️⃣ Run the executable-./mlfq
3️⃣ Give Input Format 
