Antonia is an open source project which aims to, at some point, provide an sopen source Saas platform which covers the whole operation of any travel agency.

## Background

I have built several booking engines and information systems for travel agencies during my career. Even though I think I have had the chance to help building great things I think I can still bring it one step further. Also I'd like to bring in new tech stacks and architectural approaches.

## Scope

I plan to cover the whole operation of any travel agency (retailer, wholesaler and DMC) from product load to the B2C website, including financials, ...

That means, in terms of features:

- product load
- purchases
- service management
- booking management
- ingestion of bookings
- high performance booking api 
- b2b and b2c websites (including CMS functionalities)
- invoicing
- payments
- user management
- ...

And, in terms of product:

- hotel
- transfer
- car rental
- flights
- excursions
- tickets
- circuits
- packages
- generic services

Also, extension points for adding integrations with third parties, workflow engines, ... so you can easily extend the system by adding custom adapters, webhooks, .... A real open system.

A SaaS platform should be built at some point.

## Tech

It will be a real polyglot, distributed, scalable and top performant system where DDD will extensively be used.

Java, Go and C# will be used in the backend, and web components in the frontend. A BPMN engine will be a central component for defining dynamic flows and AI/ML will be used as an option where it makes sense (e.g. for planning transfers, dynamically calculating the best markup according to occupation and sales, ...).

As expected it will produce docker images which will be deployed to Kubernetes clusters. Observability as usual.

ATDD as a rule during development, CI/CD, static code analysis, e2e tests with playwright, ... the whole stuff you expect in a top enterprise grade project.

I will take the chance for playing with some ideas: generate code for price calculation, prices in terms of business rules, functional design, ...

[Mateu](https://github.com/miguelperezcolom/mateu ) will be used for building the UIs.

## Conclusion

This project is about dumping all the business and tech knowledge I have accumulated during so many years to an open source project, so it can be useful for any one. Also for developing some ideas I was not able to implement in previous projects.

Kind of taking the chance to rewrite from scratch what I have built for so many years, with the perspective of time and knowing what worked and what not.