 <h3>
<a id="user-content-vvbtc-api-document" class="anchor" href="#vvbtc-api-document" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" ></path></svg></a>VVBTC API document：</h3>
<p>1.<strong>Access address:</strong> <a href="https://api2.vvbtc.com" rel="nofollow">https://api2.vvbtc.com</a></p>
<p>2.<strong>Signature verification:</strong> For apikey applications and modifications, please do so on the personal center to api management page. Where the AccessKey is the API AccessKey and the SecretKey is the key that the user signs the request (only visible when applying).</p>
<p>3.<strong>Signature method:</strong> all request parameters of each API interface are involved in signing. In addition, parameters of the participating signature including nonceStr, timestamp, and API accessKey. All parameters are sorted by the ASCII code sequence of the parameter name, and encrypted by APISercret using the HmacSHA256 protocol to obtain the signature parameter sign.</p>
<div class="highlight highlight-source-java"><pre>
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
</pre>
</div>
<p><strong>Brief description:</strong></p>
<ul>
<li>Cryptocurrency list</li>
</ul>
<p><strong>The request URL:</strong></p>
<ul>
<li><code>/v1/common/currencys</code></li>
</ul>
<p><strong>Request method:</strong></p>
<ul>
<li>GET</li>
</ul>
<p><strong>Parameters:</strong></p>
<p>​	None</p>
<p><strong>Return the sample</strong></p>
<pre><code> {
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
</code></pre>
<p><strong>Return parameter description</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">Type</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>status code<br> 0 success <br> -1 fail</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">data</td>
<td align="left">array</td>
<td>BTC,ETH,LTC...all Currency names are supported</td>
</tr>
</tbody>
</table>
<p><strong>Note</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>Brief description:</strong></p>
<ul>
<li>Single trading pair on the latest market</li>
</ul>
<p><strong>The request URL:</strong></p>
<ul>
<li><code>/v1/common/symbols</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>GET</li>
</ul>
<p><strong>Parameters：</strong></p>
<p>​	None</p>
<p><strong>Return the sample</strong></p>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">data</td>
<td align="left">array</td>
<td>BBCUSDT,BBQUSDT,BOTETH...all trading pairs can be supported</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>The latest quote for single trading pair</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/common/getQuote</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>Trading pair ID</td>
</tr>
<tr>
<td align="left">fromTime</td>
<td align="left">long</td>
<td>Beginning time</td>
</tr>
<tr>
<td align="left">toTime</td>
<td align="left">long</td>
<td>Ending time</td>
</tr>
<tr>
<td align="left">open</td>
<td align="left">bigDecimal</td>
<td>daily candlestick opening quotation</td>
</tr>
<tr>
<td align="left">high</td>
<td align="left">bigDecimal</td>
<td>daily candlestick the maximum price</td>
</tr>
<tr>
<td align="left">low</td>
<td align="left">bigDecimal</td>
<td>daily candlestick the minimum price</td>
</tr>
<tr>
<td align="left">close</td>
<td align="left">bigDecimal</td>
<td>daily candlestickclosing price</td>
</tr>
<tr>
<td align="left">volume</td>
<td align="left">bigDecimal</td>
<td>turnover</td>
</tr>
<tr>
<td align="left">quoteVolume</td>
<td align="left">bigDecimal</td>
<td>turnover</td>
</tr>
<tr>
<td align="left">tradeNum</td>
<td align="left">long</td>
<td>fixture number</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>The latest depth of single trading pair</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/common/getQuotes</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbols</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC,ETHBTC,LTCBTC 注：每个Trading pair之间用<code>,</code>隔开</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>Trading pair ID</td>
</tr>
<tr>
<td align="left">fromTime</td>
<td align="left">long</td>
<td>Beginning time</td>
</tr>
<tr>
<td align="left">toTime</td>
<td align="left">long</td>
<td>Ending time</td>
</tr>
<tr>
<td align="left">open</td>
<td align="left">bigDecimal</td>
<td>Kline for one day - The open price</td>
</tr>
<tr>
<td align="left">high</td>
<td align="left">bigDecimal</td>
<td>Kline for one day -the maximum price</td>
</tr>
<tr>
<td align="left">low</td>
<td align="left">bigDecimal</td>
<td>Kline for one day -the minimum price</td>
</tr>
<tr>
<td align="left">close</td>
<td align="left">bigDecimal</td>
<td>Kline for one day--closing price</td>
</tr>
<tr>
<td align="left">volume</td>
<td align="left">bigDecimal</td>
<td>volume of transaction</td>
</tr>
<tr>
<td align="left">quoteVolume</td>
<td align="left">bigDecimal</td>
<td>volume</td>
</tr>
<tr>
<td align="left">tradeNum</td>
<td align="left">long</td>
<td>volume of trading</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>The newest depth of single trading pair</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/market/depth</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>Trading pair ID</td>
</tr>
<tr>
<td align="left">bids</td>
<td align="left">array</td>
<td>Buy price, amount,price down</td>
</tr>
<tr>
<td align="left">asks</td>
<td align="left">array</td>
<td>Sell price, amount, price up</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>The newest depth of single trading pair</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/market/trade</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<div class="highlight highlight-source-java"><pre>{
    <span class="pl-s"><span class="pl-pds">"</span>code<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>msg<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>ok<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>data<span class="pl-pds">"</span></span><span class="pl-k">:</span> {
        <span class="pl-s"><span class="pl-pds">"</span>pairId<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">15</span>,
        <span class="pl-s"><span class="pl-pds">"</span>execs<span class="pl-pds">"</span></span><span class="pl-k">:</span> [
            {
                <span class="pl-s"><span class="pl-pds">"</span>price<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">0.012424</span>,
                <span class="pl-s"><span class="pl-pds">"</span>size<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">0.160776</span>,
                <span class="pl-s"><span class="pl-pds">"</span>takerSide<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>B<span class="pl-pds">"</span></span>,
                <span class="pl-s"><span class="pl-pds">"</span>time<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">1530915770000</span>
            },
            {
                <span class="pl-s"><span class="pl-pds">"</span>price<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">0.012356</span>,
                <span class="pl-s"><span class="pl-pds">"</span>size<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">0.115969</span>,
                <span class="pl-s"><span class="pl-pds">"</span>takerSide<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>S<span class="pl-pds">"</span></span>,
                <span class="pl-s"><span class="pl-pds">"</span>time<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">1530915749000</span>
            },
            {
                <span class="pl-s"><span class="pl-pds">"</span>price<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">0.012436</span>,
                <span class="pl-s"><span class="pl-pds">"</span>size<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">0.181267</span>,
                <span class="pl-s"><span class="pl-pds">"</span>takerSide<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>B<span class="pl-pds">"</span></span>,
                <span class="pl-s"><span class="pl-pds">"</span>time<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-c1">1530915725000</span>
            }
		]
	}
}</pre></div>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>Trading pair ID</td>
</tr>
<tr>
<td align="left">execs</td>
<td align="left">array</td>
<td>record of transaction</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">bigDecimal</td>
<td>closing cost</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">bigDecimal</td>
<td>volume of trade</td>
</tr>
<tr>
<td align="left">takerSide</td>
<td align="left">string</td>
<td>Active direction</td>
</tr>
<tr>
<td align="left">time</td>
<td align="left">long</td>
<td>Turnover time</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>The K line of single trading pair</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/symbol/kline</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC</td>
</tr>
<tr>
<td align="left">tradeBarType</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Kline type <br>MN1 1minute，<br>MN5 5minute，<br>MN15 15minute，<br>MN30 30minute，<br>H1 1hour，<br>H2 2hour，<br>H4 4hour，<br>H6 6hour，<br>H12 12hour，<br>D1 1day，<br>W1 1week，<br>M1 1month</td>
</tr>
<tr>
<td align="left">limit</td>
<td align="left">Yes</td>
<td align="left">long</td>
<td>Acqired quantities</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>Trading pair ID</td>
</tr>
<tr>
<td align="left">barId</td>
<td align="left">long</td>
<td>Kline ID</td>
</tr>
<tr>
<td align="left">barType</td>
<td align="left">string</td>
<td>Kline type</td>
</tr>
<tr>
<td align="left">id</td>
<td align="left">long</td>
<td>volume of trade</td>
</tr>
<tr>
<td align="left">close</td>
<td align="left">bigDecimal</td>
<td>closing price</td>
</tr>
<tr>
<td align="left">high</td>
<td align="left">bigDecimal</td>
<td>the maximum price</td>
</tr>
<tr>
<td align="left">low</td>
<td align="left">bigDecimal</td>
<td>the minimum price</td>
</tr>
<tr>
<td align="left">open</td>
<td align="left">bigDecimal</td>
<td>Beginning time</td>
</tr>
<tr>
<td align="left">volume</td>
<td align="left">bigDecimal</td>
<td>Volume quantities</td>
</tr>
<tr>
<td align="left">tradeNum</td>
<td align="left">bigDecimal</td>
<td>volume of trading</td>
</tr>
<tr>
<td align="left">quoteVolume</td>
<td align="left">bigDecimal</td>
<td>amount</td>
</tr>
</tbody>
</table>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>Brief description：</strong></p>
<ul>
<li>Check the balance of account</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/account/balance</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">nonceStr</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>random string</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>timestamp</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Create KeyID by Personal center APIKey management from VVBTC website</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself）</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">id</td>
<td align="left">string</td>
<td>user ID</td>
</tr>
<tr>
<td align="left">state</td>
<td align="left">string</td>
<td>working：normal lock：Account locked</td>
</tr>
<tr>
<td align="left">balance</td>
<td align="left">bigDecimal</td>
<td>balance</td>
</tr>
<tr>
<td align="left">currency</td>
<td align="left">long</td>
<td>currency</td>
</tr>
<tr>
<td align="left">type</td>
<td align="left">string</td>
<td>trade: transactions balances，frozen: blocked balances</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>Brief description：</strong></p>
<ul>
<li>User's current delegate</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/order/orders</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>random string</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>timestamp</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Create KeyID by Personal center APIKey management from VVBTC website</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself）</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">orderId</td>
<td align="left">long</td>
<td>order ID</td>
</tr>
<tr>
<td align="left">userId</td>
<td align="left">long</td>
<td>user ID</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">long</td>
<td>trading ID</td>
</tr>
<tr>
<td align="left">actionType</td>
<td align="left">string</td>
<td>trade direction B - Buy S - Sell</td>
</tr>
<tr>
<td align="left">orderStatus</td>
<td align="left">string</td>
<td>order status <br>S - submitted <br>P - Some clinch a deal <br>F - All clinch a deal <br>C - Had withdrawn <br>CP - Some deals have been cancelled <br>E - failure <br>EP - Partial transaction remaining failed <br>D - For market order only：No deal. It's over <br>DP -For market order only :Partial deal, done</td>
</tr>
<tr>
<td align="left">orderType</td>
<td align="left">string</td>
<td>
<br>M -market order <br>L - Limit orders</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">bigDecimal</td>
<td>price</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">bigDecimal</td>
<td>size</td>
</tr>
<tr>
<td align="left">filledSize</td>
<td align="left">bigDecimal</td>
<td>filledSize</td>
</tr>
<tr>
<td align="left">lastFilledPrice</td>
<td align="left">bigDecimal</td>
<td>lastFilledPrice</td>
</tr>
<tr>
<td align="left">commission</td>
<td align="left">bigDecimal</td>
<td>commission</td>
</tr>
<tr>
<td align="left">createdDate</td>
<td align="left">long</td>
<td>createdDate</td>
</tr>
<tr>
<td align="left"><strong>Note:</strong></td>
<td align="left"></td>
<td></td>
</tr>
</tbody>
</table>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>User's current delegate</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/order/history/orders</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>random string</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>timestamp</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Create KeyID by Personal center APIKey management from VVBTC website</td>
</tr>
<tr>
<td align="left">pageNum</td>
<td align="left">Yes</td>
<td align="left">int</td>
<td>page</td>
</tr>
<tr>
<td align="left">pageSize</td>
<td align="left">Yes</td>
<td align="left">int</td>
<td>Number of bars per page</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself）</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">orderId</td>
<td align="left">long</td>
<td>order ID</td>
</tr>
<tr>
<td align="left">userId</td>
<td align="left">long</td>
<td>user ID</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">long</td>
<td>Trading pair ID</td>
</tr>
<tr>
<td align="left">actionType</td>
<td align="left">string</td>
<td>trade direction B - Buy S - Sell</td>
</tr>
<tr>
<td align="left">orderStatus</td>
<td align="left">string</td>
<td>order status <br>S - submitted <br>P - Some clinch a deal <br>F - All clinch a deal <br>C - Had withdrawn <br>CP - Some deals have been cancelled <br>E - failure <br>EP - Partial transaction remaining failed <br>D - For market order only：No deal. It's over <br>DP -For market order only :Partial deal, done</td>
</tr>
<tr>
<td align="left">orderType</td>
<td align="left">string</td>
<td>
<br>M -market order <br>L - Limit orders</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">bigDecimal</td>
<td></td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">bigDecimal</td>
<td></td>
</tr>
<tr>
<td align="left">filledSize</td>
<td align="left">bigDecimal</td>
<td></td>
</tr>
<tr>
<td align="left">lastFilledPrice</td>
<td align="left">bigDecimal</td>
<td></td>
</tr>
<tr>
<td align="left">commission</td>
<td align="left">bigDecimal</td>
<td></td>
</tr>
<tr>
<td align="left">createdDate</td>
<td align="left">long</td>
<td></td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>User's current delegate</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li>
<code> /v1/order/matchresults</code>
<strong>Request method：</strong>
</li>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC</td>
</tr>
<tr>
<td align="left">fromDate</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>start day, pick up startup date: format :yyyy-mm-dd</td>
</tr>
<tr>
<td align="left">toDate</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>ending date,pick up ending date:yyyy-mm-dd</td>
</tr>
<tr>
<td align="left">from</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>pick up startup ID （Order transaction record）</td>
</tr>
<tr>
<td align="left">direct</td>
<td align="left">Yes</td>
<td align="left">int</td>
<td>the search direction （default next，transaction record ID rankfrom big to small） prev forward next backward</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">Yes</td>
<td align="left">int</td>
<td>pick up the size of record default 100 data range &lt;=100</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>random string</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>timestamp</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Create KeyID by Personal center APIKey management from VVBTC website</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself）</td>
</tr>
</tbody>
</table>
<pre><code>{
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
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">symbol</td>
<td align="left">string</td>
<td>Trading pair</td>
</tr>
<tr>
<td align="left">match-id</td>
<td align="left">long</td>
<td>Matching ID</td>
</tr>
<tr>
<td align="left">filled-amount</td>
<td align="left">bigDecimal</td>
<td>volume of trading</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">bigDecimal</td>
<td>transaction price</td>
</tr>
<tr>
<td align="left">filled-fees</td>
<td align="left">bigDecimal</td>
<td>Transaction fee</td>
</tr>
<tr>
<td align="left">created-at</td>
<td align="left">bigDecimal</td>
<td>Turnover time</td>
</tr>
<tr>
<td align="left">id</td>
<td align="left">long</td>
<td>Order transaction recordID</td>
</tr>
<tr>
<td align="left">order-id</td>
<td align="left">long</td>
<td>Order ID</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>User's current delegate</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/order/placeOrder</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Trading pair name,Layout E.g：BTC/USDT,ETH/BTC,LTC/BTC</td>
</tr>
<tr>
<td align="left">action</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>buy and sell order operation B--Buy S--Sell</td>
</tr>
<tr>
<td align="left">orderType</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Order type 0 Current price list 1 market price list</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Price</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">Yes</td>
<td align="left">int</td>
<td>amount</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>random string</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>timestamp</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Create KeyID by Personal center APIKey management from VVBTC website</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself）</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
    "code": "0",
    "msg": "checkout success",
    "data": {
        "orderId": 1130
    }
}
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
<tr>
<td align="left">orderId</td>
<td align="left">long</td>
<td>order ID</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
<p><strong>description：</strong></p>
<ul>
<li>User's current delegate</li>
</ul>
<p><strong>The request URL：</strong></p>
<ul>
<li><code>/v1/order/cancelOrder</code></li>
</ul>
<p><strong>Request method：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>Parameters:</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">forced choice</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">orderId</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Transaction ID</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>random string</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>timestamp</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>Create KeyID by Personal center APIKey management from VVBTC website</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">Yes</td>
<td align="left">string</td>
<td>All parameters are signed using ApiSecret encryption（sign does not participate in the signature itself）</td>
</tr>
</tbody>
</table>
<p><strong>Return the sample</strong></p>
<pre><code>{
    "code": "0",
    "msg": "Successful cancellation of orde",
}
</code></pre>
<p><strong>Retern parameter statement</strong></p>
<table>
<thead>
<tr>
<th align="left">Name of parameter</th>
<th align="left">type</th>
<th>statement</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>Status code<br> 0 success <br> -1 failure</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>Wrong message</td>
</tr>
</tbody>
</table>
<p><strong>Note:</strong></p>
<ul>
<li>For more return error codes, you can see the error code description on the home page.</li>
</ul>
