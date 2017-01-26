## Authentication
* Username
  * used as unique identifier for logging in
  * publicly visible identifier for your user
* Email Address
  * Encrypted for storage in the database ( but the application can decrypt it )
  * Shared with other users after you've approved their trade offer, or they've approved yours
  * Ownership of the email address is verified
* Password
  * Passwords are hashed, meaning they are encrypted and cannot be decrypted

## Trade Requests
* These are the advertisements to trade with others.
* Attributes
  * Name
  * Location ( street address )
  * Trade Type ( buying or selling )
  * Accepted Currency ( US Dollars, British Pounds, etc )
  * Percentage Profit ( If I set this to 10%, and the current exchange rate is $10.00, that would mean I'm selling Dash for $11.00 each )
* Trade Requests can be activated and deactivated
  * There is a limit of 2 active Trade Requests per User

## Public Profile Pages
* Displays:
  * Username
  * Active Trade Requests
  * Number of (accepted) Trades
  * Number of Reviews
  * Percentage of Positive Reviews

## Search
* The search features are used to search Trade Requests
* I can search based on location:
  * I can enter a search phrase, like city, state, or country
  * I can have Dashous "guess" my location based on my IP address
  * I can have my browser provide Dashous with my location using [HTML5 Geolocation](http://www.w3schools.com/html/html5_geolocation.asp)
* Search results are listed based on distance from the location provided

## Trade Request Page
* Shows details about the Trade Request
* Calculates the cost per coin based on the accepted currency, the current exchange rate for that currency, and the profit percentage.
* From this page, you can make an Offer

## Offers
* An Offer is made on a Trade Request as a response to that trade proposal
* You can include a message with the Offer
* The other user will be able to read the message, review the user's public profile, and decide if they want to accept the Offer
* If accepted
  * This is counted as a "trade" on both users' profile pages
  * both parties will be given access to the others email address
  * both parties can review the experience as "Positive" or "Negative"

## Exchange Rate Information
* Preferences can be set at both the User level, and the Trade Request level
  * The User setting is for the persistent exchange rate information at the top-right of the app
  * The Trade Request setting defines the "sale price" information for that Trade Request
* Currently, all data is coming from an external resource: https://www.cryptocompare.com/
* Currencies currently supported: USD, GBP, CAD, CNY, EUR, JPY, MYR, PLN, RUB

## Donations
* Donations are accepted. ( to date no donations have been received ;)