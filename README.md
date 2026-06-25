# Advanced Django To-Do List Application

Welcome to the Advanced Django To-Do List! This application is built with Django and Vanilla CSS, featuring a beautiful modern glassmorphic UI, task categorization, priority levels, and user authentication.

## Features
- **User Authentication**: Secure login and registration system.
- **Task Management**: Full CRUD operations (Create, Read, Update, Delete) on tasks.
- **Advanced Task Fields**: Set due dates, priorities (Low, Medium, High), and categories.
- **Search**: Search for specific tasks easily.
- **Modern Aesthetic UI**: A visually stunning dark mode with glassmorphism effects and micro-animations.

## Prerequisites
- Python 3.8+
- pip (Python package manager)

## Step-by-Step Setup Guide

Follow these instructions exactly to build and run this application on your local machine.

### Step 1: Clone or Navigate to the Project Directory
Ensure you are in the directory containing `manage.py` (`todo_project`).

```bash
cd "d:\Django Projects\todo_project"
```

### Step 2: Create and Activate a Virtual Environment
It is highly recommended to use a virtual environment to manage dependencies.

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Django
Install Django inside your activated virtual environment.

```bash
pip install django
```

### Step 4: Apply Database Migrations
Create the necessary database tables (including default auth tables and our custom `todo` models).

```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 5: Create a Superuser (Optional but recommended)
If you want to access the Django Admin panel to manage categories or users, create a superuser.

```bash
python manage.py createsuperuser
```
Follow the prompts to set your username, email, and password.

### Step 6: Start the Development Server
Run the local Django development server.

```bash
python manage.py runserver
```

### Step 7: Access the Application
Open your web browser and navigate to:
[http://127.0.0.1:8000/](http://127.0.0.1:8000/)

- You will be redirected to the login page.
- Click "Register here" to create a new user account.
- Once registered, you can start managing your tasks!
- You can access the Django admin panel at [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/) to manage Categories or view database records.

---
Enjoy your new Advanced Django To-Do List!
