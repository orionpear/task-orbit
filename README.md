# Task Orbit

A small desktop app for keeping track of assignments. Built with Python and Tkinter for simplicity.

## Features

- Add an assignment with a title, task, course, due date
- View saved assignments
- Mark assignments as complete

## Requirements

- Python 3

## How to Install and Run This App

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Run:
   ```bash
   python main.py
   ```

## Data Storage

Assignments are stored locally in SQLite. No account or internet connection required.

### Date and time format

Assignment due dates are stored as text in `YYYY-MM-DD HH:MM` format
(for example, `2026-12-01 17:09`). The UI, Python storage code, and
SQLite validation should all use this same format. Times are local and
have minute precision.

## Project Status

This is a learning project and is still in development.

## Possible Future Improvements

- Edit or delete assignments
- Filter or Sort assignments
- Add tests
- Explore a different UI or API
