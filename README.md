# CS-255 Portfolio: System Analysis and Design

This repository contains the business requirements document from Project One and the system design document from Project Two for the DriverPass system. These artifacts demonstrate my ability to gather and document client requirements, create UML diagrams using proper notation, and design a system that addresses a client's stated needs.

---

## Reflection

### Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

The DriverPass project was for a client named Liam who owns a company that helps students prepare for their driving license exams. He wanted a web-based system where students could create accounts, purchase subscription packages, take online practice exams, and schedule in-person driving lessons with instructors. The system also needed administrative tools for managing users and appointments, an IT officer role for handling security and updating practice exam content from the DMV, and instructor access for viewing scheduled lessons. The goal was to fill a gap that Liam identified in the market where existing driving test preparation options were not giving students enough hands-on practice and up-to-date study materials.

### What did you do particularly well?

I think the area where I did particularly well was translating the interview requirements into a clear set of UML diagrams that covered the system from multiple angles. The class diagram captured the data relationships between users, appointments, exams, packages, and payments in a way that a developer could use as a starting point for building the database and back-end logic. The activity diagrams walked through the two most important user workflows step by step, including error handling paths for things like unavailable time slots and failed payments, which showed that I was thinking beyond just the happy path.

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

If I could revise one part of my work, I would go back and add more detail to the technical requirements section of the system design document. I covered the general categories of hardware, software, and infrastructure, but I could have been more specific about things like expected user load, response time targets, database sizing estimates, and backup recovery time objectives. Those kinds of concrete numbers make the technical requirements more actionable for the team that would actually set up the infrastructure.

### How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?

I interpreted the user's needs by working directly from the interview transcript and making sure every feature Liam described was represented somewhere in the design. When he talked about students needing to schedule lessons, that became a use case, an activity diagram, a sequence diagram, and a set of related classes. When he mentioned wanting the IT officer to update DMV content, that became its own use case with a clear actor association. Considering user needs is important because the system only has value if it solves the problems the client actually has. A technically impressive system that does not match what the users need is a failed project regardless of how well it was built.

### How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

My approach to designing software starts with understanding the problem before jumping into solutions. For this project, that meant reading through the interview transcript multiple times and pulling out every requirement before drawing a single diagram. From there I moved from high-level views down to detailed ones, starting with the use case diagram to map out who does what, then activity and sequence diagrams to define how specific processes work, and finally the class diagram to define the data structures underneath everything. In the future, I plan to continue using this top-down approach and would also like to incorporate more prototyping earlier in the process. Building a simple wireframe or mockup of the user interface alongside the UML diagrams would help catch usability issues before development starts and give the client something more tangible to react to during review sessions.
