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

Please notice that it is, indeed, the same diagram as per the system we want to develop (Mateu Travel).

This legacy system is built with java, being the user interface a web one built using GWT. OOP has been used along the system, being the objects persisted to a relational database (postgresql) using an ORM (Kodo/OpenJPA). That ORM uses a L2 cache which helps performance.

The application is deployed as a jse web application to a jetty servlet container running on java 8.

The source code is not owned by the company, so we can not easily introduce new features nor change existing ones.

#### The components

These are the different components we need to containerize:

- the database (postgresql 9.5)
- the dkim server
- the smtp server (postfix)
- the app servlet container (jetty 9)
- the L2 cache synchronization message broadcater (another jetty 9 servlet container)
- the statistics collector (another jetty 9 servlet container)
- an adapter for hotelbeds (another jetty 9 servlet container)
- a monitor app (a simple java process)
- an nginx
- mateu travel (a spring boot application running on java 21)

Many of those components rely on configuration files. Also there are some additional files (e.g. ssl certificates) which we need to have in mind.

## Design

We will create an image for every component which will contain the required configuration files, and the kubernetes configuration files for deploying them all in any cluster.

A prior database clean up is advisable.

These are the different contents that we want to put inside each image:

- database (from a postgres 9.5 image)
  - nothing added
- smtp server (from a postfix image)
  - dkim server with key and configuration
- app web server (from a java 8 image)
  - jetty9
  - legacy app war
  - configuration files
- L2 cache synchronization message broadcater (from a java 8 image)
  - jetty9
  - broadcaster app war
  - configuration files
- statistics collector (from a java 8 image)
- TBC

These are the mappings that will happen when deploying them:

TBD

## Implementation

We will at first create a kubernetes cluster in Hetzner cloud and add nodes as needed for deploying the different containers. We will follow this sequence:

- database
- postfix
- broadcaster
- nginx
- app
- ...

Useful links:

- https://github.com/io-sgr/docker-java-oracle
- https://github.com/oracle/docker-images/blob/main/OracleJava/8/jdk/Dockerfile


## Testing

We will test this manually. I will involve the legacy system users in that by providing a public url.

## Conclusion

TBD

## References

- https://community.hetzner.com/tutorials/setup-your-own-scalable-kubernetes-cluster