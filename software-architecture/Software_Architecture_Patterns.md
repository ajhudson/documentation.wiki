# Software Architecture Patterns

**Software Architecture Patterns**

Design Patterns v Architecture Patterns

Design patterns are concerned with how classes are structured within a small boundary.

Architecture patterns are concerned with a more significant portion of an application and can involve many components.

Known patterns are advantageous because they are tried and tested and have a record of success. The code is also more recognisable to other developers who can then understand the code better.

**Application Landscape Patterns**

- Monolith
    - Single executable deployed as a whole
    - Adv: Simple to implement and easy to test and deploy
    - Dis: Tight coupling 
    - Dis: Complex code

- N\-Tier
    - Multiple Tiers \(e.g. Presentation, Business Logic, Data tier\)
    - Technical boundarie, not functional
    - Data flows through tiers without skipping around any
    - Adv: Sometimes you only need to modify one tier
    - Adv: Sometimes you can scale one of the tiers
    - Dis: Many changes cause ripples \(need to change presentation, BL, and data\)

- Service Orientated
    - Multiple services where each service represents a business activity
    - Usually involves a service bus which acts as a message broker between other services
    - Adv: Services are loosely coupled
    - Adv: Scalable
    - Adv: Business functions are not duplicated
    - Dis:  Teams which may be responsible for one service need to communicate with each other
    - Dis: increased effort with time and money \(setting up the service bus\)

- Microservices
    - An advancement of SOA, but there is no service bus
    - Application split into multiple services which represents a business activity
    - Services communicate with each other via HTTP or PubSub
    - To make deployment easier, services are run in container such as Docker
    - Adv: Loosely coupled and easily scalable and higher reliability
    - Adv: Fault tolerant if one service becomes unavailable
    - Dis: Context boundaries not always clear cut
    - Dis: Services themselves are simple but the overall solution over how they communicate with each other can become complex

- Serverless
    - Backend as a service
        - Still have a single application but you will have third party services for external resources for things like authentication \(0Auth\), logging \(Sentry\) or database \(Azure Cosmos\)
    - Function as a service
        - Such as Lambda functions in AWS and integrate with many other services
    - Adv: Scale easily
    - Adv: Cost effective as you only pay for compute time, without have to pay for server maintenance.
    - Dis: you may encounter are that is hard to switch from AWS to Azure and vice versa
    - Dis: Cloud platform may stop supporting a framework
    - Dis: State won’t be maintained across instances \(can this be resolved with Redis?\)
    - Dis: Functions suffer from cold start as it needs to spin up an instance
- Peer\-to\-Peer
    - No central server \(e.g. Bitcoin\)
    - No constant connection
    - Need to discover dynamically \(might not have fixed URL’s for example\)
    - Adv: Used for sharing resources such as memory or processing power
    - Adv: Scaling is easy, just add more machines to the network
    - Dis: Security risk increased and viruses can spread more easily
    - Dis: Not easy to code

---

**Application Structure Patterns**

- Layered
    - A layer can call code below it, but not the one above it
    - Presentation, Application, Business, Persistance, Data \(more layers such as caching\)
    - Adv: Easy to organise
    - Dis: Lead to monolithic
    - Need to write lots of code to pass data from one layer to another which isn't adding a lot of value
    - Hard to separate because the application is layered by technical boundaries, and not by business functions

- Microkernel \(AKA Plugin Pattern\)
    - There is a "Core API" with plugins
    - Task schedulers, Work flows, Data processing
    - Example is Chrome browser extensions
    - Adv: Flexibility
    - Adv: Clean separation
    - Adv: Add and remove extensions at runtime
    - Dis: Core API might not fit future plugins
    - Dis: Not clear what goes in the core or in the plugin extension
    - Example: The core is a "processor" and the plug ins might be "reports".
    - The processor will find DLL's and load classes via reflection to find implementations of an interface \(e.g. IPlugin\)

- CQRS \(Command Query Responsibility Segregation\)
    - Two models \(read/query and write/command\)
    - Adv: Instead of an entity that is used for all CRUD operations, then CQRS will allow for simpler queries rather than complex data mapping to DTO's which may have different shapes
    - Adv: Faster and more scalable queries
    - Dis: Not a good fit for simple applications with minimal business logic

- Event Sourcing
    - Events are stored in the database, not the lost state of objects
    - They are things that happened in the past
    - If you want to know the current state is of an entity, you apply all previous event to a new object \(known as Rehydration or Event Replay\)
    - Adv: Great for logging, as you have a trace of events
    - Adv: Audit trail can be built and can show who or what triggered them
    - Adv: Bug can be diagnosed by replaying event. If the bug leads to wrong state, we can simply fix the bug in the event handler and replay the event. No manual fixing the data.
    - Dis: If events make updates to external systems, then replaying events can lead to problems in those external systems \(need to know how to differentiate between new or replayed events\)
    - Dis: If you modify a property of an event, old events will still have their data recorded in the old form
    - Dis: A large amount of events can mean it is slow to replay. Snapshots can alleviate this by not needing to start at the first event.

---

**UI Patterns**

- MVC
    - Model = represents data
    - Controller = responsible for populating the model
    - View = responsible for presenting the data of the model
    - Adv: Separation of concerns so logic is not mixed up in one place
    - Adv: Parallel development \(one dev on the view, the other on the controller\)
    - Dis: Controllers can become bloated

- MVP
    - Model  = represent data
    - View = responsible for presenting the data of the model
    - Presenter  = manipulates the model
    - The user interacts with the view, and the presenter receives requests to manipulate the model which is returned to the presenter and then back to the view
    - There are 2 variations:
        - Passive view: view has no logic and rendering logic is in the presenter \(easier to test but more code\)
        - Supervising controller: view does have logic on rendering, and model is passed to the presenter \(which is left to handle more complex stuff\)
    - Adv: Suitable for desktop apps
    - Adv: Separation of concerns
    - Adv: Testable
    - Dis: Presenters can become bloated
    - Dis: Desktop applications are out of fashion

- MVVM
    - Model = stores data and related logic
    - ViewModel = Logic such as functions and/or events to manage the data
    - View = Presentation  in the form of HTML, CSS etc
    - This is two way data\-binding process. Used in WPF, Xamarin and Knockout JS
    - Adv: Separation of concerns and testable
    - Dis: Overkill for simple apps
    - Dis: Harder to debug

- Differences between the two

|                           |MVC       |MVP                                           |MVVM    |
|---------------------------|----------|----------------------------------------------|--------|
|User interaction handled by|Controller|View                                          |View    |
|Code in UI \(Code behind\) |Minimal   |Yes                                           |Minimal |
|View aware of model        |Yes       |No \(Passive\)
Yes \(Supervising controller\)  |No      |
|Data binding               |Basic     |No \(Passive\)
Basic \(Supervising controller\)|Advanced|

UI patterns are all about decoupling the view and model, and to ensure they are testable.
