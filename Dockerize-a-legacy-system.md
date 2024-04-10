## Introduction

Our starting point is a legacy system for a travel agency, deployed in an old linux server, with no script nor documentation about how to reinstall it if we loose that server. 

The whole company operation depends on that legacy system and, even though we have a backup of all the files that we think are significant, we have no warranty that we are able to survive a server loss. At best we will need several days/weeks to recover it so the company can simply not continue. A full disk backup is not feasible.

Also, as the server is very old and has never been updated since installed it's causing problems when we want to add new services. An update is needed for applying security patches and fixes, too. We also want to take the chance to clean up the existing installation which is bloated with unused files and services.

Along this document we will see how we avoid that extremely dangerous situation by dockerizing it, deploying it to a kubernetes cluster and creating the documentation for replaying the process.

## Analysis

Now we will analyze the problem.

### The legacy system

This is the C4 level 1 diagram of the legacy system:

![C4 level 1 diagram](img/mateu-travel-c4-level1.drawio.svg)


## Design

## Implementation

## Testing

## Conclusion

## References