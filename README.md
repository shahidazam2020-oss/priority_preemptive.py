<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,50:243B55,100:0072FF&height=250&section=header&text=PREEMPTIVE%20PRIORITY%20SCHEDULING&fontSize=32&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=PYTHON%20%7C%20OPERATING%20SYSTEMS%20%7C%20CPU%20SCHEDULING&descAlignY=60&descSize=14" width="100%">
</p>

<h1 align="center">⚡ Preemptive Priority CPU Scheduling</h1>

<h3 align="center">A Python Implementation of Operating System Scheduling</h3>

<p align="center">
  Process Management • Priority-Based Execution • CPU Preemption • Performance Analysis
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Domain-Operating%20Systems-0078D4?style=for-the-badge">
  <img src="https://img.shields.io/badge/Algorithm-Preemptive%20Priority-8A2BE2?style=for-the-badge">
  <img src="https://img.shields.io/badge/Interface-Command%20Line-009688?style=for-the-badge">
</p>

<p align="center">
  <a href="https://github.com/shahidazam2020-oss/priority_preemptive.py/stargazers">
    <img src="https://img.shields.io/github/stars/shahidazam2020-oss/priority_preemptive.py?style=social">
  </a>
  <a href="https://github.com/shahidazam2020-oss/priority_preemptive.py/network/members">
    <img src="https://img.shields.io/github/forks/shahidazam2020-oss/priority_preemptive.py?style=social">
  </a>
  <img src="https://img.shields.io/github/last-commit/shahidazam2020-oss/priority_preemptive.py?style=flat-square&color=blue">
  <img src="https://img.shields.io/github/repo-size/shahidazam2020-oss/priority_preemptive.py?style=flat-square&color=success">
  <img src="https://img.shields.io/github/languages/top/shahidazam2020-oss/priority_preemptive.py?style=flat-square&color=yellow">
</p>

<p align="center">
  <a href="https://github.com/shahidazam2020-oss/priority_preemptive.py">
    <img src="https://img.shields.io/badge/GitHub-View%20Repository-181717?style=for-the-badge&logo=github">
  </a>
  <a href="https://github.com/shahidazam2020-oss/priority_preemptive.py/archive/refs/heads/main.zip">
    <img src="https://img.shields.io/badge/Download-Source%20Code-2EA44F?style=for-the-badge&logo=github">
  </a>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-algorithm">Algorithm</a> •
  <a href="#-performance-metrics">Metrics</a> •
  <a href="#-sample-output">Output</a> •
  <a href="#-installation">Installation</a>
</p>

---

# 📑 Table of Contents

- [🌟 Overview](#-overview)
- [🎯 Project Objectives](#-project-objectives)
- [✨ Features](#-features)
- [🧠 Understanding Priority Scheduling](#-understanding-priority-scheduling)
- [⚙️ Algorithm](#️-algorithm)
- [🔄 Scheduling Workflow](#-scheduling-workflow)
- [📊 Performance Metrics](#-performance-metrics)
- [🧪 Input Dataset](#-input-dataset)
- [📈 Sample Results](#-sample-results)
- [🖥️ Program Output](#️-program-output)
- [🏗️ Algorithm Architecture](#️-algorithm-architecture)
- [🛠️ Technology Stack](#️-technology-stack)
- [📁 Repository Structure](#-repository-structure)
- [⚙️ Installation](#️-installation)
- [🚀 How to Run](#-how-to-run)
- [🔍 Code Explanation](#-code-explanation)
- [🧪 Testing and Validation](#-testing-and-validation)
- [⚠️ Limitations](#️-limitations)
- [🚀 Future Improvements](#-future-improvements)
- [📚 Learning Outcomes](#-learning-outcomes)
- [🤝 Contributions](#-contributions)
- [📜 License](#-license)
- [👨‍💻 About the Developer](#-about-the-developer)
- [🔗 Connect With Me](#-connect-with-me)

---

# 🌟 Overview

**Preemptive Priority CPU Scheduling** is a Python-based implementation of a CPU scheduling algorithm used in Operating Systems.

**The algorithm assigns a priority value to each process and selects the highest-priority available process for CPU execution.**

**Unlike non-preemptive scheduling, a currently running process can be interrupted when a higher-priority process becomes available.**

**This project demonstrates how an operating system manages processes according to their priorities and calculates important scheduling performance metrics.**

**The implementation uses a predefined dataset containing five processes and simulates their execution using Python.**

## 📌 Project Information

| Attribute | Description |
|---|---|
| Project Name | Preemptive Priority CPU Scheduling |
| Developer | Shahid Azam |
| Programming Language | Python 3 |
| Project Domain | Operating Systems |
| Algorithm | Preemptive Priority Scheduling |
| Execution Environment | Command Line |
| Input Method | Predefined Dataset |
| Output Method | Terminal |
| Main File | `python priority_preemptive.py` |
| External Dependencies | None |

## 🎯 Project Vision

**To demonstrate CPU scheduling concepts through a practical Python implementation and understand how operating systems allocate CPU execution time among processes with different priorities.**

---

# 🎯 Project Objectives

- Understand CPU scheduling fundamentals.
- Implement preemptive priority scheduling using Python.
- Manage process arrival times.
- Manage CPU burst times.
- Assign priorities to processes.
- Implement priority-based process selection.
- Demonstrate CPU preemption.
- Calculate Completion Time.
- Calculate Turnaround Time.
- Calculate Waiting Time.
- Calculate average scheduling metrics.
- Understand process management in operating systems.

---

# ✨ Features

| Feature | Description |
|---|---|
| ⚙️ Priority-Based Scheduling | Selects the available process with the highest priority |
| 🔄 Process Preemption | Allows a higher-priority process to interrupt execution |
| ⏱️ Arrival Time | Considers process arrival times |
| 💻 Burst Time | Tracks required CPU execution time |
| 🎯 Priority Management | Uses priority values for process selection |
| 📊 Completion Time | Calculates process completion time |
| 📈 Turnaround Time | Calculates process turnaround time |
| ⌛ Waiting Time | Calculates process waiting time |
| 🧮 Average Waiting Time | Calculates average waiting time |
| 📉 Average Turnaround Time | Calculates average turnaround time |
| 🐍 Python Implementation | Uses built-in Python functionality |
| 🎓 Learning-Oriented | Demonstrates important Operating Systems concepts |

---

# 🧠 Understanding Priority Scheduling

**Priority Scheduling is a CPU scheduling technique in which every process is assigned a priority.**

**The CPU selects the highest-priority process among the processes that have arrived and are waiting for execution.**

## Priority Convention

**In this implementation:**

**Lower priority number = Higher priority.**

| Priority | Meaning |
|---|---|
| 1 | Highest Priority |
| 2 | High Priority |
| 3 | Medium Priority |
| 4 | Low Priority |
| 5 | Lowest Priority |

### Example

| Process | Priority |
|---|---:|
| P1 | 3 |
| P2 | 1 |
| P3 | 4 |

**P2 has the highest priority because its priority number is the smallest.**

**Therefore, when these processes are available, P2 is selected first.**

## Preemptive vs. Non-Preemptive Scheduling

| Aspect | Preemptive Priority | Non-Preemptive Priority |
|---|---|---|
| CPU Interruption | Possible | Not possible during execution |
| Process Selection | Highest-priority available process | Highest-priority process when CPU becomes free |
| Execution | Can be interrupted | Continues until completion |
| Responsiveness | Can respond to higher-priority arrivals | Depends on current process completion |
| Complexity | More complex | Relatively simpler |

This repository implements **Preemptive Priority Scheduling**.

---

# ⚙️ Algorithm

**The program simulates CPU scheduling using a time-based approach.**

## Algorithm Steps

1. Initialize the predefined process dataset.
2. Store the number of processes.
3. Initialize remaining burst times.
4. Initialize completion, turnaround and waiting time arrays.
5. Start CPU scheduling.
6. Check which processes have arrived.
7. Identify processes that still have remaining execution time.
8. Select the process with the smallest priority number.
9. Execute the selected process for one time unit.
10. Reevaluate available processes.
11. Preempt the running process if a higher-priority process is available.
12. Continue until all processes are completed.
13. Calculate Completion Time.
14. Calculate Turnaround Time.
15. Calculate Waiting Time.
16. Display the scheduling table.
17. Calculate average waiting and turnaround times.

## Algorithm Pseudocode

```text
START

INITIALIZE process dataset

INITIALIZE remaining burst times

INITIALIZE completion, turnaround and waiting arrays

SET time = 0
SET completed = 0

WHILE completed < number of processes:

    SET current process = NONE

    SET highest priority = INFINITY

    FOR each process:

        IF arrival time <= current time
           AND remaining time > 0:

            IF priority < highest priority:

                highest priority = priority
                current process = process

    IF current process is NONE:

        time = time + 1

    ELSE:

        remaining time = remaining time - 1

        time = time + 1

        IF remaining time == 0:

            completed = completed + 1

            completion time = time

            turnaround time = completion time - arrival time

            waiting time = turnaround time - burst time

DISPLAY process scheduling table

CALCULATE average waiting time

CALCULATE average turnaround time

END
```

---

# 🔄 Scheduling Workflow

**The following diagram explains the scheduling process.**

```mermaid
flowchart TD
    A["Start"]
    B["Initialize Processes"]
    C["Initialize Remaining Burst Times"]
    D["Check Available Processes"]
    E{"Process Available?"}
    F["Select Highest Priority Process"]
    G["Execute for One Time Unit"]
    H["Update Remaining Time"]
    I{"Process Completed?"}
    J["Calculate CT, TAT and WT"]
    K{"All Processes Completed?"}
    L["Increment CPU Time"]
    M["Calculate Average Metrics"]
    N["Display Results"]
    O["End"]

    A --> B --> C --> D --> E

    E -- No --> L
    L --> D

    E -- Yes --> F --> G --> H --> I

    I -- No --> D
    I -- Yes --> J --> K

    K -- No --> D
    K -- Yes --> M --> N --> O
```

## Process Preemption Workflow

```mermaid
flowchart TD
    A["Process Arrives"]
    B["Check Ready Processes"]
    C["Compare Priority Values"]
    D{"Higher Priority Process Available?"}
    E["Preempt Current Process"]
    F["Continue Current Process"]
    G["Execute Selected Process"]
    H["Update Remaining Burst Time"]
    I["Repeat Scheduling"]

    A --> B --> C --> D
    D -- Yes --> E --> G
    D -- No --> F --> G
    G --> H --> I
    I --> B
```

---

# 📊 Performance Metrics

**The program calculates three important process scheduling metrics and two average performance values.**

## 1. Completion Time (CT)

**Completion Time represents the time at which a process finishes execution.**

```text
CT = Time at which the process completes
```

## 2. Turnaround Time (TAT)

**Turnaround Time represents the total time between process arrival and completion.**

**Formula:**

```text
TAT = CT - AT
```

Where:

- CT = Completion Time
- AT = Arrival Time

## 3. Waiting Time (WT)

**Waiting Time represents the total time a process spends waiting for CPU execution.**

**Formula:**

```text
WT = TAT - BT
```

Where:

- TAT = Turnaround Time
- BT = Burst Time

## 4. Average Waiting Time

```text
Average WT = Sum of Waiting Times / Number of Processes
```

## 5. Average Turnaround Time

```text
Average TAT = Sum of Turnaround Times / Number of Processes
```

## Metrics Summary

| Metric | Formula |
|---|---|
| Completion Time | Time at process completion |
| Turnaround Time | CT - AT |
| Waiting Time | TAT - BT |
| Average Waiting Time | ΣWT / N |
| Average Turnaround Time | ΣTAT / N |

---

# 🧪 Input Dataset

**The program currently uses the following predefined dataset.**

| PID | Arrival Time (AT) | Burst Time (BT) | Priority |
|---|---:|---:|---:|
| P1 | 0 | 10 | 3 |
| P2 | 2 | 5 | 1 |
| P3 | 4 | 3 | 4 |
| P4 | 6 | 8 | 2 |
| P5 | 8 | 1 | 5 |

## Input Parameters

| Parameter | Description |
|---|---|
| PID | Unique process identifier |
| AT | Arrival Time |
| BT | Burst Time |
| PR | Priority |
| CT | Completion Time |
| TAT | Turnaround Time |
| WT | Waiting Time |

---

# 📈 Sample Results

**The following results are calculated from the predefined dataset and the implemented scheduling logic.**

| PID | AT | BT | Priority | CT | TAT | WT |
|---|---:|---:|---:|---:|---:|---:|
| P1 | 0 | 10 | 3 | 23 | 23 | 13 |
| P2 | 2 | 5 | 1 | 7 | 5 | 0 |
| P3 | 4 | 3 | 4 | 26 | 22 | 19 |
| P4 | 6 | 8 | 2 | 15 | 9 | 1 |
| P5 | 8 | 1 | 5 | 27 | 19 | 18 |

## Average Performance

| Performance Metric | Result |
|---|---:|
| Average Waiting Time | 10.20 |
| Average Turnaround Time | 15.60 |

## Execution Timeline

**The following Gantt chart represents the execution order.**

```text
0     2     7       15       23    26   27
| P1  | P2  |  P4   |   P1   | P3 | P5 |
```

## Performance Analysis

- P2 executes first after arriving because it has the highest priority.
- P4 preempts P1 when P4 becomes available.
- P1 resumes after P4 completes.
- P3 and P5 execute after the higher-priority processes finish.
- P5 has the longest waiting time relative to its burst time in this example.

---

# 🖥️ Program Output

**The program displays a process scheduling table containing:**

- Process ID.
- Arrival Time.
- Burst Time.
- Priority.
- Completion Time.
- Turnaround Time.
- Waiting Time.
- Average Waiting Time.
- Average Turnaround Time.

**Example output format:**

```text
PID     AT      BT      PR      CT      TAT     WT

P1      0       10      3       23      23      13
P2      2       5       1       7       5       0
P3      4       3       4       26      22      19
P4      6       8       2       15      9       1
P5      8       1       5       27      19      18

Average Waiting Time = 10.2
Average Turnaround Time = 15.6
```

---

# 🏗️ Algorithm Architecture

**The implementation uses Python lists and dictionaries to maintain process information and scheduling state.**

## Main Data Structures

| Variable | Purpose |
|---|---|
| `processes` | Stores process information |
| `remaining` | Stores remaining burst times |
| `completion` | Stores completion times |
| `turnaround` | Stores turnaround times |
| `waiting` | Stores waiting times |
| `time` | Tracks CPU execution time |
| `completed` | Tracks completed processes |
| `current` | Stores the selected process index |
| `highest_priority` | Tracks the best available priority |

## Architecture Diagram

```mermaid
flowchart TD
    A["Python Program"]
    B["Predefined Process Dataset"]
    C["Process Information"]
    D["Remaining Burst Time"]
    E["Priority Selection"]
    F["CPU Execution"]
    G["Preemption Check"]
    H["Completion Detection"]
    I["Metric Calculation"]
    J["Terminal Output"]

    A --> B --> C --> D --> E
    E --> F --> G
    G --> E
    G --> H
    H --> I --> J
```

---

# 🛠️ Technology Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Operating%20Systems-0078D4?style=for-the-badge">
  <img src="https://img.shields.io/badge/CPU%20Scheduling-8A2BE2?style=for-the-badge">
  <img src="https://img.shields.io/badge/Command%20Line-000000?style=for-the-badge&logo=windowsterminal&logoColor=white">
</p>

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| Python Lists | Process information storage |
| Python Dictionaries | Process data organization |
| Loops | Scheduling simulation |
| Conditional Statements | Priority selection |
| Arithmetic Operations | Performance calculations |
| Terminal | Program output |

## Dependencies

**This project uses Python's built-in functionality.**

**No external Python packages are required.**

---

# 📁 Repository Structure

```text
priority_preemptive.py/
│
├── python priority_preemptive.py
│
└── README.md
```

## File Description

| File | Description |
|---|---|
| `python priority_preemptive.py` | Main Python implementation |
| `README.md` | Project documentation |

---

# ⚙️ Installation

## Requirements

- Python 3 installed.
- Command Prompt or Terminal.
- Git installed (optional).

## Step 1 — Install Python

Download Python:

https://www.python.org/downloads/

Verify installation:

```bash
python --version
```

Alternatively:

```bash
python3 --version
```

## Step 2 — Clone Repository

```bash
git clone https://github.com/shahidazam2020-oss/priority_preemptive.py.git
```

## Step 3 — Navigate to Project Directory

```bash
cd priority_preemptive.py
```

---

# 🚀 How to Run

**The Python filename contains a space, so quotation marks are required.**

## Windows

```bash
python "python priority_preemptive.py"
```

## Linux / macOS

```bash
python3 "python priority_preemptive.py"
```

## Alternative: Rename the Python File

For easier execution, rename:

```text
python priority_preemptive.py
```

To:

```text
priority_preemptive.py
```

Then run:

```bash
python priority_preemptive.py
```

## Expected Result

**The program executes the predefined process dataset and displays the scheduling table and average performance metrics.**

---

# 🔍 Code Explanation

## 1. Process Dataset

**The program stores process information using Python dictionaries.**

```python
processes = [
    {"pid": "P1", "arrival": 0, "burst": 10, "priority": 3},
    {"pid": "P2", "arrival": 2, "burst": 5, "priority": 1},
    {"pid": "P3", "arrival": 4, "burst": 3, "priority": 4},
    {"pid": "P4", "arrival": 6, "burst": 8, "priority": 2},
    {"pid": "P5", "arrival": 8, "burst": 1, "priority": 5}
]
```

## 2. Remaining Burst Time

**The program initializes the remaining execution time for every process.**

```python
remaining = [p["burst"] for p in processes]
```

## 3. Process Selection

**The algorithm checks whether a process has arrived and still has remaining execution time.**

```python
if processes[i]["arrival"] <= time and remaining[i] > 0:
```

**It then selects the process with the smallest priority number.**

```python
if processes[i]["priority"] < highest_priority:
    highest_priority = processes[i]["priority"]
    current = i
```

## 4. CPU Execution

**The selected process executes for one time unit.**

```python
remaining[current] -= 1
time += 1
```

**This allows the algorithm to reconsider process priorities at each time unit.**

## 5. Completion Time

**When the remaining burst time reaches zero:**

```python
completion[current] = time
```

## 6. Turnaround Time

```python
turnaround[current] = (
    completion[current] - processes[current]["arrival"]
)
```

## 7. Waiting Time

```python
waiting[current] = (
    turnaround[current] - processes[current]["burst"]
)
```

## 8. Average Metrics

```python
Average_WT = total_wt / n

Average_TAT = total_tat / n
```

---

# 🧪 Testing and Validation

**The following test scenarios are recommended for evaluating the algorithm.**

| Test Case | Scenario | Expected Behavior |
|---|---|---|
| TC01 | Single process | Process completes successfully |
| TC02 | Different priorities | Highest-priority process executes first |
| TC03 | Different arrival times | Processes execute after arrival |
| TC04 | Higher-priority arrival | Running process is preempted |
| TC05 | Equal priorities | First encountered eligible process is selected |
| TC06 | CPU idle time | Simulation advances until a process arrives |
| TC07 | Multiple processes | All processes complete |
| TC08 | Zero burst time | Requires additional input handling |

**These are recommended test scenarios; automated test files are not currently included in the repository.**

---

# ⚠️ Limitations

| Area | Current Limitation |
|---|---|
| Input Method | Uses a predefined dataset |
| User Interface | Terminal-based |
| Gantt Chart | Not generated by the program |
| Response Time | Not calculated |
| Aging | Not implemented |
| Input Validation | Not implemented |
| Dynamic Process Management | Not supported |
| Algorithm Comparison | Only preemptive priority scheduling is implemented |
| Data Export | CSV and PDF export are not implemented |

---

# 🚀 Future Improvements

**The following enhancements could extend the project.**

## Proposed Development Roadmap

- [ ] ⌨️ Add interactive process input.
- [ ] 📊 Generate Gantt Chart visualization.
- [ ] ⏱️ Implement Response Time calculation.
- [ ] ⚖️ Implement Aging to reduce starvation.
- [ ] 🔄 Add Non-Preemptive Priority Scheduling.
- [ ] 📚 Add FCFS Scheduling.
- [ ] 📈 Add Shortest Job First Scheduling.
- [ ] 🔁 Add Round Robin Scheduling.
- [ ] 📊 Compare multiple scheduling algorithms.
- [ ] 🖥️ Develop a graphical user interface.
- [ ] 📄 Export scheduling results to CSV.
- [ ] 📑 Generate PDF reports.
- [ ] 🧪 Add automated unit tests.
- [ ] 🔐 Improve input validation.

## Future Development Roadmap

```mermaid
flowchart TD
    A["Current Python Implementation"]
    B["Interactive Process Input"]
    C["Gantt Chart Visualization"]
    D["Response Time Calculation"]
    E["Starvation Prevention"]
    F["Additional Scheduling Algorithms"]
    G["Graphical User Interface"]
    H["Advanced CPU Scheduling Simulator"]

    A --> B --> C --> D --> E --> F --> G --> H
```

**These are proposed improvements, not currently implemented features.**

---

# 📚 Learning Outcomes

**This project provides practical exposure to important computer science concepts.**

## Operating Systems

- CPU Scheduling.
- Process Management.
- Priority Scheduling.
- Preemptive Scheduling.
- Process Execution.
- Ready Queue Concepts.

## Python Programming

- Lists.
- Dictionaries.
- Loops.
- Conditional Statements.
- Variables.
- Arithmetic Operations.
- Algorithm Implementation.

## Performance Analysis

- Completion Time.
- Turnaround Time.
- Waiting Time.
- Average Waiting Time.
- Average Turnaround Time.

---

# 🤝 Contributions

**Contributions, suggestions, and improvements are welcome.**

## How to Contribute

1. Fork this repository.
2. Clone your fork.
3. Create a new branch.
4. Make your changes.
5. Test the implementation.
6. Commit your changes.
7. Submit a Pull Request.

## Git Commands

```bash
git checkout -b feature/scheduling-improvement

git add .

git commit -m "Improve priority scheduling implementation"

git push origin feature/scheduling-improvement
```

---

# 📜 License

**No formal open-source license is currently specified in this repository.**

**If you intend to distribute the project for public reuse, consider adding an appropriate license.**

**Until a license is provided, permission should not be assumed for redistribution or modification.**

---

# 👨‍💻 About the Developer

<h2 align="center">Shahid Azam</h2>

<h3 align="center">Computer Science Researcher | Artificial Intelligence | Python Developer</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Developer-Shahid%20Azam-0072FF?style=for-the-badge&logo=github&logoColor=white">
  <img src="https://img.shields.io/badge/Field-Computer%20Science-8A2BE2?style=for-the-badge">
</p>

I am Shahid Azam, a Computer Science researcher interested in developing practical software solutions and exploring technologies in Artificial Intelligence, Machine Learning, Deep Learning, and Software Development.

This project represents my practical work in Operating Systems and Python-based algorithm implementation.

## 🎓 Academic Background

- MS Computer Science.
- Specialization in Artificial Intelligence.
- Institute of Management Sciences, Peshawar, Pakistan.

## 🔬 Research and Technical Interests

- Artificial Intelligence.
- Machine Learning.
- Deep Learning.
- Python Development.
- Computer Vision.
- Natural Language Processing.
- Operating Systems.
- Algorithm Design.

---

# 🔗 Connect With Me

<p align="center">
  <a href="https://github.com/shahidazam2020-oss">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white">
  </a>
  <a href="https://www.linkedin.com/in/shahid-azam-mughal-787b58235">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white">
  </a>
  <a href="https://www.researchgate.net/profile/Shahid-Azam-5">
    <img src="https://img.shields.io/badge/ResearchGate-Research-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white">
  </a>
  <a href="https://orcid.org/0009-0001-6825-8863">
    <img src="https://img.shields.io/badge/ORCID-Profile-A6CE39?style=for-the-badge&logo=orcid&logoColor=white">
  </a>
  <a href="https://t.me/shahiduoch">
    <img src="https://img.shields.io/badge/Telegram-Contact-26A5E4?style=for-the-badge&logo=telegram&logoColor=white">
  </a>
</p>

---

# ⭐ Support This Project

**If you find this project useful:**

- ⭐ Star this repository.
- 🍴 Fork the project.
- 💡 Share your suggestions.
- 🤝 Contribute improvements.
- 🔗 Share it with the developer community.

**Your support and feedback are appreciated!**

---

<p align="center">

### ⚡ Understand Processes. Prioritize Execution. Explore Operating Systems.

**Python • CPU Scheduling • Operating Systems • Algorithm Design**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0072FF,50:243B55,100:141E30&height=130&section=footer" width="100%">

**Developed by Shahid Azam**

**Built with ❤️ using Python**

</p>
