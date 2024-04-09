As always we want to develop our system in an iterative and incremental way, trying to provide value to our users as soon as possible and quickly reacting to changes in requisites. 

## Epics

So, the main approach is to provide a comprehensive system for the most basic service and, from that point, progressively make the system grow. The epics could be something like this:

- create a booking for a free text service and send it to the customer
- send that service to the provider
- create an invoice for that booking
- receive an invoice for that service
- register the payment for thar booking
- pay the invoice to the provider
- enable the customer to pay using a payment gateway
- enable our employee to send the customer a link for doing payments through the payment gateway
- create makup and fees rules
- add generic product support, besides free text services
    - create the generic product contract for sales
    - create the generic product contract for purchases
- add support for easytravelapi
- create a b2c website
- add the ability to book generic services from the b2c website

By this point we would start adding the rest of products:

- hotel
- flight
- transfer
- activities

and, in the end, also support for packages.