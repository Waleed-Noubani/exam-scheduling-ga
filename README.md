# Exam Scheduling GA

A Genetic Algorithm implementation in Python for solving the university exam timetable scheduling problem.

Built from scratch as part of COMP338 – Artificial Intelligence, Birzeit University.

---

## Problem

Assign 22 exams to 18 available time slots (6 days × 3 slots/day) for 95 students while satisfying the following constraints:

**Hard Constraints**
- No student has two exams at the same time
- No student has more than two exams in one day

**Soft Constraints**
- Avoid scheduling two exams for the same student on the same day
- No student should have four exams across two consecutive days
- Minimize the total number of exam days used

---

## Project Structure

```
ExamSchedulingGA/
├── geneticAlgorithm/
│   ├── fitness.py
│   └── genetic_algorithm.py
├── models/
│   ├── chromosome.py
│   ├── course.py
│   ├── slot.py
│   └── student.py
├── data_loader.py
├── main.py
├── requirements.txt
└── README.md
```

---

## How to Run

**1. Install dependencies**
```bash
pip install -r requirements.txt
```

**2. Add the dataset**

Place `ga_exam_timetable_dataset.xlsx` in the root folder.

**3. Run**
```bash
python main.py
```

---

## GA Parameters

| Parameter       | Value        |
|----------------|--------------|
| Population Size | 100          |
| Generations     | 200          |
| Mutation Rate   | 0.05         |
| Crossover       | Single-Point |
| Selection       | Roulette Wheel |

---

## Results

### Final Schedule
<img width="922" height="661" alt="Screenshot 2026-06-09 140144" src="https://github.com/user-attachments/assets/df335840-5b10-4191-ad5c-c3c8c72c1f05" />

### Convergence Plot
<img width="1086" height="819" alt="Screenshot 2026-06-09 140100" src="https://github.com/user-attachments/assets/7d89795a-534d-40ed-aadb-19552dd8d718" />

The algorithm converges within ~100 generations, eliminating all hard constraint violations and minimizing soft constraint penalties.

---

## Requirements

- Python 3.x
- pandas
- matplotlib
