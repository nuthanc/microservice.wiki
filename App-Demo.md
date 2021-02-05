### App Demo

* In the index page, all the tickets are listed
  * This is from Next's index.js page
  * tickets are fetched in the getInitialProps(request to /api/tickets)
  * getInitialProps will be called automatically while Next is trying to render our App on the server
  * In the LandingPage component, we iterate over the tickets and render each ticket's title, price and link
* In the Header, we have Sell Tickets, My Orders and Sign Out
  * To have a common header in all the pages, we use Header in _app.js and all the other components are wrapped within the Header
  * If the user isn't logged in, the Header shows only Sign Up(/auth/signup in client) and Sign In(/auth/signin in client)
  * More details in **Auth-flow**
* When the User clicks on Sell Tickets, it redirects to /tickets/new where Title and Price should be provided
* After a Ticket is created, it redirects to the index page
* Other Users can try to buy the ticket by clicking on View for the corresponding ticket in the index page
* After clicking on View, it redirects to tickets/[ticketId], where you can purchase the ticket
* By clicking on Purchase, the User is directed to /orders/[orderId]
* The timer will be running in the background after being to that page
* If the User click on Pay and pays within the Timer expires, the ticket is purchased and it appears in the /orders page
* The ticket also disappears from the index page