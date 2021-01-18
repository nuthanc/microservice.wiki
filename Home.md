# Insights from Microservice course

* I need to explain my project

### What is it?
* Ticketing App
* Microservice Application with Events between Services
* Users can create and edit a Ticket for a particular event(not a microservice event)
* Users can buy the ticket by placing an order
* After placing an order, you can either pay for that ticket or cancel it
* After selecting and placing an order, there is a timer to pay for that ticket as that ticket is reserved
* If you don't pay within that time, the order becomes cancelled and the ticket is unreserved

### Services
* Ticket
* Order
* Auth
* Payment
* Expiration
* Client

### Events
* ticket:created
* ticket:updated
* order:created
* order:cancelled
* charge:created
* expiration:completed

### Frontend implementation
* NextJS
* It's used for Server-side rendering
* For that, mainly getInitialProps is used
* Whatever getInitialProps returns is passed to the Component as props
* _app is created to have a common Header
* The components are rendered from it
* Routing: Next Router
* Link: href for file path as well as **as** for actual url

### Listeners and Publishers
* **OrderCreatedListener** in tickets, payments and expiration services
* **OrderCreatedPublisher** in orders
* **OrderCancelledListener** in tickets, payments
* **OrderCancelledPublisher** in orders
* **TicketCreatedListener** in orders
* **TicketCreatedPublisher** in tickets
* **TicketUpdatedListener** in orders
* **TicketUpdatedPublisher** in tickets
* **PaymentCreatedListener** in orders
* **PaymentCreatedPublisher** in payments
* **ExpirationCompleteListener** in orders
* **ExpirationCompletePublisher** in expiration

### Versioning to avoid Concurrency
* Used version field to avoid Concurrency(out of order events)