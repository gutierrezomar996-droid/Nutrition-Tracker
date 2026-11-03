# Nutrition Tracker

A web app built with Python and Flask where you search for a food, see its calories and nutrients, and log it as a meal. It adds up your daily totals and shows how many calories you have left toward a goal you set.

## Features

- Search foods and view macros and micronutrients
- Enter a serving size in grams and the values scale to match
- Log meals as breakfast, lunch, dinner, or as a snack
- View meal history with daily totals.(Calories, Protien, Carbs, Fiber)
- Set a daily calorie goal and see calories remaining after each meal
- Delete logged meals

## Tech Stack

- Python and Flask (backend and routing)
- SQLite with Flask-SQLAlchemy (database)
- Open Food Facts API (nutrition data)
- HTML, CSS, and Jinja templates (frontend)
## Limitations

- Nutrition data comes from Open Food Facts free API, which is best for packaged foods like snacks and drinks from well known brands. Whole foods like grilled chicken breast may return no results.

## Future Improvements

- Add the USDA API as a fallback so whole foods like chicken breast and ground beef can return real results.

## Screenshots
![Home Page](screenshots/home.png)
![Results Page](screenshots/results.png)
![Nutrients Page](screenshots/nutrients-page.png)
![Calorie Goal Page](screenshots/calorie-setter.png)

## How to Run Locally

```bash
git clone https://github.com/gutierrezomar996-droid/Nutrition-Tracker.git
cd Nutrition-Tracker
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Then open http://127.0.0.1:5000 in your browser.

## What I Learned

- How to build a fullstack app.
- How to connect a Flask backend to a database and an external API.
- How to debug errors and handle missing data using `.get()` and `or 0`, so the app doesn't crash when the API returns `None`.
- How to use Flask sessions to remember a user's daily calorie goal between pages and how to calculate the calories remaining from it.
- How to use Git to commit and push each new feature to GitHub.