## MVP Planning Notes

* User Accounts
  * Anonymity is desired
    * Requiring email address conflicts with this.
      * But there are other reasons for requiring email addresses, see "Trade Requests Anti-Spam".

* Trade Requests
  * Dashous should be ignorant of the details of the interaction
    * I specifically don't want to know "when" a transaction will take place.  I don't want the gov to be able to force me to give up enough information to operate "sting" operations.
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

* Trade Search ( "look for a trade" )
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
  * Profile Details
  * location of trade

* User Profiles
  * Name
  * Avatar
  * City/Country ( needed?  location could be exclusive to trade requests )
  * Trade Request(s)
  * Reputation
    * trade count
    * reputation score

* Trades
  * created when two users agree to connect
  * both users can rate the other ( boolean )
  * when a user responds to a trade request
    * the trade requester is notified
    * the trade requester must accept the trade
      * then the email addresses are shared
      * and both users can rate the other
      * the trade requester will be encouraged not to enter a trade with someone that has a bad reputation

* Reputation Algorithm
  * outgoing rating from poorly rated users should be ignored?

## V2 Features Ideas

* ability to "friend' or "like" other profiles, to make it easier to find them and interact with them again
* actual reviews on profiles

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