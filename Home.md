Welcome to the stock-trader-3000 wiki!
# Database Schema
![Stonk-Trader-3000 Diagram (5)](https://github.com/jiangroyce/stock-trader-3000/assets/145378433/061f207d-487a-4c02-ad66-bcb223b0b2f6)
# Feature List
## 1. Portfolio and Orders
* Logged-in users can view, edit (by placing orders) their portfolios
* Logged-in users can view their past orders
## 2. Watchlists
* All users can read default watchlists
* Logged-in users can Create, View, Edit (Add/remove stocks into), Delete their personal watchlists
## 3. Stocks
* Logged-in users can search for stocks and view stock chart and details
## 4. Stock Screeners
* Logged-in users can screen for stocks based on a few built in screeners or custom criteria that can be saved, edited and deleted
## 5. Strategies
* Logged-in users can create, view, edit, delete personalized investment strategies that suit their needs
# User Stories
## Users
### Landing Page
* As an unregistered and unauthorized user, I will see the landing page where there will be log-in and sign-up buttons

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my name, email, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form so that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As a registered and unauthorized user, I will clearly see a demo user button on the `/login` page that will allow me to enter the site as a guest without signing up or logging in

### Log Out
* As a logged-in user, I will be able to log out via the log out button on the profile dropdown on the navigation bar.
  * While on any page of the site: I can log out and be redirected to the landing page

## Stocks
### Viewing Stocks
* As a logged-in user, I want to be able to view available stocks
  * On the `/stocks` page:
    * I can see all available stocks paginated with relevant statistics for each stock
  * On the `/stocks/:ticker` page:
    * I can see the single stock's details and chart. Key Statistics and News will be implemented in the future
### Searching for Stocks
* As a logged-in user, I want to be able to search for stocks
  * On any page in the navigation bar:
    * I can see the search bar and typing in the search bar will show a list of stocks that match my search criteria as a dropdown under the search bar
    * Clicking on the stock will redirect me to the `/stocks/:ticker` Stock Details Page
## Stock Screeners
### Built in Screeners
* As a logged-in user I want to be able to use the built in screeners
  * On any page when I click on the search bar:
    * I will see a dropdown titled stock screeners that will show available screeners
    * When clicked, I will be redirected to `/stocks?` that will have the screen applied and display all stocks that fit that screen as well as the Screener Name as the table header
### Custom Screeners
* As a logged-in user I want to be able to use create custom screeners
  * On any page in the search bar:
    * I will see a "+ custom screener" button when clicked will redirect me to `/stocks`
  * On the `/stocks` page I will see the filters container opened on the left side:
    * I will see the various filter criteria that I can use and will see clear all and save screener buttons at the bottom
    * Clicking the save screener button will show a modal to enter the screener name with cancel and save buttons
    * On save the table header will display the new screener name
## Watchlists
### Viewing Watchlists
* As a logged-in user I want to be able to view my watchlists
  * On the dashboard or the `/lists/:listId` page on the right side watchlist container:
    * I can see all my watchlists retracted
    * I can click the expand icon (v) to expand the watchlist I want
      * Expanded lists will show all stocks in the watchlist in a scrollable container and a snapshot of the stocks' details
    * Clicking the expand icon (^) will retract the list
    * Clicking on the watchlist name will redirect me to the `/lists/:listId` details page
  * On the add to watchlist modal on `/stocks` and `/stocks/:ticker` pages:
    * I can see all my watchlists with a check box next to the name
  * On the `/lists/:listId` page:
    * I can see the current list's name, the number of stocks in the list, and a table of the stocks in the list with relevant details
### Creating Watchlists
* As a logged-in user I want to be able to create new watchlists
  * On the dashboard on the right side watchlist container:
    * I can see a create watchlist button:
      * On click a modal will pop up and I will be able to input the new list's name and see cancel and create list buttons
      * Clicking the cancel button will just close the modal
      * Clicking the create list button will add the newly created list to the watchlist container
  * On the add to watchlist modal on `/stocks` and `/stocks/:ticker` pages:
    * I can see a create list button that will do the same
### Editing Watchlists
* As a logged-in user I want to be able to edit my watchlists:
#### Change Name
  * On the right side watchlist container:
    * Hovering over the list name will show a `...` edit button
      * When clicked, a dropdown will appear with "Edit" and "Delete" Buttons
      * Clicking the "Edit" Button will pull up the modal with a name input with the current name populated and cancel and save buttons
        * On save: the name will change in the watchlist container and the `/lists/:listId` page
#### Adding/Removing Stocks
  * On the `/stocks/:ticker` or the `/stocks` list page:
    * There will be an add to watchlist button that will pull up the watchlist modal with a check box next to the name of every watchlist
    * Checking/Unchecking the box of the list will add/remove the stock from that list after you click the save changes button
  * On the `/lists/:listId` page:
    * There will be an "x" button next to each stock detail, when clicked will remove the stock from the list
### Deleting Watchlists
* As a logged-in user I want to be able to delete my watchlists:
  * In the right side watchlist container hover menu:
    * Clicking the "Delete" button will throw an alert and if confirmed will delete the specified list
  * On the `/lists/:listId` page:
    * Next to the list name will be a "..." menu button, when clicked a dropdown will appear with the "Delete" button
## Portfolio
### Viewing the Portfolio
* As a logged-in user I want to be able to view my portfolio:
  * On the dashboard:
    * There will be a portfolio area that will display all my portfolio value, change, etc. and all my individual positions and details
## Orders
### Creating an Order
* As a logged-in user I want to be able to create an order (place a trade):
  * On the `/stocks/:ticker` page on the right side there will be an order form container:
    * The form will have order action (buy/sell), quantity (either in shares or in $), order type (Limit/ Market) and Conditions (only if limit is selected) inputs, as well as an estimate value of the purposed order.
    * There will be a preview order button on the bottom that will replace the order form with a confirm order container that shows the order details and cancel and place order buttons.
      * Cancel: will bring back the order form with cleared inputs
      * Place order: will redirect back to the dashboard with the new position in the portfolio
### Viewing all Orders
* As a logged-in user I want to be able to view my past trades:
  * In the profile dropdown there will be a "History" button, when clicked redirects you to the `/orders` page
  * On the `/orders` page will be able to see the details of all past orders sorted by date
## Strategies
### Viewing Strategies
* As a logged-in user I want to be able to view my investment strategies:
  * On any page in the navigation bar there will be a "Investment Planning" button, when clicked redirects you to the `/strategies` page
  * The page will show all the user's strategies as well as a chart for current and projected growth
### Creating Strategies
* As a logged-in user I want to be able to create an investment strategy:
  * On the `/strategies` page, there will be a create new strategy button
  * On click, there will be a modal that will guide the user through creating a new strategy, with inputs such as growth focus or income focus, target time horizon, budget and recurring investment frequency
  * After creating, user will see the new strategy on the `/strategies` page
### Editing Strategies
* As a logged-in user I want to be able to edit an investment strategy:
  * On the `/strategies` page, there will be a menu button next to each strategy, on click a dropdown will show an edit button
    * On click, the modal will pop up and guide the user through editing the strategy
    * On submit, the modal will close and the user will see the updated strategy in the `/strategies` page
  * There will also be a pause button, on click will pause the recurring investments
  * If the strategy is paused, there will be a resume button that will resume the recurring investments
### Deleting Strategies
* As a logged-in user I want to be able to delete an investment strategy:
  * On the `/strategies` page, there will be a menu button next to each strategy, on click a dropdown will show a delete button
  * On click the user will be warned that deleting the strategy will stop all future recurring investments in this strategy
  * On confirmation, the modal will close and the user will not see the strategy on the page anymore