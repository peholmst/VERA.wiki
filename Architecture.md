# Context

VERA is only used to dispatch resources to incidents and manage the information needed to do this efficiently. All other use cases are outside the scope of this project.

![VERA Context](https://user-images.githubusercontent.com/193337/206924334-fe5dc74b-6d2e-44f6-9517-80b3fcd1a1f8.png)

## Actors

* **Dispatchers** receive emergency calls from the public, enter incidents and assignments into the system, dispatch and interact with resources on the field.
* **Resources** receive alerts when dispatched and report their location, state and staffing back to the system.

## External Systems

* **Command and Control** is an unnamed external system to be developed later (maybe) that is used by officers to manage incidents and assignments. VERA pushes information about incidents, assignments and resources to this system.
* **Incident Reporting** is an unnamed external system to be developed later (maybe) that is used by officers to fill in incident reports, check response times, generate statistics, etc. VERA pushes information about incidents *after* they have been closed.
* **SMTP Server** is used by VERA to send alerts as e-mail. This form of alerting is used in a "for your information" manner and not meant to be used to actually alert resources. It can be enabled and disabled as needed.
* **SMS Gateway** is used by VERA to send alerts as text messages to phones. This is intended to be used as a backup mechanism in case the other alerting mechanisms fail. It can be enabled and disabled as needed.

# Containers

VERA is built up from multiple containers, all of which can be replicated for high availability. Some containers can also be scaled out for increased performance, but not all. The containers communicate with each other asynchronously, passing messages to each other.

![VERA Containers](https://user-images.githubusercontent.com/193337/210419707-8fb6ec8b-043f-4961-9049-59c4b0263c8b.png)

## Runboard

## Mobile Terminal

## Dispatcher Workstation

## Runboard API Gateway

## Mobile Terminal API Gateway

## Dispatcher Workstation API Gateway

## SMTP Gateway

## Message Broker

## SMS Gateway

## VERA Database

## VERA Server


