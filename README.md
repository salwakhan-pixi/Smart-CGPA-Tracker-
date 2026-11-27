# Smart CGPA Tracker & Degree Progress Planner

A simple, menu driven C program for university students. It stores every course you take, calculates your semester GPA and cumulative CGPA, tracks how much of your degree is done, and tells you what GPA you need in future semesters to hit a target CGPA.

No internet and no GUI needed. It runs in the terminal.

## Features

- Add semesters with courses, credit hours and letter grades
- Automatic semester GPA and overall CGPA
- Formatted semester wise report
- Edit a course or delete a whole semester
- Degree progress (percentage completed)
- Target CGPA simulator (shows the GPA required going forward, or tells you if the target is no longer achievable)
- Data saved automatically to `students_data.dat` and reloaded on start

## Grade scale

| Grade | Points | Grade | Points |
|-------|--------|-------|--------|
| A     | 4.0    | C+    | 2.3    |
| A-    | 3.7    | C     | 2.0    |
| B+    | 3.3    | C-    | 1.7    |
| B     | 3.0    | D+    | 1.3    |
| B-    | 2.7    | D     | 1.0    |
|       |        | F     | 0.0    |

## How to compile and run

```
gcc main.c -o cgpa
./cgpa
```

On Windows, run `cgpa.exe` instead.

## Formulas

```
GPA / CGPA   = sum(grade points x credits) / sum(credits)
Required GPA = (target x degree credits - points earned so far) / remaining credits
```

## Files

- `main.c` : the whole program
- `students_data.dat` : created automatically when you first save (do not edit by hand)
- `README.md` : this file
