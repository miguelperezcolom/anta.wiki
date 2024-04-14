We will follow domain driven design (DDD) guidelines for developing our system. That will help us to model our business using the same language as our users (less friction) and divide our complex problem in smaller ones that should be easier to manage. We would have done it anyway, but by following DDD guidelines we will be doing it in a recognizable way. 

The tactical side of DDD will also help us to design each of the different components of our model from a technologically agnostic point of view. We will be using aggregates, entities, value objects, domain services, repositories, factories and domain events in our domain layer and we will try to avoid them being contaminated by the technical details. I'm very keen on introducing functional programming in our domain layer and push to the outside layers the necessary side effects (UI and store related stuff).

## Our problem space

Our problem space is the whole information system for a travel agency. Please notice there are several types of travel agencies (wholesalers, retailers, and destination management companies DMCs) and the same company can focus on one of those activities or comprehend all of them in different geographical areas. The complexity of our problem is huge.

## The domains and subdomains

With such a huge problem we need to break it down to more manageable pieces and, as said, we will follow DDD for that. We indeed have several axis which drive our system:

- features
- products
- travel agency type

So, the same functionality (contracts, integrations, bookings, services, ...) is repeated for many products (hotel, transfer, activities, flight, ...). There exist also some areas (mainly supporting domains/subdomains) which are not product dependent: invoicing, payments, user management, content management system (CMS), ...

With such complexity level we will indeed have a hierarchy of domains and subdomains, the main ones being defined by the usual departments inside a travel agency. E.g.:

- contracting (sale and purchase)
- sales / booking / call center
- operations (purchase)
- financial (invoicing, payments)
- management (reports, markups, ...)
- marketing / websites
- information technology (IT)

and, on top of all that, we will even have an additional domain regarding the Saas platform management and another one regarding the federation of companies.

Obviously the organization can be different in every company but, for now, that will be our starting point. 

## Bounded contexts

Each of our domains/subdomains will have one or more bounded contexts. Each bounded context will define its own model. 

In essence, each bounded context will become an independent part of our system which will be deployed as a module inside a modulith or as a micro service.

