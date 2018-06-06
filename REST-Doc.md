# Welcome to the REST Doc

> The aim of this document is to outline the different endpoints of our REST API and how to interact with them. The sections below are divided first by the endpoint, then the different methods available.

> All api endpoints require a header with key: 'token'

1. `/api/portfolio`
   * `GET`
      * Query Params: userId = id of user to return portfolios of, or leagueId = league id from which portfolio should be returned
         * *Examples*:
            * `/api/portfolio?userId=1` = returns all portfolios owned by user with id 1
            * `/api/portfolio?leagueId=1` = returns all portfolios within league with id 1
            * `/api/portfolio` = returns all portfolios of every user
      * Success Response: Returns list of JSON objects (one object per every portfolio owned by user)
      * *Example*:
            [{ "id": 3, // number of shares owned by portfolio
               "buyPower": 499.45, // portfolio's remaining buying power (money not invested in any stock)
               "userId": 100, // id of user who owns the portfolio
               "nickname" : "techport", // name of the portfolio
               "league" : "legends league", // name of the league
               "start": "2018-02-25" // date at which the league begins
               "end": "2018-02-26" // date at which the league ends
               "startPos": 5000.00 // buying power at which all league members begin at
             },...]
            
      * Error Response:
         * None
   * `POST`
      * Data Params: name, buyPower, userId, leagueId (optional), inviteCode (mandatory if leagueId is provided)
         * *Example*:
            ```
            { "name" : "nothingbutcrypto", // name of portfolio
              "userId": 1, // id of user this portfolio belongs to
              "buyPower": 600, // value in dollars of the portfolio's initial worth,

              // optional
              "leagueId" : 3 // id of league which user wants to join
              "inviteCode" : "TJA36N" // 6 character token that gives user permission to join the league
            }
            ```
      * Success Response: `200 OK`
      * Error Responses:
         * `400`: "Invite code was not provided to join league" - triggered when leagueId is provided but no inviteCode
         * `400`: "Invite code does not match the league's invite code" - triggered when inviteCode doesn't match the league's inviteCode
         * `404`: "League does not exist"
   * `/api/portfolio/:id`
      * `GET`
         * URL Params: id = id of portfolio in database
         * Success Response: Returns list of JSON objects (one object per every ticker owned by portfolio)
            * *Example*: 
               ```
               [{ "shareCount": 3, // number of shares owned by portfolio
                  "ticker": "AMD", // ticker of stock symbol described by json object
                  "buyPower": 499.45, // portfolio's remaining buying power (money not invested in any stock)
                  "avgCost": 100 // average cost of which this stock was purchased
                 },...]
               ```
         * Error Response:
         * Notes: If a user owns no stocks, a list of one JSON object is returned. It will only have the buying power and no other fields.
            * *Example*:
               ``` [{"shareCount": null, "avgCost": null, "ticker": null, "buyPower": 1000.00}] ```

   * `/api/portfolio/:id/history`
      * `GET`
         * URL Params: id = id of portfolio in database
         * Success Response: Returns list of JSON objects (one object per day the portfolio has existed)
            * *Example*: 
               ```
               [{ "value": 101.43, // net worth of portfolio at the recorded date
                  "day": "2018-02-25", // date of recorded datapoint
                 },...]
               ```
         * Error Response:

      * `POST`
         * Data Params: value
            * *Example*:
               ```
               { "value": 101.43 } // current net worth of portfolio 
               ```
         * Success Response: `200 OK`
         * Error Response:

   *  `/api/portfolio/:id/history/now`
      * `POST`
         * URL params: portfolioId = the id of the portfolio whose value is to be returned
         * Success Response: `200 OK` Returns a JSON object with the most recent portfolio value

   * `/api/portfolio/:portfolioId/value`
      * `GET`
         * URL params: portfolioId = the id of the portfolio whose value is to be returned
         * Success Response: Returns list of JSON objects containing value of portfolio
         * Error Response: 

2. `/api/stock/`
   * `api/stock/:ticker/history/:length`
      * `GET`
         * URL Params: 
            * ticker = symbol of stock to query for
            * length = duration of which to obtain stock history for (supported options are listed below)
               * day = data points returned are separated by 5 min
               * week = data points returned are separated by 15 minutes
               * month = data points returned are separated by a day
               * year = data points returned are separated by a day
               * now = most recent data point is returned
            * *Example* : `api/stock/MSFT/history/month`
         * Success Response: Returns list of JSON objects (one object per data point)
            * Example: 
               ```
               [{ "epochTime": 3, // time of datapoint in milliseconds since 1970
                  "time": "2018-01-23", // date(time) of datapoint (returns **date** for lengths of month and year,  returns **datetime** for lengths of day and week)
                  "price": 12.8200, // price of stock at time of datapoint
                 },...]
               ```
         * Error Response:
            * `400`: Request URL was formatted incorrectly 
            * `404`: 3rd Party Stock Data API failed or ticker is invalid/unsupported

   * `/api/stock/buy/:ticker`
      * `POST`
         * Data Params: shareCount, sharePrice, portfolioId
            * *Example*:
               ```
               { "shareCount": 1, // number of shares the user would like to purchase
	         "sharePrice": 10, // price at which user is purchasing the stock
	         "portfolioId": 1 // id of portfolio in which the purchased stocks will be part of
               }
               ```
         * Success Response: `200 OK`
         * Error Response:
            * `400`: User has insufficient buying power to make the purchase 

   * `/api/stock/sell/:ticker`
      * `POST`
         * Data Params: shareCount, sharePrice, portfolioId
            * *Example*:
               ```
               { "shareCount": 1, // number of shares the user would like to sell
	         "sharePrice": 10, // price at which user is selling the stock
	         "portfolioId": 1 // id of portfolio in which money from the sale will be credited
               }
               ```
         * Success Response: `200 OK`
         * Error Response:
            * `400`: User has insufficient shares to make the sale

3. `/api/user`
   * `POST`
      * Data Params: firstName, lastName, email, password
         * *Example*:
             ```
             { "firstName": "stock", // first name of user
               "lastName": "dog", // last name of user
               "email": "stockdog@gmail.com", // email (must be unique)
               "password": "temp", // password of user (hashed in backend)
             }
              ```
         * Success Response: `200 OK`
         * Error Response:

4. `/api/login`
   * `POST`
      * Data Params: username, password
         * *Example*:
            ```
            { "email": "stockdog@gmail.com", // username is user's email that they registered with
              "password": "temp" 
            }
            ```
         * Success Response: Returns JSON objet of userId and session token
            * *Example* 
               ```
               { "userId": 1, 
                 "token": 409cd6281b5b1f555c0bf3bcb6701cf303e10ec32c5f6ca50ec894674e3f1884
               }
               ```
         * Error Response:
            * `401`: Username does not exist
            * `401`: Password is incorrect
5. `/api/logout`
   * `DELETE`
      * Data Params: userId
         * *Example*:
             ```
            { 
              "userId": 1 // some integer that is in the user database 
            }
            ```
        * Success Response: `200 OK` 
            * Returns Response message stating that token has been removed and user has been logged out

6. `/api/nuke`
   * `POST`
      * Data Params: resetIncrement
         * *Example*:
            ```
            { "resetIncrement": true } // boolean that determines if auto increment is reset to 1 in database
            ```
      * Success Response: `200 OK`
      * Error Response:
      * Notes: Be careful with using this endpoint, it deledtes all data from the database

7. `/api/seed`
   * `POST`
      * Data Params: None
      * Success Response: `200 OK`
      * Error Response:
      * Notes: Run `/api/nuke` before running `/api/seed` every time. This endpoint populates the database with dummy data.

8. `/api/watchlist`
   * `POST`
      * Data Params: portfolioId, ticker
         * *Example*:
            ```
            { "portfolioId": 1, // id of portfolio where ticker should be added to watchlist
              "ticker" : "AMD" // ticker of stock to be added to watchlist
            }
            ```
      * Success Response: `200 OK`
      * Error Response:
         * `400`: Portfolio already has ticker as part of watchlist. Duplicates aren't allowed.
   * `GET`
      * Query Params: portfolioId = id of portfolio to return watchlistItems for
         * *Examples*:
            * `/api/watchlist?portfolioId=3` = returns all watchlist items owned by portfolio with id 3
            * `/api/watchlist` = returns all watchlist items for all portfolios (this is a pretty useless operation and needs to be removed)
      * Success Response: Returns list of JSON objects (one object per item on the portfolio's watchlist)
      * *Example*:
         ```
            [{ "id": 3, // id of watchlist item
               "portfolioId": 4, // id of the portfolio to which the watchlist item belongs to
               "ticker": "BTC" // symbol of stock that the watchlist item tracks
             },...]
         ```
   * `/api/watchlist/:watchlistId`
      * `DELETE`
         * Data Params: None
         * Success Response: `200 OK`
         * Note: This API will always return a `200 OK`. If the requested item to be deleted exists, then the item will be deleted. If it doesn't exist, then nothing will be done.
      

9. `/api/league`
   * `GET`
      * Query Params: inviteCode = inviteCode of league to return information of
         * Examples:
            * /api/league?invite=R3GH13 = returns league info for league with invite code R3GH13
            * /api/portfolio = returns all leagues
      * Success Response: Returns list of JSON objects (one object per league)
      * *Example*:
         ```
            [{ "id": 3, // id of league
               "name": "stockDAWGS" // name of league
               "start": "2018-02-25" // date at which the league begins
               "end": "2018-02-26" // date at which the league ends
               "startPos": 5000.00 // buying power at which all league members begin at
               "inviteCode": 2AB1HW // code used by users to join the league
               "ownerId": 6 // id of user who created the league
             },...]
         ```
      * Error Response: None

   * `POST`
      * Data Params: name, start, end, startPos, inviteCode, ownerId
         * *Example*:
            ```
            { "name": "League1", // league name
              "start": "2018-04-20", // start date given in date format
              "end": "2018-05-20", // could also be null
              "startPos": 1000.00, // starting buy power
              "ownerId": 1 // who owns/started the league
            }
            ```
      * Success Response: `200 OK' Returns string of invite code
      * Error Response: None

   * `api/league/:id`
      * `GET`
         * URL Params: id = id of the league
         * Success Response: Returns JSON object representing the league
            * *Example*:
               ```
               { "name": "League1", // league name
                 "start": "2018-04-20", // start date given in date format
                 "end": "2018-05-20", // could also be null
                 "startPos": 1000.00, // starting buy power
                 "ownerId": 1 // who owns/started the league
               }
               ```
         * Error Response: `404`: League does not exist.

   * `api/league/:id/members`
      * `GET`
         * URL Params: id = id of the league whose members are being queried for.
         * Success Response: Returns list of JSON objects (one object per member)
         * *Example*:
           ```
           [{ "name": "memberA" // nickname of league member's portfolio
              "id" : 3 // id of league member's portfolio
              "value" : 300.32 // last calculated value of portfolio
            },...]
           ```
         * Error Response:
            * No members in this league.

10. `/api/transaction`
   * `GET`
      * Query Params:
         * leagueId = id of league of which to return transactions for
         * portfolioId = id of portfolio of which to return transactions for
         * *Examples*:
            * `/api/transaction` = returns all transactions of every portfolio
            * `/api/transaction?portfolioId=2` = returns all transactions of portfolio with id 2
            * `/api/transaction?leagueId=5` = returns all transactions within league of id 5
      * Success Response: Returns list of JSON objects (one object per transaction)
      * *Example*:
         ```
         [{ "id": 3, // id of transaction
            "sharePrice": 30.15, // price at which individual shares were purchased/sold
            "shareCount": 7, // number of shares were purchased/sold
            "isBuy": 1, // boolean value where 1 means the transaction describes a BUY and 0 means transaction describes a SALE
            "datetime": 2018-02-25, // datetime at which the transaction was performed
            "portfolioId": 2, // id of portfolio to which the transaction belongs to
            "ticker": "MSFT", // ticker of stock which was purchased/sold
            "leagueId": 1, // id of league to which the transaction was a part of
          },...]
         ```
      * Error Response: