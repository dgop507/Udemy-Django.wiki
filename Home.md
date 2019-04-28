## Django Commands

### Activating virtual environment
`conda activate myDjango env`

### Starting a new project
`django-admin startproject <<project_name>>`

### Starting a new application
`django-admin startapp <<application_name>>`

### Migrating changes
1. `python manage.py migrate`
2. `python manage.py makemigrations`

### Starting server
`python manage.py runserver`

### Creating superuser
`python manage.py createsuperuser`