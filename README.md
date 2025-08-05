# Sudoku_JavaSwing
Sudoku Game Using with JAVA SWING ( GUI )
# Sudoku Java Swing Game

A simple desktop Sudoku game built in Java using Swing.  
This application presents a classic 9x9 Sudoku puzzle with a clean GUI, allowing users to select numbers and fill the grid.

---

## Features

- Predefined Sudoku puzzle with a complete solution.
- Interactive 9x9 grid with highlighted 3x3 subgrids.
- Number selection buttons for easy input.
- Basic error tracking (can be extended).
- Lightweight and easy to run on any system with Java installed.

---

## Prerequisites

- Java Development Kit (JDK) 8 or above installed.
- Git installed (for cloning the repository).
- (Optional) An IDE like IntelliJ IDEA, Eclipse, or VSCode with Java support for development.

---

## Getting Started

### Clone the Repository

Open a terminal or command prompt and run:

git clone https://github.com/Vignesh3161/Sudoku_JavaSwing.git
cd Sudoku_JavaSwing

Build the JAR file
If you have Maven or Gradle configured, you can use those tools. Otherwise, compile and package manually:

Compile the source files

javac -d out src/*.java
Create the JAR file

jar cfe Sudoku.jar Sudoku -C out .
c = create jar

f = specify file name

e = entry point (main class)

-C out . = include compiled classes from out directory

Alternatively, you can use your IDE's "Export as Runnable JAR" feature.

Run the JAR file
Make sure you are in the project directory and run:

java -jar Sudoku.jar
The Sudoku GUI should launch.

Usage
Select a number from the buttons at the bottom.

Click on a dark gray cell to fill it with the selected number.

Pre-filled green cells are fixed and cannot be changed.

Track your progress and errors on the label at the top.

Contributing
Contributions and improvements are welcome! Please fork the repo and create a pull request.

License
This project is licensed under the MIT License. See the LICENSE file for details.

Contact
Created by Vignesh3161
GitHub: https://github.com/Vignesh3161
