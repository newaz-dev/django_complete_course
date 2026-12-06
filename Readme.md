# Django Full Course with Python

Welcome to our learning platform! This is our first Django class. I hope we will enjoy learning throughout this course.

## Module 01: Introduction and Installation

### 1. What is Django?

Django is a high-level web application framework written in the Python programming language.

It follows the **MVT (Model-View-Template)** architectural pattern.

Django is also known as a **Batteries-Included Framework** because it provides many built-in features, including authentication, database management, URL routing, security, and an administration panel.

---

### 2. Checking Python and Django Installation

First, check whether Python and Django are already installed on your device.

**Step 1: Check the Python version.**

`python --version`

**Step 2: Check the Django version.**

`django-admin --version`

**Step 3: Alternatively, check the Django version using Python.**

`python -m django --version`

If Django is not installed, you may receive an error such as:

- `No module named django`
- `'django-admin' is not recognized as an internal or external command`

---

### 3. Global Installation of Django

To install Django outside a virtual environment:

`pip install django`

However, using a virtual environment is recommended for project development.

---

### 4. Creating a Virtual Environment

There are two common methods for creating a Python virtual environment.

#### Method 1: Using virtualenv

Install the virtualenv package:

`pip install virtualenv`

Create a virtual environment:

`virtualenv room_01`

#### Method 2: Using Python's Built-in venv Module

Create a virtual environment directly using Python:

`python -m venv venv_with_direct_python`

This method does not require installing an additional package.

---

### 5. Activating the Virtual Environment

Run the appropriate command from the directory containing your virtual environment.

**Windows PowerShell:**

`.\room_01\Scripts\Activate.ps1`

**Windows Command Prompt (CMD):**

`room_01\Scripts\activate.bat`

**Git Bash on Windows:**

`source room_01/Scripts/activate`

#### PowerShell Execution Policy Error

If PowerShell prevents the activation script from running, execute:

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

Then try activating the virtual environment again.

After successful activation, the virtual environment name will appear at the beginning of the terminal prompt.

Example:

`(room_01) PS G:\Django Full Course with Python\Module01>`

---

### 6. Installing Django Inside the Virtual Environment

After activating the virtual environment, install Django:

`python -m pip install django`

Verify the installation:

`python -m django --version`

The command will display the installed Django version.

---

### 7. Deactivating the Virtual Environment

To deactivate the virtual environment:

`deactivate`

The terminal prompt will return to its original form.

---

### 8. Managing Dependencies

Save the installed Python packages:

`pip freeze > requirements.txt`

Install packages from the requirements file:

`python -m pip install -r requirements.txt`

Virtual environment directories should not be uploaded to GitHub. Instead, exclude them using a `.gitignore` file.

---

**End of Module 01 — Django Introduction and Installation**