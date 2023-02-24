# Shared Mental Model

The domain experts, the development team, other stakeholders, and the source code itself all should share the same model(called a shared mental Model).

The code is designed to reflect the shared mental model directly!

The example of Shared Mental Model: https://github.com/Asya-kawai/mail-chat/blob/main/Pictures/shared_mental_model.txt

# Benefits from DDD

* Faster time to market: When shares the same model between developers and the codebase, increases the chances of solving problems quickly.
* High business value: We are more likely to be able to tailor and accurately solve problems, happier customers and less likely to get off track.
* Lean: Clarifies requirements and wastes less time.
* High maintainability: Sharing the same model makes code changes easier and less error prone.

and so on.

# Way of proceeding

The first guideline says to focus on business events rather than data structures.

A typical business process can be thought of as a series of data or document transformations.

It's important to figure out static data(outside triggers, time-based triggers, or observations) as part of the design.  
This is called **Domain Events**.

Domain Events are the starting point for business processes we want to model.

Our rules:
* Domain Events are always written in the past tense.

## How to discover Domains?

A good fit for DDD approach is **Event Storming**.  Group sticky notes
This is a collaborative process for discovering business events and their associated workflows.  
In other words, Event Storming is a workshop(or meeting) to come together a wide variety of people(not just developers and domain experts but all the other stakeholders).

During the workshop, people write down business events on sticky notes and stick them on the wall(Some people use online tools such as [miro](https://miro.com/)).

The example of Event Storming: https://github.com/Asya-kawai/mail-chat/blob/main/Pictures/event_storming.txt

Group the sticky notes after the discussion.

The example of Grouping sticky notes: https://github.com/Asya-kawai/mail-chat/blob/main/Pictures/event_storming_2.txt

Note:  
When converting a paper-based system to a computerized system, it is often not necessary to convert all at once.  
You should start by looking at your system as a whole and converting only the parts that will benefit the most.

## How to get what caused Domain Events to occur?

Use **comamnds** which is written in imperative form:  
Do something for us, Make X happen and so on.

In other words, we want to express domain events using imperative expressions called commands.

When command was "Send an order form to ABC.Inc", then if workflow sent the order, the corresponding Domain Event is "Order form sent".

Events trigger commands that initiate some workflow.
In other words, a command can be called an entry point for sending input data to a workflow perhaps...
Workflow outputs are some events that can trigger other commands.

Overall flow chart: https://github.com/Asya-kawai/mail-chat/blob/main/Pictures/command.txt

## How to map domains and bounded contexts?

We should distinguish between a "Problem space" and a "Solution space".
And they must be treated as different things.

The problem space is mapped to the solution space as a domain model,
and subdomains within the problem space are also mapped to bounded contexts.

Here's the idea of ​​a mapping between domains and bounded contexts.

The example for mapping between domains and bounded contexts: https://github.com/Asya-kawai/mail-chat/blob/main/Pictures/mapped_bounded_context.txt

# Others

* Creating Context Maps:
* Defining a Ubiquitous Language: