

### VVBTC API document：

1.**Access address:** https://api2.vvbtc.com

https://github.com/vvbtc-exchange/API_Docs/wiki

2.**Signature verification:** For apikey applications and modifications, please do so on the personal center to api management page. Where the AccessKey is the API AccessKey and the SecretKey is the key that the user signs the request (only visible when applying).

3.**Signature method:** all request parameters of each API interface are involved in signing. In addition, parameters of the participating signature including nonceStr, timestamp, and API accessKey. All parameters are sorted by the ASCII code sequence of the parameter name, and encrypted by APISercret using the HmacSHA256 protocol to obtain the signature parameter sign.

```java
// Java signature method
public static String sha256_HMAC(SortedMap<String, String> paramMap, String secret) {
    String params = "";

    String firstKey = paramMap.firstKey();
    for (Map.Entry<String, String> entry : paramMap.entrySet()) {
        // if first one do not add &
        String key = entry.getKey();
        String value = entry.getValue();
        if (!firstKey.equals(key)) {
            params += "&";

        }
        params += key + "=" + value;
    }

    return sha256_HMAC(params, secret);
}

/**
 * sha256_HMAC encryption
 */
public static String sha256_HMAC(String param, String secret) {

    String hash = "";

    try {
        Mac sha256_HMAC = Mac.getInstance("HmacSHA256");

        SecretKeySpec secret_key = new SecretKeySpec(secret.getBytes(), "HmacSHA256");

        sha256_HMAC.init(secret_key);

        byte[] bytes = sha256_HMAC.doFinal(param.getBytes());
        hash = byteArrayToHexString(bytes);
    } catch (Exception e) {
        System.out.println("Error HmacSHA256 ===========" + e.getMessage());
    }
    return hash;
}

/**
 * Converts the encrypted byte array into a string
 */
private static String byteArrayToHexString(byte[] b) {
    StringBuilder hs = new StringBuilder();
    String stmp;
    for (int n = 0; b != null && n < b.length; n++) {
        stmp = Integer.toHexString(b[n] & 0XFF);
        if (stmp.length() == 1)
            hs.append('0');
        hs.append(stmp);
    }
    return hs.toString().toLowerCase();
}
```



**Brief description:**

- Cryptocurrency list

**The request URL:**
- ` /v1/common/currencys `

**Request method:**
- GET

**Parameters:**

​	None


 **Return the sample**
```
 {
    "code": "0",
    "msg": "ok",
    "data": [
        "BTC",
        "ETH",
        "LTC",
        "ETC",
        "EOS",
        "HSR",
        "QTUM",
        "BOT",
        "USDT",
        "CNY",
        "BBC",
        "BBQ",
        "BTCC",
        "VSET",
        "NED"
    ]
}
```
 **Return parameter description**

| Name of parameter | Type   | description                               |
| :----- | :----- | ---------------------------------- |
| code   | string | status code<br> 0 success <br> -1 fail     |
| msg    | string | Wrong message                           |
| data   | array  | BTC,ETH,LTC...all Currency names are supported |

 **Note**

- For more return error codes, you can see the error code description on the home page.







**Brief description:**

- Single trading pair on the latest market

**The request URL:**
- ` /v1/common/symbols `

**Request method：**
- GET

**Parameters：**

​	None


 **Return the sample**
```
{
    "code": "0",
    "msg": "ok",
    "data": [
        "BBCUSDT",
        "BBQUSDT",
        "BOTETH",
        "BOTUSDT",
        "BTCUSDT",
        "EOSETH",
        "EOSUSDT",
        "ETCUSDT",
        "ETHBTC",
        "ETHUSDT",
        "HSRETH",
        "HSRUSDT",
        "LTCBTC",
        "LTCUSDT",
        "NEDUSDT",
        "QTUMETH",
        "QTUMUSDT",
        "QUTMBTC",
        "VSETUSDT"
    ]
}
```
 **Retern parameter statement**

| Name of parameter | type   | statement                                              |
| :----- | :----- | ------------------------------------------------- |
| code   | string | Status code<br> 0 success <br> -1 failure                    |
| msg    | string | Wrong message                                          |
| data   | array  | BBCUSDT,BBQUSDT,BOTETH...all trading pairs can be supported |

 **Note:**

- For more return error codes, you can see the error code description on the home page.





**description：**

- The latest quote for single trading pair

**The request URL：**
- ` /v1/common/getQuote `

**Request method：**
- POST

**Parameters:**

| Name of parameter | forced choice | type   | statement                       |
| :----- | :--- | :----- | -------------------------- |
| symbol | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC |

 **Return the sample**
```
{
    "code": "0",
    "msg": "ok",
    "data": {
        "pairId": 1,
        "fromTime": 1532929801000,
        "toTime": 1533016200000,
        "open": 8183.17,
        "high": 8200,
        "low": 7865.94,
        "close": 8131.99,
        "volume": 5941.848153,
        "quoteVolume": 48133069.17140592,
        "tradeNum": 5703
    }
}
```
 **Retern parameter statement**

| Name of parameter      | type       | statement                           |
| :---------- | :--------- | ------------------------------ |
| code        | string     | Status code<br> 0 success <br> -1 failure |
| msg         | string     | Wrong message                       |
| pairId      | int        | Trading pair ID                       |
| fromTime    | long       | Beginning time                       |
| toTime      | long       | Ending time                       |
| open        | bigDecimal | daily candlestick opening quotation                         |
| high        | bigDecimal | daily candlestick the maximum price                        |
| low         | bigDecimal | daily candlestick the minimum price                         |
| close       | bigDecimal | daily candlestickclosing price                        |
| volume      | bigDecimal | turnover                         |
| quoteVolume | bigDecimal | turnover                         |
| tradeNum    | long       | fixture number                         |

 **Note:**

- For more return error codes, you can see the error code description on the home page.







**description：**

- The latest depth of single trading pair

**The request URL：**
- ` /v1/common/getQuotes `

**Request method：**
- POST

**Parameters:**

| Name of parameter  | forced choice | type   | statement                                                         |
| :------ | :--- | :----- | ------------------------------------------------------------ |
| symbols | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC,ETHBTC,LTCBTC 注：每个Trading pair之间用`,`隔开 |

 **Return the sample**
```
{
    "code": "0",
    "msg": "ok",
    "data": {
        "1": {
            "pairId": 1,
            "fromTime": 1532929801000,
            "toTime": 1533016200000,
            "open": 8183.17,
            "high": 8200,
            "low": 7865.94,
            "close": 8131.99,
            "volume": 5941.848153,
            "quoteVolume": 48133069.17140592,
            "tradeNum": 5703
        },
        "9": {
            "pairId": 9,
            "fromTime": 1532374021000,
            "toTime": 1532460420000,
            "open": 0.07190201,
            "high": 0.07190201,
            "low": 0.057098,
            "close": 0.057725,
            "volume": 8708.08697673,
            "quoteVolume": 505.64043215,
            "tradeNum": 2011
        },
        "11": {
            "pairId": 11,
            "fromTime": 1532929801000,
            "toTime": 1533016200000,
            "open": 0.010263,
            "high": 0.010284,
            "low": 0.00999,
            "close": 0.010041,
            "volume": 37697.913226,
            "quoteVolume": 382.77739298,
            "tradeNum": 5690
        }
    }
}
```
 **Retern parameter statement**

| Name of parameter      | type       | statement                           |
| :---------- | :--------- | ------------------------------ |
| code        | string     | Status code<br> 0 success <br> -1 failure |
| msg         | string     | Wrong message                       |
| pairId      | int        | Trading pair ID                       |
| fromTime    | long       | Beginning time                       |
| toTime      | long       | Ending time                       |
| open        | bigDecimal | Kline for one day - The open price                   |
| high        | bigDecimal | Kline for one day -the maximum price                   |
| low         | bigDecimal | Kline for one day -the minimum price                   |
| close       | bigDecimal | Kline for one day--closing price                   |
| volume      | bigDecimal | volume of transaction                         |
| quoteVolume | bigDecimal | volume                         |
| tradeNum    | long       | volume of trading                         |

 **Note:**

- For more return error codes, you can see the error code description on the home page.





**description：**

- The newest depth of single trading pair

**The request URL：**
- ` /v1/market/depth `

**Request method：**
- POST

**Parameters:**

| Name of parameter | forced choice | type   | statement                       |
| :----- | :--- | :----- | -------------------------- |
| symbol | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC |

 **Return the sample**
```
{
    "code": "0",
    "msg": "ok",
    "data": {
        "pairId": 15,
        "bids": [
            [
                0.011448,
                5.485
            ],
            [
                0.011443,
                3.80395
            ],
            [
                0.011434,
                2.2
            ],
            [
                0.011384,
                57.55
            ],
            [
                0.011383,
                75
            ],
            [
                0.011382,
                58.913
            ],
            [
                0.011381,
                85.4185
            ],
            [
                0.011379,
                27
            ],
            [
                0.011319,
                293.3
            ],
            [
                0.011318,
                21.38945
            ]
        ],
        "asks": [
            [
                0.011487,
                4.515
            ],
            [
                0.011492,
                16.4316
            ],
            [
                0.0115,
                90
            ],
            [
                0.011502,
                45
            ],
            [
                0.011548,
                21.17745
            ],
            [
                0.011597,
                0.76035
            ],
            [
                0.011632,
                0.00045
            ],
            [
                0.011656,
                2.24085
            ],
            [
                0.011697,
                1.3615
            ],
            [
                0.011712,
                1.42045
            ]
        ]
    }
}
```
 **Retern parameter statement**

| Name of parameter | type   | statement                                             |
| :----- | :----- | ------------------------------------------------ |
| code   | string | Status code<br> 0 success <br> -1 failure                   |
| msg    | string | Wrong message                                         |
| pairId | int    | Trading pair ID                                         |
| bids   | array  | Buy price, amount,price down |
| asks   | array  | Sell price, amount, price up |


 **Note:**

- For more return error codes, you can see the error code description on the home page.







**description：**

- The newest depth of single trading pair 

**The request URL：**
- ` /v1/market/trade `

**Request method：**
- POST

**Parameters:**

| Name of parameter | forced choice | type   | statement                       |
| :----- | :--- | :----- | -------------------------- |
| symbol | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC |

 **Return the sample**
``` java
{
    "code": "0",
    "msg": "ok",
    "data": {
        "pairId": 15,
        "execs": [
            {
                "price": 0.012424,
                "size": 0.160776,
                "takerSide": "B",
                "time": 1530915770000
            },
            {
                "price": 0.012356,
                "size": 0.115969,
                "takerSide": "S",
                "time": 1530915749000
            },
            {
                "price": 0.012436,
                "size": 0.181267,
                "takerSide": "B",
                "time": 1530915725000
            }
		]
	}
}
```
 **Retern parameter statement**

| Name of parameter    | type       | statement                           |
| :-------- | :--------- | ------------------------------ |
| code      | string     | Status code<br> 0 success <br> -1 failure |
| msg       | string     | Wrong message                       |
| pairId    | int        | Trading pair ID                       |
| execs     | array      | record of transaction                       |
| price     | bigDecimal | closing cost                         |
| size      | bigDecimal | volume of trade                      |
| takerSide | string     | Active direction                   |
| time      | long       | Turnover time                       |


 **Note:**

- For more return error codes, you can see the error code description on the home page.







**description：**

- The K line of single trading pair 

**The request URL：**
- ` /v1/symbol/kline `

**Request method：**
- POST

**Parameters:**

| Name of parameter       | forced choice | type   | statement                                                         |
| :----------- | :--- | :----- | ------------------------------------------------------------ |
| symbol       | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC                                   |
| tradeBarType | Yes   | string | Kline type <br>MN1 1minute，<br>MN5 5minute，<br>MN15 15minute，<br>MN30 30minute，<br>H1 1hour，<br>H2 2hour，<br>H4 4hour，<br>H6 6hour，<br>H12 12hour，<br>D1 1day，<br>W1 1week，<br>M1 1month |
| limit        | Yes   | long   | Acqired quantities                                                     |

 **Return the sample**
```
{
    "code": "0",
    "msg": "ok",
    "data": [
        {
            "barId": 74299,
            "pairId": 15,
            "barType": "MN15",
            "id": 201807070615,
            "close": 0.012424,
            "high": 0.01246,
            "low": 0.012351,
            "open": 0.012415,
            "volume": 56.672738,
            "tradeNum": 24,
            "quoteVolume": 0.70125715,
            "takerBuyQuoteVolume": 36.23527248,
            "takerBuyAssetVolume": 36.233275,
            "createdDate": 1530915312000,
            "updatedDate": 1530915770000
        },
        {
            "barId": 74006,
            "pairId": 15,
            "barType": "MN15",
            "id": 201807070600,
            "close": 0.012415,
            "high": 0.01253,
            "low": 0.012415,
            "open": 0.012473,
            "volume": 17.499743,
            "tradeNum": 53,
            "quoteVolume": 0.2178197,
            "takerBuyQuoteVolume": 9.54962216,
            "takerBuyAssetVolume": 9.54902,
            "createdDate": 1530914400000,
            "updatedDate": 1530915298000
        }
        ...
    ]
}
```
 **Retern parameter statement**

| Name of parameter      | type       | statement                           |
| :---------- | :--------- | ------------------------------ |
| code        | string     | Status code<br> 0 success <br> -1 failure |
| msg         | string     | Wrong message                       |
| pairId      | int        | Trading pair ID                       |
| barId       | long       | Kline ID                          |
| barType     | string     | Kline type                        |
| id          | long       | volume of trade                       |
| close       | bigDecimal | closing price                         |
| high        | bigDecimal | the maximum price                         |
| low         | bigDecimal | the minimum price                         |
| open        | bigDecimal | Beginning time                         |
| volume      | bigDecimal | Volume quantities                         |
| tradeNum    | bigDecimal | volume of trading                         |
| quoteVolume | bigDecimal | amount                         |

- For more return error codes, you can see the error code description on the home page.







**Brief description：**

- Check the balance of account

**The request URL：**
- ` /v1/account/balance `

**Request method：**
- POST

**Parameters:**

| Name of parameter    | forced choice | type   | statement                                                      |
| :-------- | :--- | :----- | --------------------------------------------------------- |
| nonceStr  | Yes   | string | random string                                                |
| timestamp | Yes   | string | timestamp                                                    |
| accessKey | Yes   | string | Create KeyID by Personal center APIKey management from VVBTC website                |
| sign      | Yes   | string | All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself） |

 **Return the sample**
```
{
    "code": "0",
    "msg": "ok",
    "data": {
        "id": "1",
        "state": "working",
        "list": [
            {
                "balance": 100000951.70759641,
                "currency": "BTC",
                "type": "trade"
            },
            {
                "balance": 0,
                "currency": "BTC",
                "type": "frozen"
            },
            {
                "balance": 99999866.4135881,
                "currency": "ETH",
                "type": "trade"
            }
            ...
        ]
    }
}
```
 **Retern parameter statement**

| Name of parameter   | type       | statement                              |
| :------- | :--------- | --------------------------------- |
| code     | string     | Status code<br> 0 success <br> -1 failure    |
| msg      | string     | Wrong message                          |
| id       | string     |  user ID                            |
| state    | string     | working：normal lock：Account locked    |
| balance  | bigDecimal | balance                              |
| currency | long       | currency                              |
| type     | string     | trade: transactions balances，frozen: blocked balances |



 **Note:**

- For more return error codes, you can see the error code description on the home page.







**Brief description：**

- User's current delegate

**The request URL：**
- ` /v1/order/orders `

**Request method：**
- POST

**Parameters:**

| Name of parameter    | forced choice | type   | statement                                                      |
| :-------- | :--- | :----- | --------------------------------------------------------- |
| symbol    | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC                                |
| nonceStr  | Yes   | string | random string                                                |
| timestamp | Yes   | string | timestamp                                                    |
| accessKey | Yes   | string | Create KeyID by Personal center APIKey management from VVBTC website                |
| sign      | Yes   | string | All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself） |

 **Return the sample**
```
{
    "code": "0",
    "msg": "ok",
    "data":  {
            "orderId": 116,
            "userId": 68,
            "pairId": 1,
            "actionType": "B",
            "orderStatus": "F",
            "orderType": "L",
            "price": 6550.3292,
            "size": 0.1,
            "commission": 0.0002,
            "filledSize": 0.1,
            "lastFilledPrice": 6550.29,
            "createDate": 1530846206000
        }
}
```
 **Retern parameter statement**

| Name of parameter          | type       | statement                                                         |
| :-------------- | :--------- | ------------------------------------------------------------ |
| code            | string     | Status code<br> 0 success <br> -1 failure                               |
| msg             | string     | Wrong message                                                     |
| orderId         | long       | order ID                                                       |
| userId          | long       |  user ID                                                       |
| pairId          | long       | trading ID                                               |
| actionType      | string     | trade direction B - Buy S - Sell                                    |
| orderStatus     | string     | order status <br>S - submitted <br>P - Some clinch a deal <br>F - All clinch a deal <br>C - Had withdrawn <br>CP - Some deals have been cancelled <br>E - failure <br>EP - Partial transaction remaining failed <br>D - For market order only：No deal. It's over <br>DP -For market order only :Partial deal, done |
| orderType       | string     | <br>M -market order <br>L - Limit orders                              |
| price           | bigDecimal | price                                                     |
| size            | bigDecimal | size                                                       |
| filledSize      | bigDecimal | filledSize                                                   |
| lastFilledPrice | bigDecimal | lastFilledPrice                                                 |
| commission      | bigDecimal | commission                                           |
| createdDate     | long       | createdDate                                                     |
 **Note:**

- For more return error codes, you can see the error code description on the home page.









**description：**

- User's current delegate

**The request URL：**
- ` /v1/order/history/orders `

**Request method：**
- POST

**Parameters:**

| Name of parameter    | forced choice | type   | statement                                                      |
| :-------- | :--- | :----- | --------------------------------------------------------- |
| symbol    | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC                                |
| nonceStr  | Yes   | string |  random string                                                |
| timestamp | Yes   | string | timestamp                                                    |
| accessKey | Yes   | string | Create KeyID by Personal center APIKey management from VVBTC website                 |
| pageNum   | Yes   | int    | page                                                      |
| pageSize  | Yes   | int    | Number of bars per page                                              |
| sign      | Yes   | string | All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself） |

 **Return the sample**
```
{
    "code": "0",
    "msg": "ok",
    "data": [
        {
            "orderId": 116,
            "userId": 68,
            "pairId": 1,
            "actionType": "B",
            "orderStatus": "F",
            "orderType": "L",
            "price": 6550.3292,
            "size": 0.1,
            "commission": 0.0002,
            "filledSize": 0.1,
            "lastFilledPrice": 6550.29,
            "createDate": 1530846206000
        },
        {
            "orderId": 118,
            "userId": 68,
            "pairId": 1,
            "actionType": "B",
            "orderStatus": "DP",
            "orderType": "M",
            "price": null,
            "size": 0.1,
            "commission": 0.00010534,
            "filledSize": 0.0526682,
            "lastFilledPrice": 6549.98,
            "createDate": 1530846325000
        }
    ]
}
```
 **Retern parameter statement**

| Name of parameter          | type       | statement                                                         |
| :-------------- | :--------- | ------------------------------------------------------------ |
| code            | string     | Status code<br> 0 success <br> -1 failure                               |
| msg             | string     | Wrong message                                                     |
| orderId         | long       | order ID                                                       |
| userId          | long       |  user ID                                                       |
| pairId          | long       | Trading pair ID                                                     |
| actionType      | string     | trade direction B - Buy S - Sell                                    |
| orderStatus     | string     | order status <br>S - submitted <br>P - Some clinch a deal <br>F - All clinch a deal <br>C - Had withdrawn <br>CP - Some deals have been cancelled <br>E - failure <br>EP - Partial transaction remaining failed <br>D - For market order only：No deal. It's over <br>DP -For market order only :Partial deal, done  |
| orderType       | string     | <br>M -market order <br>L - Limit orders                               |
| price           | bigDecimal |                                                      |
| size            | bigDecimal |                                                        |
| filledSize      | bigDecimal |                                                    |
| lastFilledPrice | bigDecimal |                                                  |
| commission      | bigDecimal |                                            |
| createdDate     | long       |                                                      |

 **Note:**

- For more return error codes, you can see the error code description on the home page.





**description：**

- User's current delegate

**The request URL：**
- ` /v1/order/matchresults`
**Request method：**
- POST

**Parameters:**

| Name of parameter    | forced choice | type   | statement                                                         |
| :-------- | :--- | :----- | ------------------------------------------------------------ |
| symbol    | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC                                   |
| fromDate  | Yes   | string | start day, pick up startup date: format :yyyy-mm-dd                  |
| toDate    | Yes   | string | ending date,pick up ending date:yyyy-mm-dd                |
| from      | Yes   | string | pick up startup ID （Order transaction record）                                |
| direct    | Yes   | int    | the search direction （default next，transaction record ID rankfrom big to small） prev forward next backward |
| size      | Yes   | int    | pick up the size of record default 100 data range <=100                      |
| nonceStr  | Yes   | string |  random string                                                   |
| timestamp | Yes   | string | timestamp                                                       |
| accessKey | Yes   | string | Create KeyID by Personal center APIKey management from VVBTC website                    |
| sign      | Yes   | string | All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself）    |

```
{
    "code": "0",
    "msg": "ok",
    "data": [
        {
            "symbol": "BTCUSDT",
            "match-id": 250019,
            "filled-amount": 0.1,
            "price": 6550.29,
            "filled-fees": 0.0002,
            "created-at": 1530846206000,
            "id": 125,
            "order-id": 116
        },
        {
            "symbol": "BTCUSDT",
            "match-id": 250111,
            "filled-amount": 0.0049,
            "price": 6549.19,
            "filled-fees": 0.0000098,
            "created-at": 1530846325000,
            "id": 127,
            "order-id": 118
        }
	]
}
```
 **Retern parameter statement**

| Name of parameter        | type       | statement                           |
| :------------ | :--------- | ------------------------------ |
| code          | string     | Status code<br> 0 success <br> -1 failure |
| msg           | string     | Wrong message                       |
| symbol        | string     | Trading pair                         |
| match-id      | long       | Matching ID                         |
| filled-amount | bigDecimal | volume of trading                       |
| price         | bigDecimal | transaction price                      |
| filled-fees   | bigDecimal | Transaction fee                     |
| created-at    | bigDecimal | Turnover time                        |
| id            | long       | Order transaction recordID                 |
| order-id      | long       | Order ID                        |

 **Note:**

- For more return error codes, you can see the error code description on the home page.









**description：**

- User's current delegate

**The request URL：**
- ` /v1/order/placeOrder `

**Request method：**
- POST

**Parameters:**

| Name of parameter    | forced choice | type   | statement                                                      |
| :-------- | :--- | :----- | --------------------------------------------------------- |
| symbol    | Yes   | string | Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC                                |
| action    | Yes   | string | buy and sell order operation B--Buy S--Sell                          |
| orderType | Yes   | string | Order type 0 Current price list 1 market price list                    |
| price     | Yes   | string | Price                                                      |
| size      | Yes   | int    | amount                                                      |
| nonceStr  | Yes   | string |  random string                                                |
| timestamp | Yes   | string | timestamp                                                    |
| accessKey | Yes   | string | Create KeyID by Personal center APIKey management from VVBTC website                 |
| sign      | Yes   | string | All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself） |

 **Return the sample**
```
{
    "code": "0",
    "msg": "checkout success",
    "data": {
        "orderId": 1130
    }
}
```
 **Retern parameter statement**

| Name of parameter  | type   | statement                           |
| :------ | :----- | ------------------------------ |
| code    | string | Status code<br> 0 success <br> -1 failure |
| msg     | string | Wrong message                       |
| orderId | long   | order ID                         |


 **Note:**

- For more return error codes, you can see the error code description on the home page.











**description：**

- User's current delegate

**The request URL：**
- ` /v1/order/cancelOrder `

**Request method：**
- POST

**Parameters:**

| Name of parameter    | forced choice | type   | statement                                                      |
| :-------- | :--- | :----- | --------------------------------------------------------- |
| orderId   | Yes   | string | Transaction ID                                                    |
| nonceStr  | Yes   | string |  random string                                                |
| timestamp | Yes   | string | timestamp                                                    |
| accessKey | Yes   | string | Create KeyID by Personal center APIKey management from VVBTC website                 |
| sign      | Yes   | string | All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself） |

 **Return the sample**
```
{
    "code": "0",
    "msg": "Successful cancellation of orde",
}
```
 **Retern parameter statement**

| Name of parameter | type   | statement                           |
| :----- | :----- | ------------------------------ |
| code   | string | Status code<br> 0 success <br> -1 failure |
| msg    | string | Wrong message                       |


 **Note:**

- For more return error codes, you can see the error code description on the home page.
