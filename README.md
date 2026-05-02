# Farm2Market

Farm2Market is a Django-based web application that connects farmers directly with buyers. The project demonstrates a simple farm-to-market platform where farmers can list produce, buyers can search available products, and backend C++ algorithms are used for search, sorting, and farmer-buyer matching.

## Features

- Clean homepage for the Farm2Market platform
- Farmer detail entry and listing page
- Search farmers/products by name, crop, or region
- Sort market data by price, crop, or region
- Match buyers with farmers based on crop, region, and budget
- Django models for Farmers and Buyers
- C++ algorithm integration with Django using Python subprocesses
- SQLite database for local development
- Static assets and responsive frontend styling

## Tech Stack

- **Backend:** Django
- **Frontend:** HTML, CSS, Bootstrap
- **Database:** SQLite
- **Algorithms:** C++
- **Language Runtime:** Python

## Project Structure

```text
Farm2Market-main/
│
├── agroconnect/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── market/
│   ├── cpp_algos/
│   │   ├── search.cpp
│   │   ├── sort.cpp
│   │   ├── match.cpp
│   │   ├── farmers.cpp
│   │   └── data/
│   │
│   ├── migrations/
│   ├── static/
│   │   ├── style.css
│   │   └── images
│   │
│   ├── templates/
│   │   ├── index.html
│   │   ├── search.html
│   │   ├── results.html
│   │   └── farmers.html
│   │
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   └── cpp_runner.py
│
├── manage.py
├── db.sqlite3
└── .gitignore

Main Modules
Django App
The main Django app is market.

It contains:
models.py for Farmer and Buyer database models
views.py for handling homepage, search, sorting, matching, and farmer form logic
urls.py for app-level routing
templates/ for frontend pages
static/ for CSS and images

C++ Algorithms
The project includes C++ programs inside:

market/cpp_algos/
These programs are executed from Django using Python's subprocess module.
File        Purpose
search.cpp	Searches farmers by name, crop, or region
sort.cpp	  Sorts farmer data using merge sort
match.cpp	  Matches farmers with buyer requirements
farmers.cpp	Handles farmer data input/output logic

Routes
URL	              Description
/	                Homepage
/search/	        Search, sort, and match form page
/search/results/	Displays search results
/sort/	          Displays sorted market data
/match/	          Displays buyer-farmer matches
/farmers/	        Add and view farmers
/admin/	          Django admin panel

How It Works
Users open the Farm2Market website.
Farmers can add their produce details.
Buyers can search crops or farmers by keyword.
Market data can be sorted by price, crop, or region.
Buyer requirements are matched with available farmers using the C++ matching algorithm.
Results are displayed through Django templates.

Future Improvements
Add user authentication for farmers and buyers
Add order placement functionality
Store C++ algorithm data dynamically from the database
Add cart and checkout features
Improve admin dashboard
Add product images uploaded by farmers
Make C++ execution cross-platform
Add REST API support

Author
Developed as a Django and C++ based farm-to-market platform project.

License
This project is for educational purposes. You can update this section with your preferred license.
