There are some principles which will drive our solution:

- DDD all along the project
- convention over configuration
- async over sync
- decouple our business code from our deployment strategy
- do not write business code for what belongs to infra (e.g. retries, ...)
- infrastructure as code
- ...

## Architectures

We will be using different architectures along our project (remember: different architectures can make sense in different parts of our solution). We will try to follow one or another known architecture here and there so that anyone can easily recognize things but we must always have a clear idea: our mission is not the architecture but implementing the best solution for our customers. 

It does not make sense to introduce unnecessary layers or boilerplate just because we want to say that we are implementing this or other architecture, but the architecture used must be driven by our requisites and the complexity level of the solution. Also, please notice that we can always refactor. The optimal solution today will perhaps not be the best option tomorrow. We do not want to spend all of our time refactoring but, however, we understand it's part of our life.

## Tech stack

Java, Go, .Net core, ... this will be a truly polyglot project.

