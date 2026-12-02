# Expense Tracker

A personal finance web app built with Django. Track your expenses and income, set savings goals, see spending statistics and export reports.

## Features

- **User accounts**: register, log in, reset your password by email
- **Expenses**: add, edit, delete and search expenses, and set a daily spending limit
- **Income**: track income by source, with a monthly income summary
- **Statistics**: charts of spending by category and income over time
- **Savings goals**: create goals and add money towards them
- **Reports**: export your data as PDF, CSV or Excel (.xlsx)
- **Automatic categories**: a REST API endpoint suggests a category from an expense's description using a model trained on `dataset.csv`
- **Preferences**: choose your currency (from `currencies.json`)

## Tech stack

- Python and Django 4.2
- Django REST Framework
- SQLite
- pandas, scikit-learn and NLTK for category prediction
- matplotlib for charts
- ReportLab for PDF export, openpyxl for Excel export

## Project structure

| Folder | What it does |
| --- | --- |
| `expensetracker/` | Project settings and main URL routes |
| `authentication/` | Registration, login, password reset |
| `expenses/` | Expense tracking and statistics |
| `userincome/` | Income tracking and report exports |
| `goals/` | Savings goals |
| `api/` | Category prediction API |
| `userpreferences/` | Currency preference |
| `userprofile/` | Profile and income sources |
| `report_generation/` | Report helpers |
| `templates/`, `static/` | HTML templates, CSS, JavaScript and images |

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/Expensetracker.git
   cd Expensetracker
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv env
   env\Scripts\activate        # Windows
   source env/bin/activate     # macOS / Linux
   ```

3. Install the dependencies:

   ```bash
   pip install django djangorestframework pandas scikit-learn nltk matplotlib reportlab openpyxl validate_email requests
   ```

4. Set up the database:

   ```bash
   python manage.py migrate
   python manage.py createsuperuser   # optional, for the admin site
   ```

5. Run the development server:

   ```bash
   python manage.py runserver
   ```

   Open http://127.0.0.1:8000 in your browser.

## Email setup

Password reset emails are sent through Gmail SMTP. The settings are read from environment variables, so no password is stored in the code. Before running the server, set your Gmail address and a [Gmail app password](https://support.google.com/accounts/answer/185833):

```powershell
# Windows PowerShell
$env:EMAIL_HOST_USER = "you@gmail.com"
$env:EMAIL_HOST_PASSWORD = "your-app-password"
```

```bash
# macOS / Linux
export EMAIL_HOST_USER="you@gmail.com"
export EMAIL_HOST_PASSWORD="your-app-password"
```

The app runs without these, but password reset emails won't be sent.
