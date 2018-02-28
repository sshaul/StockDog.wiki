# Welcome to the REST Doc

> The aim of this document is to outline the different endpoints of our REST API and how to interact with them. The sections below are divided first by the endpoint, then the different methods available.

1. `/api/portfolio`
   * `GET`
      * Query Params: userId = id of user to return portfolios of
         * *Examples*:
            * `/api/portfolio?userId=1` = returns all portfolios owned by user with id 1
            * `/api/portfolio` = returns all portfolios of every user
      * Success Response: Returns list of JSON objects (one object per every portfolio owned by user)
      * *Example*:
            ```
            [{"id": 3, // number of shares owned by portfolio
              "buyPower": 499.45, // portfolio's remaining buying power (money not invested in any stock)
              "userId": 100 // id of user who owns the portfolio
              },...]
            ```
      * Error Response::
   * `/api/portfolio/:id`
      * `GET`
         * URL Params: id = id of portfolio in database
         * Success Response: Returns list of JSON objects (one object per every ticker owned by portfolio)
            * *Example*: 
               ```
               [{"shareCount": 3, // number of shares owned by portfolio
                 "ticker": "AMD", // ticker of stock symbol described by json object
                 "buyPower": 499.45, // portfolio's remaining buying power (money not invested in any stock)
                 "avgCost": 100 // average cost of which this stock was purchased
                 },...]
               ```
         * Error Response:
         * Notes: If a user owns no stocks, a list of one JSON object is returned. It will only have the buying power and no other fields.
            * *Example*:
               ``` [{"shareCount": null, "avgCost": null, "ticker": null, "buyPower": 1000.00}] ```

      * `POST`
         * Data Params: buyPower, userId
            * *Example*:
               ```
               { "userId": 1, // id of user this portfolio belongs to
                 "buyPower": 600, // value in dollars of the portfolio's initial worth
               }
               ```
         * Success Response: `200 OK`
         * Error Response:

   * `/api/portfolio/:id/history`
      * `GET`
         * URL Params: id = id of portfolio in database
         * Success Response: Returns list of JSON objects (one object per day the portfolio has existed)
            * *Example*: 
               ```
               [{"value": 101.43, // net worth of portfolio at the recorded date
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
               [{"epochTime": 3, // time of datapoint in milliseconds since 1970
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
3. `/register/`
   * `POST`
      * Data Params: firstName, lastName, email, password
         * *Example*:
             ```
             { "firstName": "stock", //first name
               "lastName": "dog", //last name
               "email": "stockdog@gmail.com", //any email for account; each email can only have one account
               "password": "temp", //password hashed in backend
              }
              ```
         * Success Response: `200 {}`
         * Error Response:
            * `401`: User already has an account
4. `/user/login`
   * `POST`
      * Data Params: username, password
         * *Example*:
            ```
            { "email": "stockdog@gmail.com", //username is user's email that they registered with
              "password": "temp" 
            }
            ```
         * Success Response: `200 {'userId': id, 'token': token}`
         * Error Response:
            * `401`: Username does not exist
            * `401`: Password is incorrect