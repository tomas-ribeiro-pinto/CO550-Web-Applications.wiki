# CO550 LogBook 3 (20%)

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 6.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-6.0)     

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

[Razor Pages Movies Project](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/tree/main/RazorPagesMovies)

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task1_1.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task1_2.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task1_3.png)

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 6.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-6.0&tabs=visual-studio)     

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

[MVC Movies Project](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/tree/main/MvcMovie)

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task1_4.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task2_1.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task2_2.png)


## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

[ASP.NET Core 6.0 Razor Pages Contoso Tutorial ](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/intro?view=aspnetcore-6.0&tabs=visual-studio)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[Razor Pages Contoso University Project](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/tree/main/ContosoUniversityRazor)

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task3_1.png)

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

[ASP.NET Core 6.0 MVC Contoso Tutorial](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro?view=aspnetcore-6.0)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[MVC Contoso University Project](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/tree/main/ContosoUniversityMVC)

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task4_1.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task4_2.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task4_3.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO550-Web-Applications/blob/main/Images/Logbook%203/Task4_4.png)

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

One benefit of using the EF approach instead of direct database querying is the fact that developers can write less code, making productivity increase as they do not need to necessarily know or write SQL queries. The framework will translate the C# code into queries to retrieve data from a database, which makes the code easier to maintain and migrate between types of databases.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

Database First approach uses an already existing database to generate data model.
In Model First, Entity Framework generates the data definition language to create the database.
In Code First approach, the programmer relies on code without using the designer in Entity Framework.

## Question 7 (2 mark): 

Which of the approaches are we using in the ASP.NET tutorials?

Model First is the approach used, as we create our model first and let the Entity Framework generate the database.