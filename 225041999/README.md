Java Swing Desktop Applications
Project Overview

This project contains two Java desktop applications developed using Java Swing in NetBeans IDE. The applications provide simple graphical user interfaces (GUIs) that allow users to perform mushroom identification and calculate bicycle rental costs.

1. Mushroom Identification System
Description

The Mushroom Identification System identifies a mushroom based on characteristics selected by the user through Yes/No radio buttons.

Features
Select whether the mushroom has gills.
Indicate whether the mushroom grows in a forest.
Select whether the mushroom has a convex cup.
Indicate whether the mushroom has a ring.
Display the identified mushroom based on the selected characteristics.
Display validation messages when required options are not selected.
Cancel button to return to the Welcome page.
Mushroom Identification Results
Characteristics	Identified Mushroom
No gills	Cepe de Bordeaux
Gills, no forest, convex cup	Agaric Jaunissant
Gills, no forest, no convex cup	Coprin chevelu
Gills, forest, ring	Amanite tue-mouche
Gills, forest, no ring, convex cup	Pied bleu
Gills, forest, no ring, no convex cup	Girolle
How to Use
Launch the Mushroom Identification application.
Select Yes or No for each required characteristic.
Click the Identify button.
View the mushroom identification result.
Click Cancel to return to the Welcome page.
2. Bicycle Rental Cost Calculator
Description

The Bicycle Rental Cost Calculator calculates the total rental cost based on the starting time and ending time entered by the user.

Features
Enter the bicycle rental start time.
Enter the bicycle rental end time.
Calculate the rental duration.
Automatically calculate the total rental cost.
Validate time inputs.
Display an error message if the entered values are invalid.
Cancel button to return to the Welcome page.
Rental Pricing Rules

The application uses the following pricing structure:

Rental Duration	Rate per Hour
Less than 5 hours	1,500
5 to 20 hours	1,000
21 hours or more	500
Calculation Formula

Rental Duration:

Rental Duration = End Time - Start Time

Total Cost:

Total Cost = Rental Duration × Applicable Hourly Rate

How to Use
Launch the Bicycle Rental application.
Enter the starting time in the Start Time field.
Enter the ending time in the End Time field.
Click the Calculate button.
View the total rental cost.
Click Cancel to return to the Welcome page.
Technologies Used
Programming Language: Java
GUI Framework: Java Swing
IDE: NetBeans IDE
Event Handling: Java ActionListener
Layout: Java Swing components
Project Structure
text
Java-Swing-Project/
│
├── src/
│   ├── Welcome.java
│   ├── Mush.java
│   └── Bicycle.java
│
└── README.md

Requirements

To run the applications, you need:

Java Development Kit (JDK).
NetBeans IDE or another Java IDE.
A Java-compatible operating system.
How to Run the Project
Open NetBeans IDE.
Open the project.
Make sure the JDK is configured.
Locate the Welcome.java file.
Run the project.
Select the application you want to use from the Welcome page.
Input Validation

Both applications include basic input validation:

The Mushroom Identification System checks that required Yes/No options have been selected.
The Bicycle Rental Calculator checks that the start and end times are valid integers.
The Bicycle Rental Calculator ensures that the ending time is greater than the starting time.
Author

Developed as a Java Swing programming project.

License

This project is intended for educational and learning purposes.
