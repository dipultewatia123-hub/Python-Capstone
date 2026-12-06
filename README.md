# Productivity Management System Using Python

## Project overview
A menu-driven Python application for managing student tasks and analyzing productivity. It supports adding, viewing, updating, deleting and searching tasks, persistent CSV storage, productivity reports, charts and input/file error handling.

## Requirements
- Python 3.9 or newer
- pandas
- matplotlib

## Installation and execution
1. Install Python.
2. Open this project folder in VS Code.
3. Open the VS Code terminal.
4. Install libraries:

```bash
python -m pip install pandas matplotlib
```

5. Run the application:

```bash
python main.py
```

On some Windows installations, use `py main.py`.

## Menu
1. Add New Task
2. View All Tasks
3. Update Task
4. Delete Task
5. Search Task
6. View Productivity Report
7. Generate Charts
8. Exit

## Task fields
- Task ID: automatically generated unique number
- Task name and description
- Category: Academic, Personal, Project or another category
- Priority: High, Medium or Low
- Due date: YYYY-MM-DD
- Status: Pending, In Progress or Completed
- Created date and completion date

## Storage
The application reads and writes `tasks.csv` in the project folder. The included CSV contains ten example student tasks. New records remain saved after the program closes.

## Charts
Selecting option 7 creates PNG charts in the `charts` folder:
- Completed/pending/in-progress status distribution
- Category-wise task counts
- Priority-wise task counts
- Cumulative completion trend (when completed tasks have completion dates)

## Validation and exception handling
- Empty task names are rejected.
- Invalid dates are requested again during task creation.
- Invalid priority/status values are rejected.
- Invalid menu choices display an error message.
- Missing CSV files are created with the required header.
- File read/write errors are caught and displayed.
- Invalid or incomplete CSV rows are skipped with a warning.
- Updating a task validates changed date, priority and status fields.

## Sample data
`tasks.csv` is supplied with ten sample records. The records are examples and can be edited or replaced.

## Important
Run `main.py` from the project folder so that the application uses the included `tasks.csv` and creates the `charts` folder in the same location.

