EventDriven Arch

The current arch using Client/Server HTTP has its limitations, and becomes more evident on larger back-end apps

basicly, if we try to use a microservices we are most likely to stumble up on the sincronously issues if we need to communicate with multiple systems at the same time there will be a delay on response time that increase can N times the number of systems that this services communicate with

if one of our services is down, it will jeopardise the whole operation, depending on how many operations we did it becomes complicated to undo previous successful operations

We can use SAGA to solve it, with circuit breaker, but that comes with a higher complexity cost

Also higher request rates will create an issue

 - Vertical Scale: add more RAM and CPU
 - Horizontal Scale: add copies of the server with a load balancer and copies of database

Event Driven is also about decoupling

First, all my examples are looking at a monolit app, we can use event driven in a monolit, although its a little bit more complicated, using the languages/framework queue 

but for my example I will focous on microservices

we will have something called a EventBroker, or a EventBus, in between my services - (EventBridge, Kafka, RabbitMQ) - (SQS and SNS)

so the services now won't talk more among themselves

so a service will send a message with the description of what event was created to the EventBus queue

and my N services will react to the event on event bus pulling information from my eventBus assincronously 

So it's not just a message queue, my consumers have to react only to what is pertinent to them

Our consumers sometimes also communicate with the eventbus with events resultants of their own

so in that scenario, other services that might not react before can react now

Events title/description must always be in the past

this scenario also resolves the high request rates scenarios, since

1- there wont be a inflation of requests being made
2- there in case of one consumer (topic) is overworking we can escalate only that service 
3- distribute teams to maintain a single service

Client - ApiGateway - MicroServices distributed (each one with their database) - Broker

HTTP Requests 
