🩺 Doctor–Patient Management System (Django)

A simple web-based system that allows doctors and patients to register and log in through a common authentication interface.
Patients and doctors have separate dashboards but use a unified signup and login page.

🚀 Features

Unified signup and login system for both user types.

Role-based redirection:

Doctors → Doctor Dashboard

Patients → Patient Dashboard

Secure authentication with Django’s custom user model.

Validation to prevent wrong-role login (e.g., patient trying to log in as doctor).

Extendable structure for medical data, appointments, and prescriptions.

🛠️ Tech Stack

Backend: Django (Python)

Frontend: HTML, CSS, Bootstrap

Database: SQLite (default, configurable)

⚙️ Installation & Setup
# 1️⃣ Clone the repository
git clone https://github.com/samuelbaiju/banao-task1.git
cd banao_task

# 2️⃣ Create and activate virtual environment
python -m venv env
source env/bin/activate     # on macOS/Linux
env\Scripts\activate        # on Windows

# 3️⃣ Install dependencies
pip install -r requirements.txt

# 4️⃣ Apply migrations
python manage.py makemigrations
python manage.py migrate

# 5️⃣ Create a superuser (optional)
python manage.py createsuperuser

# 6️⃣ Run the server
python manage.py runserver


Then visit 👉 http://127.0.0.1:8000/

👥 User Roles
👩‍⚕️ Doctor

Registers via signup form → chooses “Doctor”

Accesses doctor dashboard after login

🧑‍⚕️ Patient

Registers via signup form → chooses “Patient”

Accesses patient dashboard after login

⚠️ Error Handling

If a patient tries to log in selecting “Doctor” → error message shown.

Similarly, a doctor selecting “Patient” will be denied access.
