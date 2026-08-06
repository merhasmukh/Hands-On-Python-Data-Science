# Week 2: Python Sequence Data Types & NumPy

## Practical Problem Statement: Smart City Traffic Analysis System

Develop a Python program using sequence data types and the NumPy library to analyze weekly traffic data across various junctions in a smart city.

**The program should:**

### 1. Data Storage & Initialization
* Accept a **String** containing the city's traffic zone code (e.g., `"  ZONE-A-NORTH  "`). Clean the string by removing extra spaces and extract only the region name (`"NORTH"`) using string slicing and string methods.
* Store the names of the 7 days of the week in a **Tuple** (since days are fixed and immutable).
* Maintain a **List** of 5 traffic junction names (e.g., `["Main St", "Broadway", "1st Ave", "Elm St", "Park Pkwy"]`).
* Create a 2D **NumPy array** of shape `(5, 7)` populated with numerical data representing the daily vehicle counts for the 5 junctions over the 7 days.

### 2. Computations (Using NumPy)
* Calculate and display the total number of vehicles that passed through **each junction** over the entire week.
* Calculate and display the **average daily traffic** for each day (combining all junctions).
* Find the **highest traffic volume** recorded in a single day, and identify which junction it occurred at.
* Find the **lowest traffic volume** recorded in a single day, and identify which day of the week it occurred on.
* Use NumPy array slicing to extract and display a sub-array representing traffic data strictly for the **weekend** (the last 2 columns/days).

### 3. Sequence Operations (Lists, Tuples, Ranges, Strings)
* Use a **Range** object to generate and assign unique sequential ID numbers (e.g., 101 to 105) to each of the 5 junctions, displaying them side-by-side.
* Iterate through your data to create a new list containing only the names of junctions that are considered "High Traffic" (e.g., total weekly traffic > 50,000 vehicles).
* Check if a specific junction name exists in your list. If it does, find and print its index. 
* Display the names of the junctions in **reverse alphabetical order** *without* modifying or sorting the original list.
* Format and display a final summary report using string concatenation (or f-strings), combining the extracted region name (from step 1) with the grand total of vehicles processed in that zone.

---

## Practical Problem Statement 2: Advanced Student Performance Analytics System (with NumPy)

Extend the original Student Analytics System by strictly incorporating Python sequence data types (Strings, Lists, Tuples, Range) and the NumPy library for heavy computations.

**The program should:**

### 1. Data Initialization & Sequences
* Accept a **String** input representing the batch details (e.g., `"   Batch-2024-Computer_Science   "`). Clean the string to remove spaces, and extract the department name (`"Computer_Science"`) using string slicing and methods.
* Store the names of 5 mandatory subjects in a **Tuple** (since the curriculum is fixed).
* Maintain a **List** of 10 student names.
* Use a **Range** object to generate sequential Roll Numbers for the students (e.g., 1 to 10) and display them alongside the student names.
* Create a 2D **NumPy array** of shape `(10, 5)` to store the marks obtained by the 10 students across the 5 subjects.

### 2. Computations (Using NumPy)
* Calculate the **Total Marks** and **Percentage** for *each student* across all 5 subjects (row-wise operations).
* Calculate the **Class Average** for *each subject* (column-wise operations).
* Find the **Highest Marks** and **Lowest Marks** scored in the entire array, and display them.
* Use NumPy array slicing to extract a sub-array containing the marks of only the first 3 students for the last 2 subjects (e.g., extracting a `3x2` grid of scores).

### 3. Data Manipulation & Analysis
* Verify if a specific subject (e.g., `"Mathematics"`) exists in the subjects Tuple. If found, display its index.
* Using the calculated percentages (from NumPy), dynamically create a new **List** containing the names of students who achieved a "Distinction" (scored above 85%).
* Reverse the List of student names and display them *without* modifying the original List structure in memory.
* Format a final output string concatenating the extracted department name, the overall class average percentage (across all subjects and students), and the total number of distinctions.
