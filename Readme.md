# Django REST Project Setup Guide

## 📌 Project Setup (Windows)

### 1️⃣ Create virtual environment

```bash
py -m venv venv
```

### 2️⃣ Activate virtual environment

```bash
.\venv\Scripts\activate
```

### 3️⃣ Upgrade pip

```bash
py -m pip install --upgrade pip
```

### 4️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Create Django Project & App

### 5️⃣ Create Django project

```bash
django-admin startproject core
```

### 6️⃣ Go to project directory

```bash
cd core
```

### 7️⃣ Create main app

```bash
python manage.py startapp main
```

---

## ⚙️ Configure `settings.py`

### 8️⃣ Add apps to `INSTALLED_APPS`

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'rest_framework',
    'corsheaders',
    'main.apps.MainConfig',
]
```

---

### 9️⃣ Enable CORS (for fetch / frontend requests)

Add **middleware**:

```python
MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```

Add allowed origins:

```python
CORS_ALLOWED_ORIGINS = [
    "http://127.0.0.1:5500",
]
```

---

## 🗄️ MySQL Database Configuration

### 🔟 Install MySQL client

```bash
pip install mysqlclient
```

### Configure database in `settings.py`

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'your db name',
        'USER': 'your username',
        'PASSWORD': 'your password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

---

## 🧱 Migrations

### 1️⃣1️⃣ Create migrations

```bash
python manage.py makemigrations
```

### 1️⃣2️⃣ Apply migrations

```bash
python manage.py migrate
```

---

## 👤 Admin Panel

### 1️⃣3️⃣ Create superuser

```bash
python manage.py createsuperuser
```

Access admin panel:

```
http://127.0.0.1:8000/admin/
```

---

## ▶️ Run Server

### 1️⃣4️⃣ Start development server

```bash
python manage.py runserver
```

Server will be available at:

```
http://127.0.0.1:8000/
```

---

## 📦 Requirements Example (`requirements.txt`)

```txt
Django
djangorestframework
django-cors-headers
mysqlclient
```

---

## ✅ Done!

Project is now ready for:

* REST API development
* Frontend fetch requests
* MySQL database
* Admin panel management
