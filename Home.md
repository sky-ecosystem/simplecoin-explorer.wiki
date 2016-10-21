# Welcome to the simplecoin-explorer wiki!

## Stuff to do: (create issues out of this)

so we decided the guys will go ahead and start a new project called `simplecoin-explorer` using whatever technology they're most comfortable with and focus entirely on making a read-only app for viewing information about one specific simplecoin, targeted mainly at issuers and holders and the general public (so only secondarily owners/admins); therefore @all we will need some input on (1) what people think will be useful information to display at all, (2) what will be most important and (3) what will be less important; this way they can get off to a good start right away and try to create something roughly similar to what we'll want it to look like in the end after our visual design and UX people take a proper look at it

rune 11:44 AM 
definitely a list of all open CDPs, and then an account/balance list, and a list of all price feeds related to the collateral
and then latest activity (transactions and issuance/closing CDPs)

dbrock 11:49 AM 
@rune thanks, that's exactly the kind of suggestions we need
however... right now there's no equivalent to a CDP in simplecoin

rune 11:50 AM 
oh right, theres only a single issuer

dbrock 11:50 AM 
people just trade in and out of it; it doesn't keep track of who bought how much or anything

rune 11:50 AM 
well then there should just be information about simplecoin supply, and total collateral backing it

dbrock 11:51 AM 
we should be able to list the transaction history though... that's a great idea I think

dbrock 12:07 PM   
 
how about this:
1. coin rules (important)
2. total supply of outstanding coins (important)
3. coin owner address (linked to general-purpose block explorer like etherscan)
4. backing collateral pie chart diagram (important)
5. table of collateral types, functioning as a legend for the pie chart as well as providing additional details (important); for each collateral type:
5a. token address (important, linked to general-purpose block explorer)
5b. latest feed value (important)
5c. outstanding debt (important)
5d. debt ceiling
5e. spread
5f. vault address
6. recent transaction history (moderately important); for each transaction:
6a. sender (linked to general purpose-block explorer)
6b. transaction id prefix (linked to general-purpose block explorer)
6c. transaction type (most importantly issue/cover/transfer)
6d1. amount + collateral type (for issue/cover)
6d2. amount + recipient (for transfer)
7. account balance list (less important, also not sure if practically feasible)
8. some info about the issuer/holder whitelists (less important, not sure how to do)
Message removed

mariano.conti 12:12 PM 
Sounds good!

dbrock 12:17 PM   
 
9. maybe some kind of time series diagram would also be useful, e.g. a diagram showing total supply over time against the amount of collateral for each type
  
10a. also showing the total value of the collateral, i.e. sum of collateral amount multiplied by price will be very important, as well as
10b. a big percentage figure showing total collateral vs total supply
10c. maybe displayed in red with some kind of warning plus explanation if the collateralization ratio is below some threshold (100%?)
I think I ordered those roughly in order of importance, except that 10 should probably be near the top