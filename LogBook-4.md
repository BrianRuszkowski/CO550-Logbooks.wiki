# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

Answer:

It saves a lot of time as it allows you to add code which interacts with the data models. You add scaffolding to your project when you want to quickly add code that interacts with data models. Creating models with the elements you want to place inside of your scaffolding. Additionally then being able to place data annotations to make things required, a character limit and so on. Using scaffolding can reduce the amount of time to develop standard data operations in your project.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT YOUR SCREENSHOT HERE]

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Answer:

Over posting is an attack used on websites which use model-bind to a request. It is used to set values on a server which the developer did not expect to be set. Using the attribute "BindAttribute" which whitelists the properties which should be bound from the incoming request.

## Task 4 (20 marks) – Sort and Filter

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT SCREENSHOTS HERE]

## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model
-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach


[INSERT SCREENSHOTS FOR EACH POINT ABOVE]
