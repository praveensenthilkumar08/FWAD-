# FWAD-
EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
Django CRUD Application for Student Records
PROGRAM

Step 1: Create the project and app (terminal)

bash
pip install django
django-admin startproject studentproject
cd studentproject
python manage.py startapp studentapp

Step 2: Register the app, studentproject/settings.py

python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'studentapp',          # added
]

Step 3: Model, studentapp/models.py

python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name

Step 4: Run migrations (terminal)

bash
python manage.py makemigrations
python manage.py migrate

Step 5: Views, studentapp/views.py

python
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

# READ
def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})

# CREATE
def add(request):
    if request.method == 'POST':
        name = request.POST.get('name')
        email = request.POST.get('email')
        Student.objects.create(name=name, email=email)
    return redirect('home')

# UPDATE
def update(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.name = request.POST.get('name')
        student.email = request.POST.get('email')
        student.save()
    return redirect('home')

# DELETE
def delete(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.delete()
    return redirect('home')

Step 6: App URLs, create studentapp/urls.py

python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]

Step 7: Project URLs, studentproject/urls.py

python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('studentapp.urls')),
]

Step 8: Template, create studentapp/templates/home.html

html
<!DOCTYPE html>
<html>
<head>
    <title>Student CRUD</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 30px; }
        table { border-collapse: collapse; width: 80%; margin-top: 15px; }
        th, td { border: 1px solid #444; padding: 8px; text-align: center; }
        th { background: #f0f0f0; }
        input { padding: 5px; }
        button { padding: 5px 10px; cursor: pointer; }
        .del { background: #e74c3c; color: white; border: none; }
        .upd { background: #3498db; color: white; border: none; }
        .add { background: #27ae60; color: white; border: none; }
    </style>
</head>
<body>
    <h1>Student Management System</h1>

    <!-- CREATE -->
    <h2>Add Student</h2>
    <form method="POST" action="{% url 'add' %}">
        {% csrf_token %}
        <input type="text" name="name" placeholder="Name" required>
        <input type="email" name="email" placeholder="Email" required>
        <button type="submit" class="add">Add</button>
    </form>

    <!-- READ -->
    <h2>Student Records</h2>
    <table>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Update</th>
            <th>Delete</th>
        </tr>
        {% for s in students %}
        <tr>
            <td>{{ s.id }}</td>

            <!-- UPDATE -->
            <form method="POST" action="{% url 'update' s.id %}">
                {% csrf_token %}
                <td><input type="text" name="name" value="{{ s.name }}" required></td>
                <td><input type="email" name="email" value="{{ s.email }}" required></td>
                <td><button type="submit" class="upd">Update</button></td>
            </form>

            <!-- DELETE -->
            <td>
                <form method="POST" action="{% url 'delete' s.id %}">
                    {% csrf_token %}
                    <button type="submit" class="del">Delete</button>
                </form>
            </td>
        </tr>
        {% empty %}
        <tr><td colspan="5">No records found</td></tr>
        {% endfor %}
    </table>
</body>
</html>

Step 9: Run the server (terminal)

bash
python manage.py runserver

Open http://127.0.0.1:8000/ in the browser.

OUTPUT

Terminal output after running the server:

Django version 5.x, using settings 'studentproject.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

Browser output at http://127.0.0.1:8000/:

1. Initial page (no records)

Student Management System
Add Student:  [Name] [Email] (Add)

Student Records
| ID | Name | Email | Update | Delete |
|        No records found               |

2. After adding students (Create and Read)

| ID | Name   | Email             | Update   | Delete   |
| 1  | Arun   | arun@gmail.com    | (Update) | (Delete) |
| 2  | Priya  | priya@gmail.com   | (Update) | (Delete) |

3. After updating (the name in row 2 is edited to "Priya K" and Update is clicked)

| 2  | Priya K | priya@gmail.com  | (Update) | (Delete) |

4. After deleting (Delete is clicked on row 1)

| 2  | Priya K | priya@gmail.com  | (Update) | (Delete) |

(Take screenshots of each of these four browser states for your record.)

RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

Notes:

Replace 5.x in the terminal output with the version you actually have (check with python -m django --version).
You can optionally register the model in studentapp/admin.py to also manage records from /admin:
python
from django.contrib import admin
from .models import Student
admin.site.register(Student)
