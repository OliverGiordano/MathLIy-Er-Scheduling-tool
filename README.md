# MathLIy-Er-Scheduling-tool
A linear program implemented in python intended to schedule courses for the mathLIy-Er program

## Running the scheduler

Install the dependency (Python 3.13 and OR-Tools 9.15 were used for the paper):

```bash
python -m pip install ortools==9.15.6755
```

Run the scheduler on a survey file (TXT, TSV, or CSV):

```bash
python mathily_er_scheduler_beginner.py survey.txt --out results --method weighted --seconds-per-stage 300 --workers 8 --seed 42
```

Choose a new `--out` folder for each run. The script refuses to overwrite an existing one.

### Options

| Option | Meaning | Default |
|---|---|---|
| `--method` | `weighted` (normalized weights, the method we recommend), `cascade` (one goal at a time), or `empirical` (weights measured on the survey) | `cascade` |
| `--seconds-per-stage` | Time limit in seconds. For `weighted` it covers the whole search. For `cascade` it applies to each goal, and for `empirical` to each of the many short searches. | 20 |
| `--workers` | Number of solver threads | min(8, CPU count) |
| `--seed` | Random seed for the search order | 67 |
| `--s-drop` | `empirical` only: how many S counts below the best to test | 3 |

### Output

Open `results/START_HERE.txt` first. It summarizes the run. `student_schedules.csv` has one row per student, and `course_timetable.csv` has one row per course.

### Survey format

One column per course. The first three rows give the instructor, class name, and topic. Every other row is a student, such as `Student 1 (M)`, with ratings `S` (strongly preferred), `L` (liked), blank (acceptable), or `X` (cannot take).
