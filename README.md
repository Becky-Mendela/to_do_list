# To-do list

A command-line to-do list app written in Python. Add tasks with a due date and a priority,
mark them done, see what you've completed, and delete tasks you no longer need.
Tasks are saved to a JSON file, so they're still there the next time you run the app.

## Features

- **Add tasks** with a due date and a priority (High, Medium or Low)
- **View all tasks** with their status, due date and priority
- **Mark a task as done**, or choose it again to mark it as not done
- **See only completed tasks**
- **Delete tasks**
- **Date checking:** due dates must be real dates in `YYYY-MM-DD` format. Anything else, such as `2025-02-30` or `next week`, is rejected and you're asked again
- **No duplicates:** adding a task that's already on the list is refused
- **Saved automatically:** every change is written to `tasks.json` straight away

## Requirements

Python 3. It uses only Python's standard library, so there's nothing to install.

## How to run it

```bash
git clone https://github.com/Becky-Mendela/to_do_list.git
cd to_do_list
python to_do_list.py
```

Run it from inside the `to_do_list` folder. The app reads and writes `tasks.json` in the folder you start it from.

## Example

```
.....To_Do_List....
'1'. Add Task
'2'. View Task
'3'. Mark Task as Done
'4'. Completed tasks
'5'. Delete Task
'6'. Exit
Enter an option(1-6): 2
Your Tasks...
1. To-dos from the previous day [completed] - Due: 2025-06-29 | Priority: High
2. Technical research [completed] - Due: 2025-07-01 | Priority: High
3. Personal stuff [not completed] - Due: 2025-12-31 | Priority: Medium
4. Buy groceries [not completed] - Due: 2025-07-06 | Priority: Low
```

If a due date isn't valid, the app asks again:

```
Enter due date (YYYY-MM-DD): 2025-02-30
Invalid date. Please use the format YYYY-MM-DD, for example 2025-07-06.
Enter due date (YYYY-MM-DD): 2025-7-6
```

A short date such as `2025-7-6` is accepted and saved as `2025-07-06`.

## How it's organised

| File | Purpose |
|---|---|
| `to_do_list.py` | The menu and the actions: add, view, mark, show completed, delete |
| `storage.py` | Reads tasks from, and saves them to, the JSON file |
| `tasks.json` | The saved tasks (the repository includes a few examples) |

Each task is stored like this:

```json
{
  "task": "Buy groceries",
  "done": false,
  "due_date": "2025-06-07",
  "priority": "Low"
}
```

If `tasks.json` doesn't exist, the app starts with an empty list and creates the file when you add your first task.
