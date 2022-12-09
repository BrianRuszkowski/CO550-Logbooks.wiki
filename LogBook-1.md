# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

Answer:

1. Github is a software that keeps track of your work, changes of your recent and past work, keeps your code intact for future reference and allows you to store your code in a safe environment. This is a great tool for all types of programmers as this allows programmers to see what changes have been done or added to their code and it's a useful tool to have a visual idea of what else needs to be done and to keep track of progress. It is very beneficial for any team projects your teammates can see what has been added and they can spot a mistake and you can rest reassured that you have other people's opinion 

2.

Commit: Committing is a process which records any types of additions to the work, changes or updates made to the repository. These can be done from any machine that you are using to update or change your work

Pull: Pulling is a process which you can pull any progress that is done on Github and merges it with your progress in your local repository.

Push: Pushing is a process where you can save any changes that you have done to your local repository and push them to Github so that it updates your progress on that repository. After that is done you can go to Github and see any changes that you have done

3. Cloning creates a local copy of the remote repository. This allows you to make all of the edits locally rather than directly to the source files of the original repo.

4. Branching is when a repository is created with content on GitHub. GitHub creates the repository with a single branch. This first branch is done by default. But is visible to everyone unless made otherwise

5. After initializing a pull request, you'll see a review page that shows a high-level overview of the changes between your branch and the repository's base branch

6. Issues let you track your work on GitHub, where development happens. When you mention an issue in another issue or pull request

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Answer:

Code minification is the process of removing all unnecessary characters from the source code, without it having any impact on functionality of the code. This is useful as it keeps the workspace clean, tidy and less confusing. This is appreciated by all programmers as this will show that you know what you are doing and you can make the code less cramped up

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Answer: 

Bootstrap is a collection of codes that are useful for writing in HTML, C# or Java. Bootstrap is a 12 columns across a page these columns that create a grid system can be used as a singular or as a grouped entity. This can be used to create a fully responsive website

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Answer:

Creating a brand new user sign up and login system would be very time consuming and pointless as there are tones of the same ones on the web and can be downloaded. This would reduce time as there is no point creating it from scratch and wasting time on this whilst you could be doing something more unique.


## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

Answer:

The question mark declaration means nullable type. This allows a data type's value to be set to a special value of null.

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependancy Injection

Answers:

1. MVC Design pattern specifies that an application consist of a data model, presentation information and control the information The pattern requires that each of these be separated into different objects. MVC is more basically a architectural pattern but not for complete applications. MVC mostly relates to the UI / interaction layer of the application. MVC has different roles of models, views and controllers. The model contains pure app data  it does not contain logic how to present data to the user. View presents the model's data to the user the view knows how to access model's data. But does not understand what this data means or what user can do with it. The controller exists between the view and model it listens to the events triggered by the view or something else and from there the Controller executes the appropriate reaction to these events.

2. Razor is a markup syntax that lets you embed server based code into web pages using C#. It is not a programming language it is a server side markup language.

3. Model-View ViewModel (MVVM) is a software design pattern that is structured to separate program logic and user interface controls. MVVM is also known as model-view binder

4. Dependency injection is basically providing the objects that an object needs instead of having it construct them itself. It's a very useful technique for testing, since it allows dependencies to be mocked or stubbed out.