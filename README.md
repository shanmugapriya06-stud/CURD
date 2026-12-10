# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 23/10/26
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
1. student_app/models.pypythonfrom django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    roll_no = models.CharField(max_length=20, unique=True)
    department = models.CharField(max_length=50)
    email = models.EmailField()
    phone = models.CharField(max_length=15)

    def __str__(self):
        return self.name2. student_app/forms.pypythonfrom django import forms
from .models import Student

class StudentForm(forms.ModelForm):
    class Meta:
        model = Student
        fields = ['name', 'roll_no', 'department', 'email', 'phone']3. student_app/views.pypythonfrom django.shortcuts import render, redirect, get_object_or_404
from .models import Student
from .forms import StudentForm

def student_list(request):
    students = Student.objects.all()
    return render(request, 'student_app/student_list.html', {'students': students})

def student_create(request):
    if request.method == 'POST':
        form = StudentForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('student_list')
    else:
        form = StudentForm()
    return render(request, 'student_app/student_form.html', {'form': form, 'title': 'Add Student'})

def student_update(request, pk):
    student = get_object_or_404(Student, pk=pk)
    if request.method == 'POST':
        form = StudentForm(request.POST, instance=student)
        if form.is_valid():
            form.save()
            return redirect('student_list')
    else:
        form = StudentForm(instance=student)
    return render(request, 'student_app/student_form.html', {'form': form, 'title': 'Update Student'})

def student_delete(request, pk):
    student = get_object_or_404(Student, pk=pk)
    if request.method == 'POST':
        student.delete()
        return redirect('student_list')
    return render(request, 'student_app/student_confirm_delete.html', {'student': student})4. student_app/urls.pypythonfrom django.urls import path
from . import views

urlpatterns = [
    path('', views.student_list, name='student_list'),
    path('create/', views.student_create, name='student_create'),
    path('update/<int:pk>/', views.student_update, name='student_update'),
    path('delete/<int:pk>/', views.student_delete, name='student_delete'),
]5. student_project/urls.pypythonfrom django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('student_app.urls')),
]6. student_app/templates/student_app/student_list.htmlhtml<h1>Student Records</h1>
<a href="{% url 'student_create' %}">Add Student</a>
<br><br>
<table border="1">
<tr><th>Name</th><th>Roll No</th><th>Dept</th><th>Email</th><th>Phone</th><th>Actions</th></tr>
{% for s in students %}
<tr>
<td>{{ s.name }}</td><td>{{ s.roll_no }}</td><td>{{ s.department }}</td><td>{{ s.email }}</td><td>{{ s.phone }}</td>
<td><a href="{% url 'student_update' s.pk %}">Edit</a> | <a href="{% url 'student_delete' s.pk %}">Delete</a></td>
</tr>
{% endfor %}
</table>7. student_app/templates/student_app/student_form.htmlhtml<h1>{{ title }}</h1>
<form method="post">{% csrf_token %}{{ form.as_p }}<button type="submit">Save</button></form>
<a href="{% url 'student_list' %}">Back</a>8. student_app/templates/student_app/student_confirm_delete.htmlhtml<h1>Are you sure you want to delete {{ student.name }}?</h1>
<form method="post">{% csrf_token %}<button type="submit">Yes, Delete</button></form>
<a href="{% url 'student_list' %}">Cancel</a>


## OUTPUT
<img width="1917" height="685" alt="Screenshot 2026-12-10 230302" src="https://github.com/user-attachments/assets/60b4513e-d29c-4336-96d3-4a0b9efa8055" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


