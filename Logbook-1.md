# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
### 1. What is it?
### 2. What is commit, push and pull
### 3. What is clone
### 4. What is branching
### 5. What is a pull request
### 6. What is an Issue

1-Git is a Version Control system that tracks changes in the source code to allow multiple developers to work together.
2-Commit is a snapshot of the source code at a particular time. Push is pushing all local commits into the remote repository. Pull is pulling down code from the remote repository to the local machine.
3-Cloning is to copy and point an existing repository at another location.
4-Branching is used to point changes in code. It allows to work on a feature without making changes directly to the master (main code base) branch.
5-A pull request tells others about changes that were made and pushed to a branch in a repository.
6-An issue is used to track ideas, feedback, tasks, or bugs that need fixing.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

According to imperva (no date), “minification is the process of minimizing code and markup in web pages and script files”. It is used to reduce website loading times and bandwidth usage, which significantly improves website speed and accessibility.

## Question 3 (4 marks) – Explain what Bootstrap is 
#Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a “free, open source front-end development framework for the creation of websites and web apps”. It is designed to “enable responsive development of mobile-first websites” and it provides collections of syntax for template designs. “It makes responsive web design a reality because it makes possible for a web page or app to detect the visitor's screen size and orientation and automatically adapt the display accordingly". It uses a 12 column grid system to adapt content based on screen size (Zola, 2022). 

## Question 4 (2 mark) – User Registration and Login
#Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Identity Framework already exists for user registration and login purposes, which can be used instead of building a new system. In addition, Identity can support external login providers like Google, Facebook…

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

> The question mark after a variable means that parameter can be of nullable type, allowing the passing of a null id.

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

# 1. MVC design pattern and the different roles of Models, Views, and Controllers. 
# 2. Razor syntax, Using C# mixed with html in your Views/Pages?
# 3. The MVVM design pattern used by Razor Pages
# 4. Explain Dependancy Injection

1-MVC is a pattern “used to implement user interfaces, data, and controlling logic. It emphasizes a separation between the software's business logic and display”. The role of model is to define what data the app should contain. View role is to define how the app's data should be displayed. The controller “contains logic that updates the model and/or view in response to input from the users of the app” (MDN, 2022).

2-Razor is a “markup syntax for embedding .NET based code into webpages. The Razor syntax consists of Razor markup, C#, and HTML”. Razor supports and evaluates C# expressions to render them in HTML output transitioning from HTML to C# using the ‘@‘ symbol (Microsoft, 2022).

3-The MVVM (Model,View, ViewModel) “pattern is applied to applications where the presentation and model share the same layer” to update automatically changes to the model (Brind, 2021).

4-“Dependency injection is a programming technique that makes a class independent of its dependencies.” It is used to “to replace dependencies without changing the class that uses them” (Janssen, 2018). 


## References

Brind, M (2021) The Razor Pages PageModel. Available at: https://www.learnrazorpages.com/razor-pages/pagemodel (Accessed: 2nd October 2022)

imperva (no date) Minification. Available at: https://www.imperva.com/learn/performance/minification/ (Accessed: 2nd October 2022)

Janssen, T. (2018) Design Patterns Explained – Dependency Injection with Code Examples. Available at: https://stackify.com/dependency-injection/ (Accessed: 2nd October 2022)


MDN (2022) MVC. Available at: https://developer.mozilla.org/en-US/docs/Glossary/MVC (Accessed: 2nd October 2022)

Microsoft (2022) Razor syntax reference for ASP.NET Core. Available at: https://learn.microsoft.com/en-us/aspnet/core/mvc/views/razor?view=aspnetcore-6.0 (Accessed: 2nd October 2022)

Zola, A (2022) Bootstrap. Available at: https://www.techtarget.com/whatis/definition/bootstrap (Accessed: 2nd October 2022)