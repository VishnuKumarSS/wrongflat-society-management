# WrongFlat

<a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/wrongflat.png" alt="WrongFlat: the society dashboard with your flat among numbered doors, news and visitors"></a>

<p>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/wrongflat-2.png" width="49%" alt="WrongFlat: the residents, grouped by tower"></a>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/wrongflat-3.png" width="49%" alt="WrongFlat: the Rent a flat form, with a door showing the flat type"></a>
</p>

🏘️ A web app for society management, facilitating house sales/rentals, featuring a news carousel, complaint submission, and direct contact with the manager. New users receive a Gmail OTP for registration verification.

## 🚀 Features
- User Registration with Gmail OTP verifications
- Latest news from their own society management admins
- Admin exclusive features like adding news to be shown to everyone living in their society
- Recent Visitors list
- Application forms to buy and rent flats
- Complaint feature and Contact support

## 🖼️ Screenshots

Sign in, and register:

<p>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/sign-in.png" width="49%" alt="WrongFlat: the log in page with the door logo beside the email and password fields"></a>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/register.png" width="49%" alt="WrongFlat: the register form, with a door that shows your flat number"></a>
</p>

Dashboard, and residents:

<p>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/dashboard.png" width="49%" alt="WrongFlat: the dashboard with numbered doors, news, recent visitors and help links"></a>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/residents.png" width="49%" alt="WrongFlat: the resident list, grouped by tower with a door for each flat"></a>
</p>

Buy a flat, and rent a flat:

<p>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/buy-a-flat.png" width="49%" alt="WrongFlat: the buy a flat form, with a door showing the flat type"></a>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/rent-a-flat.png" width="49%" alt="WrongFlat: the rent a flat form, with flat type, members and facilities"></a>
</p>

Add a visitor, and add news:

<p>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/add-visitor.png" width="49%" alt="WrongFlat: the form to add a visitor"></a>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/add-news.png" width="49%" alt="WrongFlat: the add news form, with publish and draft options"></a>
</p>

Complaint, and suggestion:

<p>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/complaint.png" width="49%" alt="WrongFlat: the complaint form, in soft red"></a>
  <a href="https://github.com/VishnuKumarSS/wrongflat-society-management"><img src="docs/images/screens/suggestion.png" width="49%" alt="WrongFlat: the suggestion form, in soft green"></a>
</p>

## 📚 What I've learned
- Focused a lot on learning Django framework
- Learnt the containerization using Docker
- Sending emails using SMTP servers
- Celery workers
- And much more...


## ⚡ Main Technologies
<code>Python</code> <code>Django</code> <code>HTML</code> <code>CSS</code> <code>JavaScript</code> <code>Postgresql</code> <code>Jinja2</code> <code>Docker</code> <code>Redis</code> <code>Celery</code>

## ⚙️ Installation
```bash
# Clone the repository to your local machine.
git clone https://github.com/VishnuKumarSS/wrongflat-society-management.git
```
**Create & Activate the Virtual Environment:**
```bash
# Create the virtual environment
$ python -m venv venv

# Activate the virtual environment in Windows (In git bash)
$ source venv/Scripts/activate
# Activate the virtual environment in Linux/Mac
$ source venv/bin/activate
```
**Install the required python packages:**
```bash
$ pip install -r requirements.txt
```
## Run the application:
**Create the .env file:**
```bash
$ cp .env.example .env

# Make a secret key, and paste it into .env as SECRET_KEY. Fill in the database and email details too.
$ python -c "import secrets; print(secrets.token_urlsafe(50))"
```
**Start it:**
```bash
# Create and Apply migrations
$ python manage.py makemigrations
$ python manage.py migrate

# Create superuser to help managing for the first time
$ python manage.py createsuperuser

# To start the Django server
$ python manage.py runserver
```
**View the app:**
> Open http://127.0.0.1:8000/ (or the address shown in your console) in your web browser to view the app.
