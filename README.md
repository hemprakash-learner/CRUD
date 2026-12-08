# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 08/12/2026
## REG NO: 26016351
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
# Student Management System – Django CRUD

## 1. models.py

**File:** `students/models.py`

```python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
```

## 2. forms.py

**File:** `students/forms.py`

```python
from django import forms
from .models import Student

class StudentForm(forms.ModelForm):

    class Meta:
        model = Student
        fields = ['name', 'email']

        widgets = {
            'name': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Enter student name'
            }),
            'email': forms.EmailInput(attrs={
                'class': 'form-control',
                'placeholder': 'Enter email address'
            }),
        }
```

## 3. views.py

**File:** `students/views.py`

```python
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib import messages
from .models import Student
from .forms import StudentForm


def home(request):
    students = Student.objects.all().order_by('id')

    context = {
        'students': students,
        'total_students': students.count()
    }

    return render(request, 'students/home.html', context)


def add(request):
    if request.method == 'POST':
        form = StudentForm(request.POST)

        if form.is_valid():
            form.save()
            messages.success(request, 'Student added successfully!')
            return redirect('home')
    else:
        form = StudentForm()

    return render(request, 'students/student_form.html', {
        'form': form,
        'title': 'Add New Student',
        'button_text': 'Add Student'
    })


def update(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        form = StudentForm(request.POST, instance=student)

        if form.is_valid():
            form.save()
            messages.success(request, 'Student updated successfully!')
            return redirect('home')
    else:
        form = StudentForm(instance=student)

    return render(request, 'students/student_form.html', {
        'form': form,
        'title': 'Update Student',
        'button_text': 'Save Changes'
    })


def delete(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.delete()
        messages.success(request, 'Student deleted successfully!')
        return redirect('home')

    return render(request, 'students/delete.html', {
        'student': student
    })
```

## 4. urls.py

**File:** `students/urls.py`

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]
```

## 5. Project URLs

**File:** `student_project/urls.py`

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
```

## 6. admin.py

**File:** `students/admin.py`

```python
from django.contrib import admin
from .models import Student

admin.site.register(Student)
```

## 7. base.html

**File:** `students/templates/students/base.html`

```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Student Management{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'students/style.css' %}">
</head>
<body>

<nav class="navbar">
    <a href="{% url 'home' %}" class="logo">Student<span>Hub</span></a>

    <div class="nav-links">
        <a href="{% url 'home' %}">Dashboard</a>
        <a href="{% url 'add' %}">Add Student</a>
    </div>
</nav>

<main class="container">

    {% if messages %}
        {% for message in messages %}
            <div class="message">{{ message }}</div>
        {% endfor %}
    {% endif %}

    {% block content %}{% endblock %}

</main>

<footer>
    © 2026 StudentHub | Student Management System
</footer>

</body>
</html>
```

## 8. home.html

**File:** `students/templates/students/home.html`

```html
{% extends 'students/base.html' %}

{% block title %}Dashboard | StudentHub{% endblock %}

{% block content %}

<div class="page-heading">
    <div>
        <h1>Student Dashboard</h1>
        <p>Manage your student records easily.</p>
    </div>

    <a href="{% url 'add' %}" class="btn btn-primary">
        + Add Student
    </a>
</div>

<div class="stats-card">
    <div>
        <p>Total Students</p>
        <h2>{{ total_students }}</h2>
    </div>
    <div class="stats-icon">👨‍🎓</div>
</div>

<div class="table-card">
    <div class="table-heading">
        <h2>Student Records</h2>
        <span>{{ total_students }} Students</span>
    </div>

    <div class="table-wrapper">
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Name</th>
                    <th>Email</th>
                    <th>Actions</th>
                </tr>
            </thead>

            <tbody>
                {% for student in students %}
                <tr>
                    <td>{{ student.id }}</td>
                    <td><strong>{{ student.name }}</strong></td>
                    <td>{{ student.email }}</td>
                    <td>
                        <a href="{% url 'update' student.id %}"
                           class="btn btn-edit">Edit</a>

                        <a href="{% url 'delete' student.id %}"
                           class="btn btn-delete">Delete</a>
                    </td>
                </tr>

                {% empty %}
                <tr>
                    <td colspan="4" class="empty">
                        No students found. Add your first student!
                    </td>
                </tr>
                {% endfor %}
            </tbody>
        </table>
    </div>
</div>

{% endblock %}
```

## 9. student_form.html

**File:** `students/templates/students/student_form.html`

```html
{% extends 'students/base.html' %}

{% block title %}{{ title }} | StudentHub{% endblock %}

{% block content %}

<div class="form-card">

    <h1>{{ title }}</h1>
    <p class="subtitle">Enter the student details below.</p>

    <form method="POST">
        {% csrf_token %}

        {% for field in form %}
            <div class="form-group">
                <label>{{ field.label }}</label>
                {{ field }}

                {% for error in field.errors %}
                    <small class="error">{{ error }}</small>
                {% endfor %}
            </div>
        {% endfor %}

        <div class="form-actions">
            <button type="submit" class="btn btn-primary">
                {{ button_text }}
            </button>

            <a href="{% url 'home' %}" class="btn btn-cancel">
                Cancel
            </a>
        </div>
    </form>

</div>

{% endblock %}
```

## 10. delete.html

**File:** `students/templates/students/delete.html`

```html
{% extends 'students/base.html' %}

{% block title %}Delete Student | StudentHub{% endblock %}

{% block content %}

<div class="form-card delete-card">

    <div class="delete-icon">!</div>

    <h1>Delete Student?</h1>

    <p class="subtitle">
        Are you sure you want to delete
        <strong>{{ student.name }}</strong>?
    </p>

    <form method="POST">
        {% csrf_token %}

        <div class="form-actions">
            <button type="submit" class="btn btn-delete">
                Yes, Delete
            </button>

            <a href="{% url 'home' %}" class="btn btn-cancel">
                Cancel
            </a>
        </div>
    </form>

</div>

{% endblock %}
```

## 11. style.css
```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f5f8fc;
    color: #243247;
}

/* Navigation */

.navbar {
    background: white;
    padding: 18px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid #e5eaf1;
}

.logo {
    font-size: 23px;
    font-weight: bold;
    color: #1e3a5f;
    text-decoration: none;
}

.logo span {
    color: #3478db;
}

.nav-links {
    display: flex;
    gap: 25px;
}

.nav-links a {
    text-decoration: none;
    color: #53647a;
    font-size: 14px;
}

.nav-links a:hover {
    color: #3478db;
}

/* Main container */

.container {
    width: 84%;
    max-width: 1150px;
    margin: 45px auto;
    min-height: 70vh;
}

.page-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 28px;
}

h1 {
    font-size: 27px;
    color: #1e3a5f;
}

.page-heading p,
.subtitle {
    color: #7b8798;
    margin-top: 8px;
    font-size: 14px;
}

/* Buttons */

.btn {
    display: inline-block;
    padding: 10px 15px;
    border: none;
    border-radius: 6px;
    text-decoration: none;
    font-size: 13px;
    cursor: pointer;
    font-weight: 600;
}

.btn-primary {
    background: #3478db;
    color: white;
}

.btn-primary:hover {
    background: #2464bd;
}

.btn-edit {
    background: #e8f1ff;
    color: #2866bb;
    margin-right: 5px;
}

.btn-delete {
    background: #fff0f0;
    color: #d34444;
}

.btn-cancel {
    background: #edf0f4;
    color: #526174;
}

/* Statistics */

.stats-card {
    background: white;
    padding: 24px;
    border-radius: 10px;
    border: 1px solid #e7edf5;
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 270px;
    margin-bottom: 30px;
}

.stats-card p {
    color: #77869a;
    font-size: 14px;
}

.stats-card h2 {
    font-size: 30px;
    color: #3478db;
    margin-top: 10px;
}

.stats-icon {
    font-size: 30px;
}

/* Student table */

.table-card {
    background: white;
    border: 1px solid #e7edf5;
    border-radius: 10px;
    padding: 24px;
}

.table-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

.table-heading h2 {
    font-size: 19px;
    color: #1e3a5f;
}

.table-heading span {
    color: #3478db;
    font-size: 13px;
}

.table-wrapper {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 550px;
}

th {
    background: #f5f8fc;
    color: #64748b;
    text-align: left;
    padding: 15px;
    font-size: 12px;
}

td {
    padding: 16px 15px;
    border-bottom: 1px solid #edf0f5;
    font-size: 14px;
}

tr:hover {
    background: #fafcff;
}

.empty {
    text-align: center;
    color: #8793a3;
    padding: 30px;
}

/* Forms */

.form-card {
    background: white;
    max-width: 550px;
    margin: 35px auto;
    padding: 35px;
    border-radius: 10px;
    border: 1px solid #e7edf5;
}

.form-card h1 {
    font-size: 25px;
}

.form-group {
    margin-top: 23px;
}

.form-group label {
    display: block;
    margin-bottom: 9px;
    font-size: 14px;
    font-weight: 600;
}

.form-control {
    width: 100%;
    padding: 12px;
    border: 1px solid #dce3ed;
    border-radius: 6px;
    font-size: 14px;
    outline: none;
}

.form-control:focus {
    border-color: #3478db;
}

.form-actions {
    display: flex;
    gap: 12px;
    margin-top: 25px;
}

.error {
    color: #d34444;
    display: block;
    margin-top: 6px;
}

/* Delete confirmation */

.delete-card {
    text-align: center;
    margin-top: 70px;
}

.delete-icon {
    width: 45px;
    height: 45px;
    background: #fff0f0;
    color: #d34444;
    border-radius: 50%;
    margin: 0 auto 20px;
    display: grid;
    place-items: center;
    font-size: 25px;
    font-weight: bold;
}

.delete-card .form-actions {
    justify-content: center;
}

/* Messages */

.message {
    background: #e8f5ed;
    color: #267345;
    padding: 13px 18px;
    border-radius: 6px;
    margin-bottom: 20px;
    font-size: 14px;
}

/* Footer */

footer {
    text-align: center;
    padding: 22px;
    color: #8a96a6;
    font-size: 12px;
}

/* Mobile layout */

@media (max-width: 650px) {
    .navbar {
        padding: 17px 5%;
    }

    .container {
        width: 92%;
        margin-top: 30px;
    }

    .page-heading {
        align-items: flex-start;
        gap: 15px;
        flex-direction: column;
    }

    .stats-card {
        width: 100%;
    }

    .form-card {
        padding: 24px;
    }
}
```



## OUTPUT
![alt text](<screenshots/Screenshot 2026-12-08 152422.png>)
![alt text](<screenshots/Screenshot 2026-12-08 152444.png>)
![alt text](<screenshots/Screenshot 2026-12-08 152503.png>)

## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


