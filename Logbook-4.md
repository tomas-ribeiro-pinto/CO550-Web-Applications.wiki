# CO550 LogBook 4 (20%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

According to FitzMacken (2022), ASP.NET Scaffolding “is a code generation framework for ASP.NET Web applications”. It is useful to quickly generate and add code to interact with the data models, which reduces development time.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[Razor Pages Movies Project](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/tree/main/RazorPagesMovies)
[MVC Movies Project](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/tree/main/MvcMovie)

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task2_1.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task2_2.png)

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Overposting is used by hackers to set hidden properties to different values. This is because, the model binder is not limited to what fields it uses to create a new instance. To protect from this vulnerability, code is added to only update listed properties (Dykstra et al, 2022).

## Task 4 (20 marks) – Sort and Filter

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[Razor Pages Contoso Project](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/tree/main/ContosoUniversityRazor)

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task4_1.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task4_2.png)


## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task5_1.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task5_2.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task5_3.png)

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task5_4.png)

-	Show that times are no longer visible on the Student listings for “Enrollment date”

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task5_5.png)

-	Show client-side validation working on the Create New Student page

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task5_6.png)

-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task5_7.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%204/Task5_8.png)

## References

FitzMacken, T (2022) ASP.NET Scaffolding in Visual Studio 2013. Available at: https://learn.microsoft.com/en-us/aspnet/visual-studio/overview/2013/aspnet-scaffolding-overview (Accessed: 21st November 2022)

Dykstra, T. et al (2022) Part 2, Razor Pages with EF Core in ASP.NET Core - CRUD. Available at: https://learn.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0 (Accessed: 28th November 2022)
