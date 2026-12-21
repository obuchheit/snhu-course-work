# snhu-course-work
Repo for my snhu work

## CS 230: Operating Platforms – Draw It or Lose It

[Software Design Document](CS-230/CS%20230%20Project%20Software%20Design%20Document%20v1.3%20-%20Buchheit.docx)

### Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?

The client was The Gaming Room, a company with an Android-only game called Draw It or Lose It. It's similar to Win, Lose or Draw: teams try to guess a puzzle from stock drawings that render over the course of each one-minute round, and if they don't get it, the other teams get one 15-second guess each. The Gaming Room wanted a web-based version that could run on many platforms. The technical requirements were that a game can have one or more teams, each team can have multiple players, game and team names have to be unique, and only one instance of the game service can exist in memory. I wrote the software design document for that system and built a small Java prototype of the core game engine.

### What did you do particularly well in developing this documentation?

I think I did well at explaining technical decisions in a way the client could actually use. Each design constraint says what it means for development, and the Evaluation table compares Mac, Linux, Windows, and mobile platforms with real licensing costs instead of general statements. I also tied the recommendations back to problems found earlier in the document. For example, the design constraints pointed out that the singleton GameService would be a problem across multiple servers, and the distributed systems recommendation addresses it by sharing game state and getting ids from the database.

### What about the process of working through a design document did you find helpful when developing the code?

Writing out the requirements and constraints first made the code a lot easier to write. I already knew GameService had to be a singleton, that names had to be checked before anything new was created (the iterator pattern), and that several players could hit the server at the same time, so I used synchronized methods from the start. The UML diagram also showed that Game, Team, and Player all needed an id and a name, which is why they inherit from Entity instead of repeating that code.

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise the System Architecture View. It was not required, so it still just has the template note, but the Recommendations section describes a full architecture with browsers, a load balancer, multiple Linux servers, a shared in-memory store, a database, and cloud image storage with a CDN. I would add a diagram showing how those pieces connect and where the data is stored, since that would make the recommendations much easier to follow. I would also update the licensing prices in the Evaluation table, since those change over time.

### How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

I looked at what players would actually experience. They need to play on whatever device they have, so I designed for a responsive browser interface instead of separate native apps. They need rounds to be fair, so the server keeps the official clock and timestamps guesses, and drawings are preloaded so a slow connection doesn't hide a clue. They also need to know if a team name is taken, which is why names are checked before anything is created. The client's needs mattered too, like keeping costs down, which is part of why I recommended Linux. Considering user needs is important because software can work correctly and still fail if people find it unfair, slow, or unavailable on their device, and it's much cheaper to catch those problems in the design than after the code is written.

### How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

I started with the requirements, then worked out the design constraints and what each one meant for development, then modeled the classes with UML and applied object-oriented principles and design patterns. After that I evaluated the platforms and made recommendations based on everything before it. I also revised as I went, like correcting the polymorphism example to use method overriding instead of overloading and keeping the Executive Summary consistent with the Requirements. In the future I would write user stories or use cases earlier, add sequence and architecture diagrams to show how components interact, compare options in tables that include cost, build a small prototype early to test risky parts like real-time updates, and check in with the client at each stage so the design stays aligned with what they need.
