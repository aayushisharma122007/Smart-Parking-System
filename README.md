# 🚗 Smart Parking Management System

## 1. Project Overview

The **Smart Parking Management System** is a Python-based project developed using Data Structures and Algorithms (DSA).

The main purpose of this project is to manage parking slots efficiently. It allows users to park vehicles, remove vehicles, search for parked vehicles, and display the current parking slot status.

This project uses Python Lists and Dictionaries to manage vehicle information and parking slots.

## 2. Objectives

- To manage parking slots efficiently.
- To reduce manual parking management.
- To find available parking slots easily.
- To search for vehicles quickly.
- To remove vehicles from parking slots.
- To understand the practical implementation of DSA.

## 3. Technologies Used

- **Programming Language:** Python
- **Data Structures:** List and Dictionary
- **Concepts:** Loops, Conditional Statements, Functions of Lists and Dictionaries, Searching and Deletion.

## 4. Features

The project provides the following features:

1. **Park Vehicle:** Allows users to park a vehicle in an available slot.
2. **Remove Vehicle:** Removes a parked vehicle from its assigned slot.
3. **Search Vehicle:** Searches for a vehicle and displays its parking slot number.
4. **Display Parking Slots:** Shows all parking slots and their current status.
5. **Exit:** Closes the parking management system.

## 5. Data Structures Used

### A. List

A list is used to store parking slot information.

Example:

```python
parking_slots = [None, None, None, None, None]
```

- There are five parking slots.
- None represents an empty parking slot.
- Vehicle numbers are stored when a vehicle is parked.

### B. Dictionary

A dictionary stores vehicle numbers along with their parking slot numbers.

Example:

```python
vehicles = {}
```

Example data:

```python
vehicles = {
    "RJ14AB1234": 1,
    "RJ14CD5678": 2
}
```

It helps in searching and removing vehicles efficiently.

## 6. Working of the Project

1. The system displays a menu with five options.
2. The user selects an option.
3. If the user selects Park Vehicle, the system checks for an available slot.
4. If a slot is available, the vehicle is assigned to that slot.
5. If the user selects Remove Vehicle, the system removes the vehicle and makes the slot available.
6. If the user selects Search Vehicle, the system displays the vehicle's parking slot.
7. Display Parking Slots shows the status of all five slots.
8. Exit terminates the program.

## 7. How to Run the Project

Follow these steps:

1. Install Python on your computer.
2. Open VS Code or Python IDLE.
3. Create a Python file named `smart_parking.py`.
4. Copy and paste the project code.
5. Save the file.
6. Open the terminal.
7. Run the following command:

```bash
python smart_parking.py
```

## 8. Advantages

- Easy to use.
- Saves time.
- Reduces manual work.
- Provides quick vehicle searching.
- Efficient parking slot management.
- Helps understand Python and DSA concepts.

## 9. Limitations

- The system supports only five parking slots.
- It does not store data permanently.
- It does not support online payments.
- It does not have a graphical user interface.
- Data is lost when the program is closed.

## 10. Future Scope

In the future, this project can be improved by adding:

- Automatic parking slot detection.
- Database connectivity.
- Online payment facilities.
- Graphical User Interface (GUI).
- Vehicle entry and exit time tracking.
- Real-time parking availability.

## 11. Conclusion

The Smart Parking Management System is a simple and useful Python DSA project. It demonstrates how Lists and Dictionaries can be used to manage parking information efficiently.

Through this project, we understand the practical applications of Data Structures, conditional statements, loops, searching, and deletion operations.

**Project Name:** Smart Parking Management System

**Language:** Python

**Subject:** Data Structures and Algorithms (DSA)
