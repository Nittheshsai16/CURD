# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:3/12/26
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

from django.db import models

# Create your models here.
class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=100)
    price = models.IntegerField()

    def __str__(self):
        return self.title

from django.shortcuts import render

# Create your views here.
from django.shortcuts import render, redirect, get_object_or_404
from .models import Book


def Book_list(request):
    books = Book.objects.all()
    return render(request, 'book_list.html',
                  {'books': books})


def Book_create(request):
    if request.method == 'POST':
        title = request.POST.get('title')
        author = request.POST.get('author')
        price = request.POST.get('price')

        Book.objects.create(
            title=title,
            author=author,
            price=price
        )
        return redirect('book_list')

    return render(request, 'book_form.html')


def Book_update(request, id):
    book = get_object_or_404(Book, id=id)

    if request.method == 'POST':
        book.title = request.POST.get('title')
        book.author = request.POST.get('author')
        book.price = request.POST.get('price')
        book.save()

        return redirect('book_list')

    return render(request, 'book_form.html',
                  {'book': book})


def Book_delete(request, id):
    book = get_object_or_404(Book, id=id)

    if request.method == 'POST':
        book.delete()
        return redirect('book_list')

<!DOCTYPE html>
<html>
<head>
    <title>Book Form</title>
</head>
<body>

    <h1>
        {% if book %}
            Update Book
        {% else %}
            Add Book
        {% endif %}
    </h1>

    <form method="POST">
        {% csrf_token %}

        <label>Title:</label>
        <input type="text" name="title"
               value="{{ book.title|default:'' }}" required>

        <br><br>

        <label>Author:</label>
        <input type="text" name="author"
               value="{{ book.author|default:'' }}" required>

        <br><br>

        <label>Price:</label>
        <input type="number" name="price"
               value="{{ book.price|default:'' }}"
               step="0.01" required>

        <br><br>

        <button type="submit">Save Book</button>
    </form>

    <br>

    <a href="{% url 'book_list' %}">Back to List</a>

</body>
</html>




## OUTPUT
<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/1c0e7acb-4e0f-4692-ae0d-2f3b40e39200" />




## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


