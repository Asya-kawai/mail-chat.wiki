# Shared Mental Model

The domain experts, the development team, other stakeholders, and the source code itself all should share the same model(called a shared mental Model).

The code is designed to reflect the shared mental model directly!

https://github.com/Asya-kawai/mail-chat/blob/main/Pictures/shared_mental_model.txt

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

## How to discover the Domain?

A good fit for DDD approach is **Event Storming**.  
This is a collaborative process for discovering business events and their associated workflows.