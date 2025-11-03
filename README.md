# Todo CLI Application

A simple command-line todo list application built with Python. This application allows you to manage your tasks through a CLI interface with features to add and list tasks.

## Features

- Add new tasks with title and optional description
- List all tasks with their completion status
- Data persistence using JSON storage

## Installation

1. Clone the repository:
```bash
git clone https://github.com/tvnps27/ado-ai.git
cd ado-ai
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

The application supports the following commands:

### Add a new task
```bash
python src/todo.py add "Task title" -d "Task description"
```

### List all tasks
```bash
python src/todo.py list
```

### Show help
```bash
python src/todo.py --help
```

## File Structure

- `src/todo.py`: Main application file containing the CLI logic
- `tasks.json`: JSON file for storing tasks
- `requirements.txt`: Python dependencies

## Data Storage

Tasks are stored in a `tasks.json` file in the following format:
```json
[
  {
    "id": 1,
    "title": "Example task",
    "description": "Task description",
    "created_at": "2025-11-03T12:00:00",
    "completed": false
  }
]
```