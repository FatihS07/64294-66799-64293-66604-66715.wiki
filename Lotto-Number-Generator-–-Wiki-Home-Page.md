 # Welcome to the 🎰 Lotto Number Generator

**64294(Fatih Sanlı)-66799(Emir Akyer)-64293(Sarkhan Rahimov)-66604(Ali Valiyev)-66715(Shahin Feyzizade)**

 

# 📌 Project Purpose:
**Lotto Number Generator is a full-stack web application that generates random lottery numbers for users, saves the results in a database, and provides real-time statistics.**


# 🎯 Objectives:

* Generate 6 random lottery numbers per draw
* Save each draw with timestamps
* Provide statistics such as:
* Number of draws in the last 24 hours
* Total number of draws
* Most frequently drawn numbers


# 🧱 System Architecture:

The application follows the MVC (Model-View-Controller) design pattern:

* Model: LottoDraw with JSONField to store the numbers
* View: Django REST API + Vue 3 components
* Controller: URL routing via Django urls.py and Vue Router

# 🛠️ Technologies Used:

## Backend

1. Python 3.x
1. Django 5.0
1. Django REST Framework
1. SQLite (PostgreSQL compatible)
1. CORS support with corsheaders middleware

## Frontend

1. Vue 3
1. Vuetify 3
1. Vite
1. TypeScript

# 🗃️ Database Model:

## Python:

`class LottoDraw(models.Model):`

`numbers = models.JSONField()`

`created_at = models.DateTimeField(auto_now_add=True)`


# 🔗 API Endpoints


# Method                # Endpoint                             # Description

> GET         ---      /api/generate/       ---       Generates and saves a new set of numbers

> GET         ---      /api/stats/          ---        Returns statistics from the last 24h & all-time
         
