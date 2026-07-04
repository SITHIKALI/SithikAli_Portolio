# Mohamad Sithik Ali | Professional Portfolio

A premium, responsive portfolio website built using **Django** and **Tailwind CSS v4** with **DaisyUI**. Designed with a modern, glassmorphic dark theme and featuring smooth animations, this portfolio showcases my technical journey in software development, machine learning, and ESG (Environmental, Social, and Governance) technology.

---

## 🚀 Features

- **Modern Glassmorphic UI**: Sleek dark mode design leveraging custom Tailwind CSS configurations.
- **Featured Projects Showcase**: An interactive projects page detailing live applications (such as "Creative Blog") and deep-learning/ML repositories.
- **Responsive Navigation**: Adaptive hamburger menu for mobile devices and system-aware active page states.
- **Resume Integration**: Integrated downloading capability for a resume from the navigation bar.
- **Social Connect**: Quick access to professional networks including LinkedIn, GitHub, HackerRank, and Credly.
- **Tailwind v4 Integration**: Highly optimized CSS builds using Node.js and `@tailwindcss/postcss`.

---

## 🛠️ Tech Stack

- **Backend**: Django (Python 3.x)
- **Frontend**: Tailwind CSS v4, DaisyUI, FontAwesome 6, Vanilla JavaScript
- **Build Tools**: Node.js & npm, PostCSS CLI

---

## 📁 Project Structure

```text
├── core/                   # Django Core App
│   ├── templates/core/     # HTML Pages (home, about, projects, contact, base)
│   ├── urls.py             # App Routing
│   └── views.py            # Page View Controllers
├── theme/                  # Tailwind CSS v4 App (Node.js Workspace)
│   ├── static_src/         # Tailwind source files & package.json
│   └── static/             # Compiled CSS output directory
├── static/                 # Global Static Assets (images, resume)
├── portfolio/              # Main Django Configuration App
├── manage.py               # Django CLI Entry point
└── requirements.txt        # Python Dependencies
```

---

## 💻 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- **Python (3.10+)**
- **Node.js & npm** (Required for compiling Tailwind CSS)

---

### Step-by-Step Installation

#### 1. Set Up Virtual Environment

Clone or navigate to the project directory and create a Python virtual environment:

```bash
# Create a virtual environment
python -m venv venv

# Activate it (Linux/macOS)
source venv/bin/activate

# Activate it (Windows)
venv\Scripts\activate
```

#### 2. Install Python Dependencies

Install Django and the required extensions:

```bash
pip install -r requirements.txt
```

#### 3. Install Tailwind CSS Dependencies

Navigate to the theme project or run the Django Tailwind helper to install NPM packages:

```bash
python manage.py tailwind install
```

---

## 🏃 Running the Application

To run the project in development mode, you need **two terminal sessions** active (or run them in the background):

### Terminal 1: Start Django Server

Launch the local Django development server:

```bash
python manage.py runserver
```
The site will be accessible at: **`http://127.0.0.1:8000/`**

### Terminal 2: Start Tailwind Watcher

Start the Tailwind CSS compiler in watch mode to automatically compile code changes:

```bash
python manage.py tailwind start
```

---

## 📦 Production Build

Before deploying the website, generate a minified and optimized stylesheet:

1. **Build Production Tailwind CSS**:
   ```bash
   python manage.py tailwind build
   ```
2. **Collect Static Assets**:
   ```bash
   python manage.py collectstatic --noinput
   ```
