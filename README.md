# Operating-Platforms
Operating platforms class through SNHU
Client Summary
The Gaming Room was a game development company that sought to expand their existing Android game, Draw It or Lose It, into a web-based, multi-platform application. They needed a distributed software system capable of supporting multiple teams and players per game instance, enforcing unique naming across games and teams, and ensuring only one active game instance existed in memory at any time. The design had to account for cross-platform compatibility across Windows, Mac, Linux, and mobile environments.

What I Did Well
The domain model and UML class diagram were the strongest parts of the documentation. Mapping the relationships between the Game, Team, and Player entities clearly and grounding those relationships in the actual constraints the client described made the design coherent and traceable. The recommendations section was also well-reasoned, particularly the justification for a Linux-based server environment given its cost efficiency, stability, and compatibility with open-source tooling.

How the Design Document Helped During Development
Working through the design document before writing code forced early decisions about structure that would have otherwise been made ad hoc mid-implementation. Defining the singleton pattern for GameService in the document, for example, made it straightforward to implement because the logic was already reasoned out. The document acted as a reference point that reduced ambiguity and kept the codebase aligned with the original requirements rather than drifting as implementation progressed.

What I Would Revise
The evaluation section comparing operating platforms could be more technically specific. The comparisons between Windows, Mac, and Linux were accurate at a high level but relied too heavily on general characteristics rather than concrete trade-offs relevant to a game server context, such as thread scheduling differences, containerization support, or how each OS handles socket connections under load. Tightening that section with more targeted technical detail would strengthen the overall recommendation.

Interpreting and Implementing User Needs
The client's core needs, including unique identifiers, a single game instance, and scalability across platforms, were translated directly into design pattern choices. The singleton pattern addressed the single-instance requirement, and the iterator pattern supported traversal of teams and players without exposing internal collection structures. Considering user needs matters because software that is technically functional but misaligned with what users actually require creates friction, demands costly rework, and erodes trust. Getting requirements right at the design stage is cheaper than correcting them after implementation.

Design Approach and Future Strategies
The process started with requirements analysis, identifying constraints, entities, and behaviors before writing any code. UML diagrams were used to externalize the structure and catch relationship issues early. In the future, applying the same pattern of requirements-first design paired with iterative prototyping would be valuable, especially for larger systems. Using design patterns as a deliberate toolkit rather than reaching for them after problems emerge, and validating design decisions against concrete use cases before committing to implementation, are strategies worth carrying forward into more complex projects.
