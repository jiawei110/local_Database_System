# Local Database System

A small desktop database manager written in Python and PyQt5, with an interface modelled on phpMyAdmin. Tables are stored as plain CSV files, so you can open and inspect everything the program writes. It is a learning project, not a replacement for a real database.

## Features

- Create and drop databases and tables, and add columns
- Add, edit, delete and search rows
- Import data from a CSV file
- Column types, sizes, NULL rules, default values and primary keys
- A SQL tab with basic `SELECT`, `INSERT INTO`, `UPDATE` and `DELETE FROM`

`WHERE` accepts a single condition only.

## Run

1. Install Python 3 with Tkinter, then the two packages:

   ```sh
   pip install PyQt5 pandas
   ```

2. Near the top of `Ui.py`, set the two folders to where you cloned the repository. Keep the slash at the end.

   ```python
   file_path = "/path/to/local_Database_System/database/database/"
   type_path = "/path/to/local_Database_System/database/database_data_type/"
   ```

3. Start the program:

   ```sh
   python Ui.py
   ```

The program was written on Windows and has not been tested on other systems.

## How data is stored

| Path | Contents |
|---|---|
| `database/database/<db>/<table>.csv` | The rows |
| `database/database_data_type/<db>/<table>.csv` | The columns: name, type, size, null, default, primary |

Two sample databases, `school` and `final_exam`, are included.

`Ui.py` is the whole application. `pyQT5_note.py` holds my PyQt5 study notes and is not needed to run it.
