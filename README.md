# Python Learning — Django Web Application

A Django web application built around **Users**, **Profiles**, **Posts**, and **Tags**, demonstrating core Django patterns including model relationships (One-to-One, One-to-Many, and Many-to-Many), model forms, class/function views, URL routing, and HTML templates.

---

## Project Structure

```text
python-learning-main/
├── manage.py                     # Django command-line management script
├── db.sqlite3                    # Default SQLite database
├── myproject/                    # Project configuration package
│   ├── settings.py               # Installed apps, database, templates, and middleware config
│   ├── urls.py                   # Root URL configuration
│   ├── wsgi.py                   # WSGI entry point
│   └── asgi.py                   # ASGI entry point
└── myapp/                        # Main application module
    ├── models.py                 # Profile, Post, and Tag models
    ├── views.py                  # Request handlers for users, profiles, posts, and tags
    ├── urls.py                   # App-level URL routes
    ├── forms.py                  # ModelForms (ProfileForm, PostForm, TagForm)
    ├── admin.py                  # Django admin site registrations
    ├── migrations/               # Database schema migrations (0001 to 0004)
    └── templates/myapp/          # HTML templates (base, home, posts, profiles, tags, users)
```

---

## Data Models & Relationships

The application centers on four connected models:

* **User (`django.contrib.auth.models.User`)**
  * Built-in Django authentication model representing registered users.
* **Profile (`myapp.models.Profile`) — One-to-One (`OneToOneField`)**
  * Linked 1-to-1 with `User` (`related_name="profile"`, `on_delete=models.CASCADE`).
  * Stores `bio`, `location`, and `birth_date`.
* **Post (`myapp.models.Post`) — One-to-Many (`ForeignKey`)**
  * Linked to an `author` (`User`, `related_name="posts"`, `on_delete=models.CASCADE`).
  * Stores `title`, `content`, `created_at`, and associated `tags`.
* **Tag (`myapp.models.Tag`) — Many-to-Many (`ManyToManyField`)**
  * Linked to `Post` via `Post.tags` (`related_name="posts"`, `blank=True`), creating the `myapp_post_tags` join table.
  * Stores a unique `name` ordered alphabetically.

---

## Prerequisites

* **Python 3.10+** (developed with Python 3.13 / 3.14)
* **Django** (`pip install django`)

---

## Quick Start (Local Setup)

### 1. Navigate to the Project Directory
Make sure you are in the inner directory containing `manage.py`:
```bash
cd python-learning-main
```

### 2. Create and Activate a Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install django
```

### 4. Configure the Database (Optional)
By default, `myproject/settings.py` connects to `db.sqlite3`. To use a fresh SQLite database, update `DATABASES` in `myproject/settings.py`:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'new_db.sqlite3',
    }
}
```

### 5. Apply Migrations
```bash
python manage.py migrate
```

### 6. Create a Superuser (Admin Access)
```bash
python manage.py createsuperuser
```

### 7. Run the Development Server
```bash
python manage.py runserver
```
Open your browser and visit:
* **App Home:** `http://127.0.0.1:8000/`
* **Admin Panel:** `http://127.0.0.1:8000/admin/`

---

## Known Fixes & Notes

If you are running an unmodified copy of the starter archive, verify these two items first:
1. **`myapp/forms.py`:** Ensure `Tag` is imported from `.models` (`from .models import Post, Profile, Tag`) so `TagForm` resolves `model = Tag`.
2. **`myapp/models.py`:** Ensure `Tag.__str__` returns `self.name` rather than `self.title`.
