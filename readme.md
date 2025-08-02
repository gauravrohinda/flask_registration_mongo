Step 1: Install the required packages
Open your terminal in the project folder and run:

bash
Copy
Edit
python -m venv venv         # Create virtual environment
venv\Scripts\activate       # (Windows) Activate it
# Or for Mac/Linux: source venv/bin/activate

pip install flask flask-wtf flask-pymongo flask-login wtforms werkzeug dnspython
Step 2: Create a requirements.txt (optional but good practice)
bash
Copy
Edit
pip freeze > requirements.txt

Open http://127.0.0.1:5000 in your browser.

Go to /register → Register a new user.

Then go to /login → Login with the same credentials.

Finally, go to /dashboard (protected page).

set FLASK_APP=app.py
