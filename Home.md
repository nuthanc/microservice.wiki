# Insights from Microservice course

* Section pages are just for **describing in my own words**
* More details in **Ticketing wiki and Udemy course for contents**

### What is it?
* Ticketing App
* Microservice Application with Events between Services
* Users can create and edit a Ticket for a particular event(not a microservice event)
* Users can buy the ticket by placing an order
* After placing an order, you can either pay for that ticket or cancel it
* After selecting and placing an order, there is a timer to pay for that ticket as that ticket is reserved
* If you don't pay within that time, the order becomes canceled and the ticket is unreserved

### App Demo
* In the index page, all the tickets are listed
  * This is from Next's index.js page
  * tickets are fetched in the getInitialProps(request to /api/tickets)
  * getInitialProps will be called automatically while Next is trying to render our App on the server
  * In the LandingPage component, we iterate over the tickets and render each ticket's title, price and link
* In the Header, we have Sell Tickets, My Orders, Sign In
  * To have a common header in all the pages, we use Header in _app.js and all the other components are wrapped within the Header
  * 
* When the User clicks on Sell Tickets, it redirects to /tickets/new where Title and Price should be provided
* After a Ticket is created, it redirects to the index page
* Other Users can try to buy the ticket by clicking on View for the corresponding ticket in the index page
* After clicking on View, it redirects to tickets/<ticketId>, where you can purchase the ticket
* By clicking on Purchase, the User is directed to /orders/<orderId>
* The timer will be running in the background after being to that page
* If the User click on Pay and pays within the Timer expires, the ticket is purchased and it appears in the /orders page
* The ticket also disappears from the index page

### Technologies used
* NextJS: For server-side rendering
* TypeScript: To add types so that we get properties beforehand and proper validation can be done
* NATS-Streaming Server: Event bus so that events can be published to it, listened from it
  * Queue Groups: So that only 1 of the many replicas receive the event
  * Subscription options: For sending events from the start and many other options
  * Heart-beat: Health check to see if the servers are alive
  * Ack: Resend events till Services Ack
* Redis: In-memory database, used primarily for Jobs(in our case from Bull js)
* JWT: Need to learn more about this
* Middlewares for Error Handling
* Common library: By publishing as npm package
* Kubernetes: For deployment
* Ingress-Nginx: To route based on URL
* Skaffold: For automating Deployment Creation and Deletion as well as File Syncing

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

### Files and Directories required to start
* package.json using npm init -y
* src dir containing index.ts and app.ts(Why this separation? For tests)
* Separate folders for routes, models, events, mocks, errors, and middlewares(In common dir)

### Ticket Model in tickets service
* title
* price
* userId
#### While storing
* id
* version
* orderId (optional)

### Order Model
* ticketId
* status
#### While storing
* orderId

### Flow when Ticket is created
* Ticket is created by an User after authentication by specifying the title and price
* Then the ticket is stored in the database
* ticket:created event published using TicketCreatedPublisher
* Subscribers for ticket:created event are orders:- TicketCreatedListener
* Orders will store id(of ticket), title, and price(Check what fields are relevant)

### NextJS flow
* Inspect URL of the incoming request. Determine set of components to show
* Call those component's getInitialProps static method
* Render each component with data from getInitialProps one time
* Assemble HTML from all components, send back response