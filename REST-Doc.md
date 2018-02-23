# Welcome to the REST Doc

> The aim of this document is to outline the different endpoints of our REST API and how to interact with them. The sections below are divided first by the endpoint, then the different methods available.

1. `/api/portfolio`
   * `/api/portfolio/:id`
      * `GET`
         * URL Params: id = id of portfolio in database
         * Success Response: Returns list of JSON objects (one object per every ticker owned by portfolio)
            * *Example*: 
               ```
               [{"shareCount": 3, // number of shares owned by portfolio
                 "ticker": "AMD", // ticker of stock symbol described by json object
                 "buyPower": 499.45, // user's remaining buying power (money not invested in any stock)
                 "avgCost": 100 // average cost of which this stock was purchased
                 },...]
               ```
         * Error Response:

      * `POST`
         * Data Params: buyPower, userId
            * *Example*:
               ```
               [{"userId": 1, // id of user this portfolio belongs to
                 "buyPower": 600, // value in dollars of the portfolio's initial worth
                 },...]
               ```
         * Success Response: `200 OK`
         * Error Response:

2. `/api/stock/`
   * `api/stock/:ticker/history/:length`
      * GET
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
            * 400: Request URL was formatted incorrectly 
            * 404: 3rd Party Stock Data API failed or ticker is invalid/unsupported

   