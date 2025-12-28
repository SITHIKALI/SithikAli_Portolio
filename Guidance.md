# Install Django
pip install django

# Create the Django project (named 'portfolio')
django-admin startproject portfolio .

# Create a virtual environment

python -m venv venv

# Create a core app

python manage.py startapp core

register the app in settings.py

# Setup project urls.py

Open portfolio/urls.py
add "path('', include('core.urls'))"

create core/urls.py 

# Create Views in core/views.py

#  Create Template Directory & Base HTML
Inside the core folder, create a new folder called templates
Inside templates, create another folder called core
→ Full path: core/templates/core/

Inside core/templates/core/, create a file named base.html

# Create Individual Page Templates
Now create the four page templates inside core/templates/core/.

Create home.html, about.html, projects.html, and contact.html.

# Configure Static Files (CSS, Images, etc.)
Inside static, create:
css/
images/
js/ (optional for now)

Add the following to settings.py:

```python
import os

# Static files (CSS, JavaScript, Images)
STATIC_URL = '/static/'
STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static'),
]
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')

```

# Install & Configure Tailwind CSS

```bash
# Install django-tailwind
pip install django-tailwind

# 3. Verify it's installed
pip show django-tailwind

# Create a Tailwind-compatible theme app (we'll call it 'theme')
python manage.py tailwind init

# Install Tailwind CSS via npm
python manage.py tailwind install
```

note : 
If you don’t have npm installed, install Node.js first:
On Ubuntu/Debian: sudo apt install nodejs npm