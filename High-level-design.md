**Requirements:**

1. Input field where user can type the symbol of the stock
2. Auto-suggest the stocks that qualify the search term
3. Show details of the stock when the user selects an autocomplete option or hits the search icon or hits Enter/return.
4. Able to do multiple searches
5. Navigate the list of search results.
6. Refresh details on the interval given by the user.

**Design/Architecture decisions:**

1. Mostly a user will be interested in only 1 exchange. So we can ask the user to select the exchange first, which will reduce our search data.
2. There is no API in alphavantage which gives the list of exchanges and stocks in an exchange. Moreover, it's better to have our own midtier which we can optimize for our frontend app.
3. Users will mostly remember the company name instead of the symbol. So we can have a search option with both name and symbol. Eg. INTU (Intuit Inc)
4. List of exchanges rarely changes, so we can get the list upfront and store it inside react component.
5. Custom API to get the list of stocks in an exchange. Users will be interested only in Active stocks, so ignoring delisted stocks for now.
Have a batch job to download csv from https://www.alphavantage.co/query?function=LISTING_STATUS&apikey=demo daily, process the file, and update the DB. Map the stocks with exchange and have an API on top of that
