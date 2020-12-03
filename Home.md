Questions - Cesc answers:
Code quality
What is the maximum number of parameters in method declaration? Please explain why.

There’s actually no limit for that, well, you might hit hardware limits of memory maybe, but hopefully that will never be the case. Passing so many parameters to a function is big code smell, but if there is no way of avoiding it (would it be as simple as passing just an array instead of endless parameters) a more readable way for that would be setting the signature of the function as empty (function a() ) and use func_get_args() to get all the parameters that have been passed when calling the function. In any case, those polymorphic functions will give strong headaches of maintainability.

Should classes have a limit for the number of lines? If yes, please explain why. 

Well, I don’t think it’s a good idea to impose a forced limit of lines of code in a class. But having said that, files should be readable, and if a class becomes huge, that’s also a code smell, probably it can be refactored into smaller pieces, or if it can’t the use of traits might make the readability of the code easier.

SOLID
What is wrong with this class?


I don’t think it’s a good idea to have a function to create a query where condition in the same object that apparently connects to the DB. It does not respect the single responsibility principle. Even the method to query might be better in a different object and leave this class with the sole responsibility to connect to the DB. 

What is the name of the following pattern? 
Could you define the open-closed principle with this pattern?

That’s the inheritance pattern between the children “Hybrid” and “Diesel” that inherit from the class “Engine” (and, also a composition relationship where a “Car” has an “Engine”).
Having this inheritance allows the object Engine to be extended, for example having a third child called “electric” with its own implementation of start(). So the class Engine is open to extension and closed to modification, since the logic needed for the new “start” of the electric engine won’t have to be added inside the start method of the Engine, therefore closing this class for modification.

How does a DI container help us to use the "Dependency Inversion principle"?
By following the Dependency Injection principle we are making all of our classes to have dependency on interfaces, those interfaces might have many concrete classes that implement them. Dependency Injection containers allow us to easily set which implementations of the interface pass to our classes that depend on those interfaces. It makes it very easy to constantly code our classes to be dependent on just the interface and then using the container we will set the concrete implementation to use.

REST
What is the STATE in REST?

It is the current data/information of the resource that has been transferred to the client (well just a “representation” of this STATE has been transferred to the client, and that is what REST is about).

When can we use PUT for resource creation?
When the resource doesn’t previously exist, if not, PUT operation should just update the existing resource but will not create it. (for me, that the same operation can do two things might become confusing, and I’d prefer to make the PUT to just update an existing resource and throw a resource not found if it were not found, even though it’s not the exact theory).


Security
What is the difference between JWT and OAuth? When is it better to use the first one? When is it better to use the second one?
Well they are kind of different things, JWT is just a token that allows you to authenticate, an OAuth is a protocol (set of steps) that can make use of JWT as their access/refresh tokens. Using JWT the server can make sure that whoever is doing the request with that JWT, that JWT has been issued by the server and that the information has not been modified (since it has been cryptographically signed). So if the information inside states that the username is “mr.X” then it is safe to assume that that is true, so the server can respond with sensitive data that mrX has access to. 
OAuth is a protocol where the client needs to ask for an access token (that can be a JWT) prior to any request to a protected service. Since those tokens have an expiration time, the OAuth protocol also makes use of a refresh token (issued with the first accessToken at the “authentication” step). This way the user doesn’t need to keep authenticating himself every time the access token expires.
For simple systems the use of just JWT without having to implement the whole OAuth protocol, (you will still need to give the JWT to the client and that could be already implementing a part of OAuth actually) might be preferred. If the use has to be something more “normal” with a feeling of sessions and so on, JWT alone can’t solve that so it will have to be some implementation of OAuth.

Data Sources
Which Data Source Architectural Patterns do you prefer to use and why?
I prefer to use the Data Mapper pattern. I normally work with relational SQL DBs that translate my domain to the DB tables (don’t you?) and since there are already implementations of this pattern such as Doctrine,  I don’t have to code this myself, they have been there for a long time and are maintained, updated, documented by a big company and a huge community of many coders (which obviously will do things better comparing to just one person such as myself)
Doctrine does a very good job of translating your domain to the database and can customize quite nicely your DB. You will rarely need to tweak it by hand (if you stick with reasonable volumes of data). Once I tried to not use an already existing Data Mapper and even though you have the full power of customization the overwork it creates it is not really worth it.
For testing I like to use “service stubs”, since you can’t use a data mapper , Mocking becomes very cumbersome eventually, and if you have the classes and value objects very well defined,  having the stubs will come in handy. The downside is coding all of those stubs the first time, but once you have them, adding news tests for the new stuff is way faster.



Software architecture
Which architectural patterns do you usually use? 
That depends highly on what you understand by “architectural pattern”. I use microservices architecture and event-based pattern to communicate between them (via broker pattern, that is AWS’ SNS). The microservices themselves are done with an hexagonal architecture and domain driven design. Dependency injection is quite common in this. Sometimes I use the Command pattern (encapsulating in a single DTO the client info for processing) but with simple services I skip it. I also make use often of the builder pattern. For the modelling of the domain I use whatever pattern feels most appropriate (normally after a team meeting and some discussion). For instance, the inheritance pattern appears from time to time. To speed the responses I use sometimes the embedded distributed cache with Redis, sometimes paired with the decorator pattern. Pretty much everything I do follows a pattern or another.

Domain Driven Design 
How would you implement bounded context to your application? 
Under the domain directory of my application. I hope you are speaking about the whole model inside the bounded context, am I right? I am afraid I’m quite confused by this question. The bounded context are the limits of the application, and the application implements everything related *inside* the bounded context (that’s why it is called “bounded” from the boundary with the other parts of the domain that the application in hand does not touch). So by “implementing” the bounded context do you mean  implementing the boundaries? They will be implicitly defined in the domain of the application in hand.

Soft skills
How do you understand acceptance criteria?

Acceptance criteria are the minimum requisites to consider a task done. Pretty much should be the guide to do the tests. 

After code review, you received 20 comments regarding your code. What would you do if you disagree with half of them?
Won’t you fire me after adding 20 comments on my code? Just kidding. I would grab my keyboard and start banging the monitor with it. Sorry, it’s hard not to joke. You are speaking with one of the 20% of the engineers that doesn’t assume that codes better than their colleagues (result of a stack overflow survey, where the 80% who answered claimed that their coding skills were better than those of their colleagues). I am constantly doubting and I easily assume that I’m wrong. It is very rare that I “disagree” with anything. So if I were to check and comment after comment I see that I “disagree” I would think that clearly I didn’t understand something or that I am missing some critical piece so I would probably ask for a fast meeting so whoever could explain me the why behind it all.
I am also highly adaptable and I have no problem adapting to ways that I might not understand or agree with. For example I highly doubt that asking for soft skills is of any use (or many of the super theoric questions here), but surely you have your reasons, it might have worked well for you in the past  and maybe it does indeed really work well as a first filter.

Code
Could you please provide us the best example of a project designed and implemented by you? (It should be on a public git repository)
I am a 1xEngineer (https://1x.engineer/ ), all of my work belongs to my employers and in my free time I don’t code (except recently where I started doing my own computer games, but not yet finished).
So the only project I can show that are OK-ish are the solutions of the assignments I’ve been given in each company, for example: 
https://github.com/FrancescJR/zinio
https://github.com/FrancescJR/signaturit


Constructive comments are very welcome!
