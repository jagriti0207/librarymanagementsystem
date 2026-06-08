🚀 Features
Book Management – Add, edit, delete, and search books (title, author, ISBN, genre).

Member Management – Register members, view borrowing history, manage membership status.

Borrow & Return – Issue books, track due dates, handle renewals.

Fine Calculation – Auto‑calculate overdue fines; accept payments.

Reservations – Members can reserve books that are currently checked out.

Dashboard – Overview: total books, available copies, active members, pending fines.

Reports – Generate borrowing trends, most popular books, fine collections (PDF/CSV).

Role‑based Access – Librarian (full control) vs. Staff (limited access).

🛠️ Tech Stack
Layer	Technology
Backend	Django, Django REST Framework (optional)
Frontend	HTML5, Bootstrap 5, JavaScript, Chart.js
Database	PostgreSQL / SQLite (dev)
Auth	Django sessions + custom permissions
Deployment	Docker, Gunicorn, Nginx (optional)
📁 Project Structure
text
librarymanagementsystem/
├── manage.py
├── requirements.txt
├── .env.example
├── Dockerfile
├── core/
│   ├── settings.py
│   └── urls.py
├── apps/
│   ├── books/           # Book catalog and inventory
│   ├── members/         # Member profiles and history
│   ├── transactions/    # Borrow/return, fines
│   └── reports/         # Analytics and exports
├── static/
├── media/               # Book cover images
└── templates/
🧪 Getting Started
Prerequisites
Python 3.10+

PostgreSQL (optional – SQLite works locally)

Git

Installation
bash
# 1. Clone the repository
git clone https://github.com/jagriti0207/librarymanagementsystem.git
cd librarymanagementsystem

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables
cp .env.example .env
# Edit .env with your secret key, DB credentials

# 5. Run migrations
python manage.py migrate

# 6. Create a librarian superuser
python manage.py createsuperuser

# 7. Load sample data (optional)
python manage.py loaddata sample_books.json

# 8. Start the server
python manage.py runserver
