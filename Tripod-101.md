Once you know how Tripod got it's name and how I understand the ideas of dependency & control inversion, the basic structure of the Tripod solution should be a bit more obvious. A Tripod solution is composed of three primary projects:

1. **The Application project** (MVC, WebAPI, Console Application, etc.)<br />
   The purpose of this project is to pass messages back and forth between the user and the domain. It should be kept thin, and should delegate all business code to the domain layer. The responsibilities of this project fall into the communication category, such as dealing with HTTP semantics, accepting user inputs, and returning responses to a user interface. 
   <br />
   <br />
2. **The Services project**<br />
   The purpose of this project is to house the inversion of control container, implementations of interfaces which are defined in the domain, and boilerplate code for wiring them up. This wiring is more formally known as Root Composition, but you may also hear it referred to as "bootstrapping" code. I often refer to code that exists here as "boring" code. It simply provides infrastructure and low-level services.
   <br />
   <br />
3. **The Domain project**<br />
   The purpose of this project is the home of Tripod's interfaces (API) along with all business-related code. This encompasses storage entities, representational views, input validation, commands, queries, events -- anything and everything that crunches business knowledge into code. I often refer to this as "interesting" code. This is the very core of your solution, and tries to take the least number of external dependencies possible to complete its job.

Whenever you write a code artifact in a Tripod solution, it should be obvious which project it belongs in. If it seems like it has responsibilities that span more than one project, go back to the drawing table. Think more critically about the roles it will play, and decompose it into application messaging, business knowledge, and low-level services. Often the solution for me is the introduction of one or more interfaces into the domain along with a new implementation in the services project.

##Command Query Responsibility Segregation (CQRS)

I would be fronting if I claimed to have invented everything in Tripod. In reality, it's just a couple of small original ideas sprinkled over a rehash of things I've learned from others. Two articles in particular have changed the way I think about project architecture ever since reading them (just as the articles claimed they would). They were written by the top geek Steven Van Deursen, the guru behind SimpleInjector. You may need to read them a couple of times, but they present rather brilliant ideas. When I first tried them out, it was like swallowing the red pill.

[Meanwhile... on the command side of my architecture](https://www.cuttingedge.it/blogs/steven/pivot/entry.php?id=91)
<br />
[Meanwhile... on the query side of my architecture](https://www.cuttingedge.it/blogs/steven/pivot/entry.php?id=92)

Now I am by no means an expert on command query segregation. Really, all I know is what I use in Tripod. There may very well be other more elaborate code expressions of CQRS that would take issue with Tripod claiming it has anything to do with the term. Regardless, the way Tripod uses CQRS is quite simple and extremely powerful. I think it even has a primal quality to it because, when you boil it down, its just a different way to write an encapsulated method.

Have you ever thought about what the difference is between a method that is void and a method that returns a value?