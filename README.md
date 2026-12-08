# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:4/12/26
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
...
models.py

from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=100)
    price = models.IntegerField()

  def _str_(self):
        return self.title
views.py


from django.shortcuts import render, redirect, get_object_or_404
from .models import Book

def Book_list(request):
    books = Book.objects.all()
    return render(request, 'book_list.html', {'books': books})

def Book_create(request):
    if request.method == 'POST':
        Book.objects.create(
            title=request.POST.get('title'),
            author=request.POST.get('author'),
            price=request.POST.get('price')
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

    return render(request, 'book_form.html', {'book': book})

def Book_delete(request, id):
    book = get_object_or_404(Book, id=id)

    if request.method == 'POST':
        book.delete()

    return redirect('book_list')
book.html

<!DOCTYPE html>
<html>
<head>
    <title>Book Management System</title>
</head>
<body>

    <h1 align="center">BOOK MANAGEMENT SYSTEM</h1>

    <h2>Add Book</h2>

    <form>
        Title:
        <input type="text" id="title" required>
        <br><br>

        Author:
        <input type="text" id="author" required>
        <br><br>

        Price:
        <input type="number" id="price" required>
        <br><br>

        <button type="button" onclick="addBook()">Add Book</button>
    </form>

    <h2>Book Details</h2>

    <table border="1" cellpadding="10" id="bookTable">
        <tr>
            <th>Title</th>
            <th>Author</th>
            <th>Price</th>
            <th>Action</th>
        </tr>
    </table>

    <script>
        function addBook() {
            var title = document.getElementById("title").value;
            var author = document.getElementById("author").value;
            var price = document.getElementById("price").value;

            if (title == "" || author == "" || price == "") {
                alert("Please fill all details");
                return;
            }

            var table = document.getElementById("bookTable");
            var row = table.insertRow();

            row.insertCell(0).innerHTML = title;
            row.insertCell(1).innerHTML = author;
            row.insertCell(2).innerHTML = price;

            row.insertCell(3).innerHTML =
                '<button onclick="editBook(this)">Edit</button> ' +
                '<button onclick="deleteBook(this)">Delete</button>';

            document.getElementById("title").value = "";
            document.getElementById("author").value = "";
            document.getElementById("price").value = "";
        }

        function deleteBook(btn) {
            btn.parentElement.parentElement.remove();
        }

        function editBook(btn) {
            var row = btn.parentElement.parentElement;

            document.getElementById("title").value = row.cells[0].innerHTML;
            document.getElementById("author").value = row.cells[1].innerHTML;
            document.getElementById("price").value = row.cells[2].innerHTML;

            row.remove();
        }
    </script>

</body>
</html>

...



## OUTPUT

<img width="1100" height="650" alt="image" src="https://github.com/user-attachments/assets/7f1c7574-f2c7-4e0a-be61-9af3a8f4858e" />
<img width="1100" height="650" alt="image" src="https://github.com/user-attachments/assets/9877ca88-69e5-4d54-9933-ddfb513cafdb" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


