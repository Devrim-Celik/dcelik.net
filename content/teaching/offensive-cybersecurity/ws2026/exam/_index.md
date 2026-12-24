---
title: "Exam"
---
[← Back to the course](../)

The course concludes with a **written exam**. This page explains its format and the rules of each question type, and links a practice exam so you know what to expect. The real exam has more questions; the practice version exists only to make the format and constraints familiar, not to cover the full breadth of material.

## Exam dates
There are two sittings. You take the first; the second (*Nachschreibeklausur*) is the resit, for students who miss or do not pass the first.

| Sitting | Date | Time |
|---|---|---|
| First exam | 05.03.2027 | 12:00 to 15:00 |
| Resit | 02.04.2027 | 12:00 to 15:00 |

## Practice exam
[Download the practice exam (PDF)](/exam/mock_exam_general.pdf)

Work through it under exam-like conditions to get a feel for the three question types below.

## Relevant boxes
The practical boxes we work through in the tutor sessions are exam relevant. You should understand how each one is solved: the full path and why each step works, not memorising flags or exact commands. The technical analysis part below draws on exactly this kind of reasoning.

Current list:

- [Cheese CTF](https://tryhackme.com/room/cheesectfv10): relevant from the initial foothold onward. The path up to the foothold (sqlmap and the PHP chain) is outside the course material.
- [Kenobi](https://tryhackme.com/room/kenobi)
- [RootMe](https://tryhackme.com/room/rrootme)
- [Pickle Rick](https://tryhackme.com/room/picklerick)

Further boxes become relevant as they are released: three custom boot2root boxes and additional TryHackMe boxes. This list is updated when they are announced.

## Format
The exam is written (on paper) and split into three parts.

### 1. Multiple choice
Each question may have **one or more** correct answers; you mark the boxes in an answer grid. Scoring is designed so guessing is penalised:

- **+1** for each correctly selected option
- **−0.5** for each incorrectly selected option
- **0** for a correct option you did not select (no reward, no penalty)

Only marks inside the answer grid count. You can revise an answer by circling the box(es) you want: once anything is circled for a question, only the circled boxes are graded and all other marks for that question are ignored.

### 2. Open questions
Short free-text answers written on the provided lines. These test conceptual understanding; for example, explaining the difference between two techniques, or why one is preferable in a given situation. Guidance:

- **Answer the question directly** and precisely.
- **Be concise**; say what matters, leave out the irrelevant.
- **Legibility matters**; answers that can't be read can't be graded, and unclear handwriting may cost points.
- Full, grammatical sentences are preferred but not required: as long as your intent is clear, the answer counts.

### 3. Technical analysis (multi-step exploit riddles)
You analyse a technical artifact (a code snippet, a configuration, a scenario) and reason about its behaviour to derive the correct action or payload. Where a task has several subtasks, they **build on each other** unless stated otherwise: information from an earlier part may be needed later.
