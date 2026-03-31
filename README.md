# Train Consist Management App

The **Train Consist Management App** is a Java-based application designed to simulate the complex operations of a railway system. It manages a train's "consist"—the collection of bogies attached to an engine—while enforcing business rules, safety compliance, and data integrity through various Java programming concepts.

## Project Overview

This project serves as a comprehensive learning tool, progressing through 14 distinct Use Cases (UC). It transitions from basic collection handling to advanced Stream API operations, custom exception handling, and performance benchmarking.

### Core Features
* **Dynamic Consist Management:** Add, remove, and track passenger and goods bogies.
* **Data Integrity:** Enforce unique Bogie IDs and validate formats using Regular Expressions.
* **Safety Compliance:** Automated checks to ensure specific bogie types (e.g., Cylindrical) carry appropriate cargo (e.g., Petroleum).
* **Advanced Analytics:** Group bogies by type, calculate total seating capacity, and filter data using Java Streams.
* **Performance Benchmarking:** Compare the efficiency of traditional Loops vs. modern Stream API.
* **Robust Error Handling:** Prevent invalid data entry (like zero or negative capacity) using custom exceptions.

## Use Case Roadmap

1.  **UC1: Initialization** - Setup the project and display the initial consist state.
2.  **UC2: Passenger Operations** - Dynamic list management using `ArrayList`.
3.  **UC3: Unique Tracking** - Prevent duplicate Bogie IDs using `HashSet`.
4.  **UC4: Physical Sequencing** - Maintain the order of bogies using `LinkedList`.
5.  **UC5: Order & Uniqueness** - Combine sequence preservation with deduplication using `LinkedHashSet`.
6.  **UC6: Attribute Mapping** - Link bogies to their specific capacities using `HashMap`.
7.  **UC7: Custom Sorting** - Rank bogies by capacity using `Comparator` and Lambda expressions.
8.  **UC8: Stream Filtering** - Extract specific bogies based on capacity thresholds.
9.  **UC9: Data Grouping** - Categorize the consist using `Collectors.groupingBy`.
10. **UC10: Aggregation** - Calculate total train metrics using `reduce()`.
11. **UC11: Format Validation** - Use Regex to validate Train IDs (`TRN-XXXX`) and Cargo Codes (`PET-XX`).
12. **UC12: Safety Rules** - Declarative safety checks for hazardous cargo.
13. **UC13: Benchmarking** - Performance comparison using `System.nanoTime()`.
14. **UC14: Fail-Fast Validation** - Implementation of `InvalidCapacityException` for robust object creation.

## Technical Stack
* **Language:** Java 8+
* **Concepts:** Java Collections Framework (List, Set, Map), Stream API, Regular Expressions, Exception Handling, Object-Oriented Programming (OOP).

## Getting Started

### Prerequisites
* Java Development Kit (JDK) 8 or higher.
* A terminal or IDE (IntelliJ IDEA, Eclipse, or VS Code).

### Running the App
1. Clone the repository or copy the source code.
2. Compile the main class:
   ```bash
   javac TrainConsistManagementApp.java
   ```
3. Run the application:
   ```bash
   java TrainConsistManagementApp
   ```