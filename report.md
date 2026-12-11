# Allocation Optimizer: How It Works

## Purpose

The project assigns each student to one project while respecting each project's capacity. Every possible student-project pair has a happiness score, and the app offers several methods for choosing an assignment.

The app is a learning tool rather than a person-selection system. A real program would require human review and additional fairness and policy checks.

## Main Files

- `app/app.py` - Gradio user interface and event handlers.
- `app/app_logic.py` - Connects the interface to data generation and matching code.
- `app/datagen.py` - Creates the original synthetic dataset and skill/fit scores.
- `app/stress.py` - Creates synthetic datasets with configurable population popularity, size, and capacity ratio.
- `app/matching.py` - Implements all assignment methods, validation, results, and fairness calculations.
- `app/sample_preferences.csv` - Example uploaded preferences.
- `app/sample_places.csv` - Example uploaded project capacities.

## Running the App

From the project directory:

```powershell
cd C:\Users\rajas\Downloads\allocation-optimizer-main\app
C:\Users\rajas\AppData\Local\Python\pythoncore-3.14-64\python.exe -m pip install gradio pandas numpy matplotlib scipy
C:\Users\rajas\AppData\Local\Python\pythoncore-3.14-64\python.exe app.py
```

Then open `http://127.0.0.1:7860/`.

## Data Model

The matching problem is represented by four main structures:

| Structure | Meaning |
|---|---|
| `score` | Student-by-project happiness scores |
| `rank_table` | Rank each student gives to each project |
| `capacity` | Number of places available for each project |
| `titles` | Optional human-readable project names |

A rank of `6` means that the project is not in the student's preference list.

The rank points used by the app are:

| Rank | Happiness points |
|---:|---:|
| 1st | 10 |
| 2nd | 8 |
| 3rd | 6 |
| 4th | 4 |
| 5th | 2 |
| Not listed | 0 |

## Synthetic Data

The fake-data mode generates a reproducible dataset from the selected random seed.

1. Each student receives skill levels from `0` to `3` for Python, data analysis, web, design, writing, and communication.
2. Each student is randomly given two stronger skills.
3. Project fit is calculated from the student's average level in the skills required for that project, divided by `3`.
4. Preference popularity is combined with fit and random noise to choose the student's five favourite projects.
5. Synthetic happiness is calculated as:
   - `70%` preference points
   - `30%` project-fit score

The stress-test data mode also exposes:

- Number of students
- Places per student
- Popularity weight, which controls how strongly students share favourites

The student count and places-per-student values change both the population and capacity distribution. A lower popularity weight makes preferences more individual; a higher weight makes students more likely to favour the same projects.

## Uploaded CSV Format

### Preferences CSV

Required columns:

```csv
student_id,project_id,rank
S1,P01,1
S1,P02,2
S2,P02,1
```

Rules:

- Each rank must be a whole number from `1` to `5`.
- A student cannot list the same project twice.
- A student cannot give the same rank to two projects.
- Unknown project IDs are rejected.

### Places CSV

Required columns:

```csv
project_id,capacity,title
P01,4,Data Dashboard
P02,3,Web Portal
```

Rules:

- Capacity must be a whole number at least `1`.
- Project IDs must be unique.
- The total number of places must be at least the number of students.
- `title` is optional.

Uploaded data uses preference points only:

- 1st choice = `10`
- 2nd choice = `8`
- 3rd choice = `6`
- 4th choice = `4`
- 5th choice = `2`
- Not listed = `0`

## Matching Methods

### Greedy

Greedy processes students in list order. Each student selects the currently available project with the highest happiness score.

It first prefers projects in the student's list. It only falls back to an unlisted project when no listed option remains. Greedy is fast but can produce suboptimal results because early decisions affect later students.

### Linear / p=1

The linear method uses the Hungarian assignment algorithm after expanding project capacity into individual project seats.

It maximises the sum of all student happiness scores. Unlisted placements receive a large penalty, so they are avoided unless necessary.

### Squared / p=2

Squared matching minimises the sum of squared shortfalls:

```text
shortfall = top score - student happiness
cost = shortfall^2
```

It penalises low outcomes more strongly than simple linear matching. It trades some average happiness to protect students who would otherwise receive very low scores.

### Cubed / p=3

Cubed matching uses the same cost structure with a cube:

```text
cost = shortfall^3
```

This protects low-score students even more aggressively than squared matching.

### Fourth / p=4

Fourth matching raises each shortfall to the fourth power. It gives the strongest emphasis among these non-floor methods to preventing very low student happiness.

### Floor First

Floor-first matching works in two stages:

1. Find the highest happiness level that every student can still achieve using a listed project.
2. Among assignments satisfying that floor, maximise total happiness.

If no complete assignment can place every student on a listed project, the floor search falls back to all projects. Unlisted placements receive a large penalty.

## Behind the Interface

When the user clicks **Run matching**, the following sequence occurs:

1. `app.py` receives the selected mode and method.
2. For fake data, `app_logic.make_synthetic` creates a stress-test instance.
3. For uploaded data, `app_logic.from_csv` validates and converts the CSV files into rank and score tables.
4. `app_logic.run_method` converts a method label into the matching function.
5. `matching.validate` checks that every student is placed and no project exceeds its capacity.
6. `matching.outcomes` creates one result row per student.
7. `app_logic` builds the summary, explanation, chart, table, and downloadable CSV.

The **Explain** button inspects the selected student's result and identifies higher-ranked projects that were unavailable or allocated elsewhere.

The **Compare** button runs every method on the same current dataset and produces a side-by-side table and chart.

## Output Measures

The result summary includes:

- Average happiness
- Average happiness of the unhappiest `10%`
- Lowest happiness
- Percentage receiving a top-three choice
- Percentage receiving rank `4` or worse
- Percentage placed on an unlisted project
- Worst rank

The bottom `10%` group is defined as the lowest-scoring students. With small datasets, at least one student is included in this group.

## Assignment Validation

Every assignment is validated for:

- Exactly one result per student
- No project assigned above its capacity

In the CSV upload path, invalid ranks, duplicate entries, unknown projects, missing columns, and insufficient total capacity are converted into user-facing validation errors.

## Limitations

- Synthetic students and preferences are made-up.
- Happiness scores encode chosen weights rather than a universal measure of fairness.
- Some uploaded rank configurations may make unlisted placements unavoidable.
- Several methods may return equally good solutions when there are ties.
- The app demonstrates allocation rules; it does not determine that a policy is ethically or legally appropriate.

## Technologies used
- Python — application and matching logic
- Gradio — web interface
- Pandas — CSV handling and tabular data
- NumPy — synthetic data and numerical calculations
- SciPy — Hungarian algorithm for optimal assignment
- Matplotlib — charts and plots
- CSV — preference and project capacity inputs
- Jupyter Notebook — learning walkthroughs under Notebooks/