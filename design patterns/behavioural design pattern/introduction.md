As a good software engineering practice, we aim to keep modules loosely coupled so that each module can evolve and scale independently.

In a software system, objects need to communicate with one another and divide responsibilities. If one object directly controls the behaviour of many other objects, the code becomes tightly coupled. A small change in the business flow can then require changes in several classes.

Consider an order-processing system. When a customer places an order, the system may need to validate the order, charge the payment, update inventory, send a notification, and create a shipment.

### The problem

Suppose the `Order` class directly calls every service:

- `PaymentService` to charge the customer
- `InventoryService` to reserve the items
- `NotificationService` to send a message
- `ShippingService` to create a shipment

Now the `Order` class knows the complete workflow and the implementation details of every service. If we add a new notification channel, change the order of operations, support multiple payment methods, or add a new shipping rule, the `Order` class must be modified. As more behaviour is added, this class becomes large, difficult to test, and risky to change.

### The required action

We need to separate the communication and behaviour from the object that starts the operation. The objects should collaborate through clearly defined responsibilities, interfaces, or interchangeable algorithms. The client should only need to express the required action, such as placing an order, without knowing which objects communicate internally or how each step is performed.

Behavioural design patterns help us achieve this separation. They provide standard ways to organize communication, assign responsibilities, encapsulate algorithms, and control the flow between objects.

### The result

By applying a suitable behavioural design pattern, we can add or replace behaviour with fewer changes to existing classes. The order workflow becomes easier to extend, test, and maintain, while the client remains loosely coupled to the objects that perform the individual tasks.

The following sections will explain different behavioural design patterns, the situations where each pattern is useful, the problem it solves, and the result it provides.
