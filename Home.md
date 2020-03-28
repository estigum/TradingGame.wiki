# Trading Game
## Overview
This is about seeing how much money you can make while trading.   We will start in the first phase just letting the user trade crypto currencies.  We will use real prices.  Each user in the game will start with 25,000,000 million virtual dollars.   A twist on this game is that we are going to allow users to use leverage of 5:1. So if you want place a bet for $1 million on some crypto currency you can borrow $5 million.  You will have to pay interest and there will be margin calls.  Why are using leverage in the game?  It makes it much more exciting.  You can take greater risk.  There is a possibility to make a lot or lose a lot of money.  As you accumulate more money you will be able to take on greater leverage.  We will be calculating P/L on a daily basis. So there will be winners for the day, month, and year.  It is still to be determined what the prizes will be.
## Rules
* You get 25,000,000 play money to start with that will be deposited in a USD account at the main Investment Bank.  Later version we might have a role for a person to run a Investment Bank
* You will not be able to sell short any currency to start with.  Again, we will implement that at a later date.
* Each time you buy you will be asked if you want to use leverage.  Below is the leverage you will be allowed. It depends on the value of your portfolio.  This will be determined at the end of the day.  That figure will be used the next day.
* * < 0M (millions) - 5:1 leverage
* * >= 0M and < 0M - 6:1 leverage
* * >= 0M and < 0M – 7:1 leverage
* * >= 0M and < 0M – 8:1 leverage
* * >= 0M and < 5M – 9:1 leverage
* * >= 5M and < 00M – 10:1 leverage
* * >= 00M and < 00M – 15:1 leverage
* * >= 00M – 20:1 leverage
* Selling orders there is no leverage until we allow short selling.
* Supported Order Types
* * Market Orders
* * * Buy order hits best offer
* * * Sell order hits best bid
* * Limit orders
* * * You specify a limit price.  It will try to get that price
* * Supported Time in Force
* * * Day – This is the default.  If you have a limit order it will cancel at the end of the day.
* * * GTC – This will be open until you cancel or it gets filled
* Supported ALGOs
* * For first version we will not support any, but hope to add them as we go along.
* You will be charged interest every day.  It will be based on 365 days.  You account will be debited at the end of the day.  The system will set a daily interest rate.  Most likely it will fluctuate with LIBOR.
* There will be margin calls on a daily basis.  The bank does not want to lose money.
* Portfolio
* * You will be able to see your portfolio in real-time.  We probably will not update the prices every tick, but you will have a good idea on the value
* * Be able to buy and sell at any hour.