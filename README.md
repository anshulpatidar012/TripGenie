# TripGenie
A Python-based multi-agent travel planning system that searches mock flights and stays, optimizes travel budgets, and generates personalized itineraries.

# ✈️ TripGenie – Smart Multi-Agent Travel Planner

TripGenie is a Python-based multi-agent travel planning system designed to simplify trip planning. It uses specialized agents to search for flight and accommodation options, evaluate travel costs, optimize budget selection, and generate a day-wise travel itinerary.

The project demonstrates a modular agent-based architecture using Python classes, dataclasses, and in-memory storage.

## 🚀 Features

- **Flight Search Agent:** Retrieves mock flight options based on the origin and destination.
- **Stay Search Agent:** Provides mock hotel and accommodation options.
- **Budget Optimization Agent:** Evaluates flight and accommodation combinations to identify the lowest-cost option.
- **Itinerary Agent:** Generates a personalized day-wise itinerary based on the destination and travel style.
- **Travel Coordinator Agent:** Coordinates all agents and manages the complete travel planning workflow.
- **Simple Memory:** Stores travel preferences and budget information during execution.
- **Trip Cost Estimation:** Calculates estimated expenses, including flights, accommodation, and daily expenses.

## 🏗️ Project Architecture

The project follows a modular multi-agent architecture:

```text
                 User Request
                      |
                      v
           Travel Coordinator Agent
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
     Flight Agent  Stay Agent  Memory
          |           |
          v           v
      Mock Flight  Mock Stay
       Search       Search
          |           |
          +-----+-----+
                |
                v
       Budget Optimization Agent
                |
                v
         Selected Travel Options
                |
                v
          Itinerary Agent
                |
                v
          Final Trip Plan
```

## 🛠️ Tech Stack

- **Language:** Python 3
- **Data Structures:** Lists, Dictionaries, Tuples
- **Python Concepts:** OOP, Classes, Dataclasses, Functions
- **Type Hinting:** Python Typing Module
- **Storage:** In-memory dictionary

## 📂 Project Structure

```text
TripGenie/
│
├── TripGenie.py     # Main application
├── README.md        # Project documentation
└── .gitignore       # Git ignored files
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/anshulpatidar012/TripGenie.git
```

### 2. Navigate to the project directory

```bash
cd TripGenie
```

### 3. Run the application

```bash
python TripGenie.py
```

No external Python packages are required. The project uses Python's built-in standard library.

## 💻 Sample Input

The demo currently uses the following predefined travel request:

```python
user_request = {
    "origin": "SFO",
    "destination": "Tokyo",
    "days": 5,
    "budget": 1500.0,
    "travel_style": "food and culture",
    "daily_expense_estimate": 60.0
}
```

## 📊 Sample Output

```text
=== Trip Summary ===
From: SFO → Tokyo
Days: 5
Total Cost: 1090.00
Within Budget: True

=== Selected Flight ===
Budget Air - $550.0 - 14.0h
Details: SFO → Tokyo (budget)

=== Selected Stay ===
Tokyo Budget Capsule - $45.0/night x 5 nights
Details: Budget capsule hotel.

=== Itinerary ===

Day 1: Day 1 in Tokyo
- Morning: Explore a neighborhood based on 'food and culture'.
- Afternoon: Visit a major landmark.
- Evening: Try a local restaurant.
```

## 🧠 How It Works

1. The user provides travel preferences, destination, duration, and budget.
2. The Flight Search Agent retrieves available mock flight options.
3. The Stay Search Agent retrieves accommodation options.
4. The Budget Optimization Agent evaluates combinations and selects the lowest-cost combination.
5. The Itinerary Agent generates a day-wise travel plan.
6. The Travel Coordinator Agent combines the results into a final trip summary.

## ⚠️ Current Limitations

- Flight and accommodation searches use mock data rather than live APIs.
- Itinerary activities are placeholder suggestions.
- Memory is temporary and resets when the application stops.
- Budget optimization selects the cheapest available combination but does not guarantee that it fits the specified budget.

## 🔮 Future Enhancements

- Integrate real-time flight search APIs.
- Connect hotel booking and accommodation APIs.
- Implement AI-powered personalized itinerary generation.
- Add persistent memory using a database.
- Introduce currency conversion and expense tracking.
- Develop a web interface using Flask or FastAPI.
- Implement more advanced budget optimization algorithms.

## 🎯 Project Objective

The main objective of TripGenie is to demonstrate how multiple specialized agents can collaborate to solve a real-world problem through modular design, task delegation, cost estimation, and coordinated decision-making.

---

**Built with Python 🐍 | Exploring Multi-Agent Systems and Intelligent Travel Planning**
