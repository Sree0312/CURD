# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:27/11/2026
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
```
models.py
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name

views.py
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student
def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})



def add(request):
    if request.method == 'POST':
        name = request.POST.get('name')
        email = request.POST.get('email')
        Student.objects.create(name=name, email=email)
        return redirect('home')
    return redirect('home')



def update(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.name = request.POST.get('name')
        student.email = request.POST.get('email')
        student.save()
        return redirect('home')

    return render(request, 'update.html', {'student': student})



def delete(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.delete()
    return redirect('home')
```

## OUTPUT
<img width="1711" height="911" alt="image" src="https://github.com/user-attachments/assets/3d6e36c1-1e4f-46a9-ab4b-c0d5108050aa" />

<img width="1813" height="912" alt="image" src="https://github.com/user-attachments/assets/0142eac7-faba-4750-bfaf-c73a15e2b388" />

## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


