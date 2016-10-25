## MVP Planning Notes

* User Accounts
  * Anonymity is desired
    * Requiring email address conflicts with this.
      * But there are other reasons for requiring email addresses, see "Trade Requests".

* Trade Requests
  * Dashous should be ignorant of the details of the interaction
    * I specifically don't want to know "when" a transaction will take place.
    * Requiring / validating email addresses helps here.  The users can have all of their interaction separate from Dashous.
    * In the future, perhaps built-in encrypted chat could fulfill this need.  Then the users may not need to provide email addresses.
  * Define profit margin
  * looking to buy or sell
  * Specific exchange location
  * Other names for Ads?
    * Posts
    * Opportunities
    * Trade Requests
  * Anti-Spam
    * One active Trade Request per user

* Trade Request Search ( "look for a trade request" )
  * Homepage feature
  * html5 location request
  * automatically
    * filter closest X number of ads
    * order / style by reputation
  * filters
    * quantity
    * distance
    * reputation
    * buy vs sell
    * profit percentage

* View Trade Request Page
  * current exchange rate
    * technically does not need to be part of the MVP, but it was promised in the proposal
  * Profile Details
  * location of trade
  * number of trades processed for this request

* User Profiles
  * Name
  * Avatar
  * Active Trade Request(s)
  * Reputation
    * trade count
    * reputation score

* Responses
  * when one user wants to create a trade from a trade request, this is a "response"
  * when a response is accepted, a "trade" is created.
  * responses (may) have a message attached
  * better names:
    * acknowledgment
    * counter
    * offer

* Trades
  * created when two users agree to connect
  * both users can rate the other ( boolean )
  * when a user responds to a trade request
    * the trade requester is notified
    * the trade requester must accept the trade
      * then the email addresses are shared
      * and both users can rate the other
      * the trade requester will be encouraged not to enter a trade with someone that has a bad reputation
  * view trade page for any state ( pending, in progress, declined, reviewed, etc )

* Reputation Algorithm
  * outgoing rating from poorly rated users should be ignored?

* Notifications
  * pending trades
    * for you to accept/decline
    * for someone else to accept/decline

* User stories
  * Search First User signup
    * I land on the homepage
    * I search for local trade requests
    * I find one I like, review it, and click "Sign up to respond"
    * I enter my email address and password
    * ( I validate my email???? )
    * I confirm that I want to respond to a trade request.
      * I enter a message??
    * I see this pending trade.
    * I receive an email from Dashous connecting me with the other user because he/she accepted the trade
    * I communicate directly with this person, and trade in person
    * I can rate this trade in Dashous
  * I create a trade request
    * I land on the homepage
    * I search for local trade requests
    * I don't see one I like
    * I click "sign up to create"
    * I enter my email address and password
    * ( I validate my email???? )
    * I see form to create a pending trade request
      * Enter the address of my local coffee shop
      * choose a profit margin
      * is there a minium, or maximum?
    * I submit the trade request
    * I see a message telling me that my trade is live
    * I see a notification that there is a response to my trade
      * This notification includes a message??
    * I accept the response and create a "trade"
    * I receive an email from Dashous connecting me and the trade request responder
    * I communicate directly with this person, and trade in person
    * I can rate this trade in Dashous

## V2 Features Ideas

* ability to "friend' or "like" other profiles, to make it easier to find them and interact with them again
* ability to counter-offer a trade request
* ability to write a review when rating a trade

## Future Monetization Ideas

* More than one ad per user.
  * this limit of one ad per user makes sense to reduce spam.  And I've seen that LBC also imposes this limit.
  * But other methods can be used to reduce spam, such as requiring payment for additional ads.
* All payments should be Dash payments
  * Credit Card transactions, subscriptions are widely supported and industry standard
  * It makes sense for Dashous to support and/or innovate on Dash payments

## (Archived) Proposal MVP Includes:

* User Accounts
  * Industry standard authentication techniques
  * Hashed (encrypted) Passwords
  * Personal information limited to an email address.
* User’s public profile
  * Avatar image
  * Name and Description
  * City of residence
  * Reputation
* Ability to post ads to Buy or Sell
  * Dynamic Exchange Rate + percentage profit for seller
  * Suggest a location
  * Other free-form details
  * Buyers and Sellers can rate the transactions
  * Ability to search posts
  * Built-in geolocation features to make things easy
  * Cost filters
  * Reputation filters
  * Distance filters
* Ability to respond to ads
  * The publisher’s email is not publicly visible
  * The app facilitates the initial communication with an internal messaging feature