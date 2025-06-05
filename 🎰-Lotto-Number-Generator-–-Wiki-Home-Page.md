 # Welcome to the Lotto Number Generator  🎰 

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

1. **Framework:** Django 5.0
1. **Database:** SQLite (PostgreSQL compatible)
1. **API:** Django REST Framework
1. **Security:** CORS & CSRF protection for frontend integration

## Frontend

1. **Framework:** Vue 3 + TypeScript
1. **UI Library:** Vuetify 3
1. **Bundler:** Vite
1. **Communication:** Proxy-configured REST API calls to Django backend
1. **Testing:** Vitest for unit tests


# 🗃️ Database Model:

## Python:

`class LottoDraw(models.Model):`

`numbers = models.JSONField()`

`created_at = models.DateTimeField(auto_now_add=True)`


# 🔗 API Endpoints:


##  Method         ---        Endpoint       ---                       Description

> GET         ---      /api/generate/       ---       Generates and saves a new set of numbers

> GET         ---      /api/stats/          ---        Returns statistics from the last 24h & all-time
 
        
# 💻 Frontend Structure:

The Vue frontend is component-driven and structured as follows:


* src/components/

* TheSpinWheel.vue – Animation for number generation

* TheNumberTiles.vue – Display of generated numbers

* StatsCard.vue – Shows statistical data

* ToggleTheme.vue – Switch between dark/light modes

* src/views/GameView.vue – Main page

* services/lottoService.ts – Handles API calls

* vite.config.ts – Proxy configuration for backend communication


# 🔐 Security Features:

* CORS enabled for localhost:5173
* CSRF trusted origins configured
* Recommended: DEBUG=False for production

# 🧪 Testing Strategy:

* Frontend: Vitest unit test setup is available
* Backend: Pytest/unittest integration 

# 📸 Screenshots & UI Preview:

Below are screenshots showcasing the user interface and main components of the Lotto Number Generator application:

**🎡 Spin Wheel Component:**
This component animates and generates random lottery numbers when the user clicks the "Spin" button.

**🔢 Number Tiles Display:**
Displays the set of 6 random numbers in styled visual tiles.

**📊 Statistics Card:**
Shows real-time statistics such as:

1. Total number of draws
1. Draws in the last 24 hours
1. Most frequently drawn number


**🌗 Theme Toggle:**
Allows switching between light and dark modes for a personalized experience.

![11](https://github.com/user-attachments/assets/7a4a3359-1870-4bce-baf9-70ff6c2c2027)
![22](https://github.com/user-attachments/assets/5c857353-9e8e-4b87-898b-6db69577e8d7)
![33](https://github.com/user-attachments/assets/43d8d4e5-cb88-43bb-aef0-7471531b43da)
![44](https://github.com/user-attachments/assets/2bba1a51-c397-4a9b-98cb-2919e67762f4)

https://github.com/user-attachments/assets/99d58b3d-7cfa-49cf-ae0e-b7b1a43c25cb




# ✅ Summary:

* **Frontend:** Vue 3 + Vuetify SPA hosted locally on port 5173
* **Backend:** Django 5.0 app running on port 8000
* **Communication:** Handled via RESTful API and CORS middleware
* **Architecture:** Clear MVC structure (Model = LottoDraw, Views = API, Controller = URL dispatching)

