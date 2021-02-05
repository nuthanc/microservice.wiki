### Flow when Ticket is created

* Ticket is created by an User after authentication by specifying the title and price
* Then the ticket is stored in the database
* ticket:created event published using TicketCreatedPublisher
* Subscribers for ticket:created event are orders:- TicketCreatedListener
* Orders will store id(of ticket), title, and price(Check what fields are relevant)