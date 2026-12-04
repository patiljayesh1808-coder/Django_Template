# Django Classroom Template Projects

A collection of beginner-level Django practice projects created while learning web development with Python and Django.

## About

This repository contains multiple small Django projects. The projects demonstrate the basic structure and workflow of a Django application, including:

- Creating Django projects and applications
- Configuring project and application URLs
- Writing function-based views
- Rendering HTML templates
- Organizing Django project files

## Repository Structure

```text
Django_ClassRoom/
├── Pro2/
│   ├── Pro2/
│   └── temp_2/
├── Proj3/
│   ├── Proj3/
│   └── temp_3/
├── Proj4/
│   ├── Proj4/
│   └── temp_4/
├── Proj5/
│   ├── Proj5/
│   └── temp_5/
├── Proj6/
│   ├── Proj6/
│   └── temp_6/
├── Proj7/
│   ├── Proj7/
│   └── temp_7/
├── Proj8/
│   ├── Proj8/
│   └── temp_8/
├── Proj9/
│   ├── Proj9/
│   └── temp_9/
└── Web_development/
    └── Project_name/
        ├── Project_name/
        └── start_project/
```

Each project folder is a separate Django project and should be run independently.

## Technologies Used

- Python
- Django
- HTML
- SQLite (Django's default database configuration)

## Requirements

- Python 3.10 or later
- Django 5.2

## How to Run a Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/Django_ClassRoom.git
   ```

2. Open the repository folder:

   ```bash
   cd Django_ClassRoom
   ```

3. Move into the Django project you want to run. For example:

   ```bash
   cd Proj3
   ```

4. (Recommended) Create and activate a virtual environment:

   **Windows**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

   **macOS / Linux**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

5. Install Django:

   ```bash
   python -m pip install "Django>=5.2,<5.3"
   ```

6. Apply database migrations:

   ```bash
   python manage.py migrate
   ```

7. Start the development server:

   ```bash
   python manage.py runserver
   ```

8. Open the local URL shown in the terminal. Some projects use a project-specific URL prefix such as `/Temp3/`, `/Temp4/`, etc. Check that project's `urls.py` file for the correct path.

To run another project, stop the server with `Ctrl + C`, move to its folder (for example, `Pro2` or `Proj5`), and repeat the steps.

## Learning Purpose

These projects are part of my practical learning journey in Python and Django. They help me understand Django's project structure, URL mapping, views, and template rendering.

## Author

**Jayesh Nandlal Patil**

- GitHub: [patiljayesh1808-coder](https://github.com/patiljayesh1808-coder)

---

*This repository is intended for learning and practice.*
