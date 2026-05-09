# Rescue System Simulator

**An academic project implemented in Java using the Object-Oriented Programming (OOP) paradigm.** The application simulates the operations of a dispatch center managing rescue units responding to various incidents (fires, traffic accidents, burglaries, etc.). The project perfectly demonstrates the practical application of key OOP principles such as inheritance, polymorphism, and encapsulation.

---

## Main Features

* **Turn-based Simulation:** The system operates in turns, simulating the passage of time, the development of events, and the duration of rescue operations.
* **Priority System:** Incidents are handled by the dispatcher based on their priority level (from minor issues to life-threatening emergencies).
* **Unit Management:** The system manages a diverse fleet of rescue units:
    * Police (`Policja`)
    * Ambulance (`Pogotowie`)
    * Fire Department (`StrazPozarna`)
* **Spatial Simulation:** Calculates Euclidean distances in a 2D space. Units move in real-time (turn by turn) between their bases, incident locations, and hospitals.
* **Medical Logistics:** Advanced management of victims and limited hospital capacity, taking into account the distance to the nearest available medical facility.

---

## Project Architecture

The project is divided into logical components, making the system easy to scale and maintain:

### 1. Control Classes
* `Symulacja` (Simulation) – The main class (entry point), containing the mechanism for randomly generating incidents and the main simulation loop.
* `Dyspozytor` (Dispatcher) – The core of the system. Manages incident queues (pending, active, historical), the fleet of rescue vehicles, and hospitals. It is responsible for the logic of assigning the appropriate services to a given type of threat.

### 2. Domain Classes (Units and Facilities)
* `JednostkaRatownicza` (Rescue Unit) – An abstract class defining the common features of all vehicles (ID, base, current location, operational status, movement logic).
* `Policja`, `Pogotowie`, `StrazPozarna` – Concrete implementations of the rescue units, utilizing polymorphism for event handling.
* `Szpital` (Hospital) – An object representing a medical facility with an assigned location and a specific capacity (limit of available beds).

### 3. Event and Helper Classes
* `Wypadek` (Incident) – Represents a physical event containing information such as location, type, priority, required services, and the number of victims.
* `Zgloszenie` (Report) – The digital representation of an `Incident` from the dispatcher's perspective, tracking handling time and assigned units.
* `Lokalizacja` (Location) – Represents (X, Y) coordinates and provides methods for calculating distances.
* `Osoba` (Person) – Represents a victim/patient (identified by a PESEL number).
* `StatusJednostki` (Unit Status) – An enumeration (Enum) organizing unit states (`DOSTEPNY` [Available], `ZADYSPONOWANY` [Dispatched], `ZAJETY` [Busy/Engaged]).

---

## How to Run the Project

1.  Make sure you have the **Java Development Kit (JDK 8+)** installed.
2.  Clone the repository to your local machine.
3.  Compile all files with the `.java` extension.
4.  Run the `Symulacja` class.

In the console, you will see a generated text report for all simulation turns, detailing the assignment of services to incidents, location updates, and the admission of patients to hospitals.

---
*Project created for learning Object-Oriented Programming (OOP) paradigms.*
