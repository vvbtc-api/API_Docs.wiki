<div class="markdown-body">
          <h3>
<a id="user-content-请求说明" class="anchor" href="#%E8%AF%B7%E6%B1%82%E8%AF%B4%E6%98%8E" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd"></path></svg></a>请求说明：</h3>
<p>1.访问地址：<a href="https://api2.vvbtc.com" rel="nofollow">https://api2.vvbtc.com</a></p>
<p>2.签名认证 :目前关于apikey申请和修改，请在“个人中心 - API管理”页面进行相关操作。其中AccessKey为API 访问		        密钥，SecretKey为用户对请求进行签名的密钥（仅申请时可见）。</p>
<p>3.签名方法 :每个API接口的所有请求参数均参与签名，此外，参与签名的参数还有随机字符串（nonceStr）、时间戳（timestamp）、API访问秘钥（accessKey）;将所有参数按照参数名ASCII码顺讯进行排序，通过<code>APISercret</code>使用<code>HmacSHA256</code>协议进行加密，得到签名参数<code>sign</code></p>
<div class="highlight highlight-source-java"><pre>	
	// Java版本签名方法
	public static String sha256_HMAC(SortedMap<String, String> paramMap, String secret) {
        String params = "";

        String firstKey = paramMap.firstKey();
        for (Map.Entry<String, String> entry : paramMap.entrySet()) {
            // 如果是第一个不加&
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
     * sha256_HMAC 加密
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
     * 将加密后的字节数组转成字符串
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

</pre></div>
<p><strong>简要描述：</strong></p>
<ul>
<li>币种列表</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/common/currencys</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>GET</li>
</ul>
<p><strong>参数：</strong></p>
<p>​	无</p>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">data</td>
<td align="left">array</td>
<td>BTC,ETH,LTC...均为系统支持币种名称</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>系统所有交易对</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/common/symbols</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>GET</li>
</ul>
<p><strong>参数：</strong></p>
<p>​	无</p>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">data</td>
<td align="left">array</td>
<td>BBCUSDT,BBQUSDT,BOTETH...均为系统支持的交易对名称</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>单个交易对的最新行情</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/common/getQuote</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>交易对ID</td>
</tr>
<tr>
<td align="left">fromTime</td>
<td align="left">long</td>
<td>起始时间</td>
</tr>
<tr>
<td align="left">toTime</td>
<td align="left">long</td>
<td>截止时间</td>
</tr>
<tr>
<td align="left">open</td>
<td align="left">bigDecimal</td>
<td>开盘价</td>
</tr>
<tr>
<td align="left">high</td>
<td align="left">bigDecimal</td>
<td>最高价</td>
</tr>
<tr>
<td align="left">low</td>
<td align="left">bigDecimal</td>
<td>最低价</td>
</tr>
<tr>
<td align="left">close</td>
<td align="left">bigDecimal</td>
<td>收盘价</td>
</tr>
<tr>
<td align="left">volume</td>
<td align="left">bigDecimal</td>
<td>成交量</td>
</tr>
<tr>
<td align="left">quoteVolume</td>
<td align="left">bigDecimal</td>
<td>成交额</td>
</tr>
<tr>
<td align="left">tradeNum</td>
<td align="left">long</td>
<td>成交数</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>多个交易对最新行情</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/common/getQuotes</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbols</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT,ETHBTC,LTCBTC 注：每个交易对之间用<code>,</code>隔开</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>交易对ID</td>
</tr>
<tr>
<td align="left">fromTime</td>
<td align="left">long</td>
<td>起始时间</td>
</tr>
<tr>
<td align="left">toTime</td>
<td align="left">long</td>
<td>截止时间</td>
</tr>
<tr>
<td align="left">open</td>
<td align="left">bigDecimal</td>
<td>日K线 开盘价</td>
</tr>
<tr>
<td align="left">high</td>
<td align="left">bigDecimal</td>
<td>日K线 最高价</td>
</tr>
<tr>
<td align="left">low</td>
<td align="left">bigDecimal</td>
<td>日K线 最低价</td>
</tr>
<tr>
<td align="left">close</td>
<td align="left">bigDecimal</td>
<td>日K线 收盘价</td>
</tr>
<tr>
<td align="left">volume</td>
<td align="left">bigDecimal</td>
<td>成交量</td>
</tr>
<tr>
<td align="left">quoteVolume</td>
<td align="left">bigDecimal</td>
<td>成交额</td>
</tr>
<tr>
<td align="left">tradeNum</td>
<td align="left">long</td>
<td>成交数</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>单个交易对最新深度</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/market/depth</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>交易对ID</td>
</tr>
<tr>
<td align="left">bids</td>
<td align="left">array</td>
<td>买盘[price(成交价), amount(成交量)], 按price降序</td>
</tr>
<tr>
<td align="left">asks</td>
<td align="left">array</td>
<td>卖盘[price(成交价), amount(成交量)], 按price升序</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>单个交易对最新成交</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/market/trade</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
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
}    </pre></div>
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>交易对ID</td>
</tr>
<tr>
<td align="left">execs</td>
<td align="left">array</td>
<td>成交记录</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">bigDecimal</td>
<td>成交价</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">bigDecimal</td>
<td>成交数量</td>
</tr>
<tr>
<td align="left">takerSide</td>
<td align="left">string</td>
<td>主动成交方向</td>
</tr>
<tr>
<td align="left">time</td>
<td align="left">long</td>
<td>成交时间</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>单个交易对的K线</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/symbol/kline</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT</td>
</tr>
<tr>
<td align="left">tradeBarType</td>
<td align="left">是</td>
<td align="left">string</td>
<td>K线类型 MN1 1分钟，MN5 5分钟，MN15 15 分钟，MN30 30分钟，H1 1小时，H2 2小时，H4 4小时，H6 6小时，H12 12 小时，D1 1天，W1 1周，M1 1月</td>
</tr>
<tr>
<td align="left">limit</td>
<td align="left">是</td>
<td align="left">long</td>
<td>获取数量</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">int</td>
<td>交易对ID</td>
</tr>
<tr>
<td align="left">barId</td>
<td align="left">long</td>
<td>K线ID</td>
</tr>
<tr>
<td align="left">barType</td>
<td align="left">string</td>
<td>K线类型</td>
</tr>
<tr>
<td align="left">id</td>
<td align="left">long</td>
<td>成交数量</td>
</tr>
<tr>
<td align="left">close</td>
<td align="left">bigDecimal</td>
<td>收盘价</td>
</tr>
<tr>
<td align="left">high</td>
<td align="left">bigDecimal</td>
<td>最高价</td>
</tr>
<tr>
<td align="left">low</td>
<td align="left">bigDecimal</td>
<td>最低价</td>
</tr>
<tr>
<td align="left">open</td>
<td align="left">bigDecimal</td>
<td>开盘价</td>
</tr>
<tr>
<td align="left">volume</td>
<td align="left">bigDecimal</td>
<td>成交量</td>
</tr>
<tr>
<td align="left">tradeNum</td>
<td align="left">bigDecimal</td>
<td>成交数</td>
</tr>
<tr>
<td align="left">quoteVolume</td>
<td align="left">bigDecimal</td>
<td>成交额</td>
</tr>
</tbody>
</table>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>查询用户账户余额</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/account/balance</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">nonceStr</td>
<td align="left">是</td>
<td align="left">string</td>
<td>随机字符串</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">是</td>
<td align="left">string</td>
<td>时间戳</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">是</td>
<td align="left">string</td>
<td>VVBTC网站个人中心 APIKey管理中创建的KeyID</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">是</td>
<td align="left">string</td>
<td>所有参数使用ApiSecret加密获得的签名（sign本身不参与签名）</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">id</td>
<td align="left">string</td>
<td>用户ID</td>
</tr>
<tr>
<td align="left">state</td>
<td align="left">string</td>
<td>working：正常 lock：账户被锁定</td>
</tr>
<tr>
<td align="left">balance</td>
<td align="left">bigDecimal</td>
<td>余额</td>
</tr>
<tr>
<td align="left">currency</td>
<td align="left">long</td>
<td>币种</td>
</tr>
<tr>
<td align="left">type</td>
<td align="left">string</td>
<td>trade: 交易余额，frozen: 冻结余额</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>用户当前委托</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/order/orders</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">是</td>
<td align="left">string</td>
<td>随机字符串</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">是</td>
<td align="left">string</td>
<td>时间戳</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">是</td>
<td align="left">string</td>
<td>VVBTC网站个人中心 APIKey管理中创建的KeyID</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">是</td>
<td align="left">string</td>
<td>所有参数使用ApiSecret加密获得的签名（sign本身不参与签名）</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">orderId</td>
<td align="left">long</td>
<td>订单ID</td>
</tr>
<tr>
<td align="left">userId</td>
<td align="left">long</td>
<td>用户ID</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">long</td>
<td>交易对ID</td>
</tr>
<tr>
<td align="left">actionType</td>
<td align="left">string</td>
<td>买卖方向 B - Buy S - Sell</td>
</tr>
<tr>
<td align="left">orderStatus</td>
<td align="left">string</td>
<td>订单状态  S - 已提交 P - 部分成交 F - 全部成交 C - 已撤销 CP - 部分成交已撤销 E - 失败  EP - 部分成交剩余失败 D - 仅用于市价单：没有成交，已经结束  DP - 仅用于市价单：部分成交，已经结束</td>
</tr>
<tr>
<td align="left">orderType</td>
<td align="left">string</td>
<td>订单类型  M -市价单  L - 限价单</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">bigDecimal</td>
<td>下单价格</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">bigDecimal</td>
<td>下单量</td>
</tr>
<tr>
<td align="left">filledSize</td>
<td align="left">bigDecimal</td>
<td>已成交数量</td>
</tr>
<tr>
<td align="left">lastFilledPrice</td>
<td align="left">bigDecimal</td>
<td>最后成交价格</td>
</tr>
<tr>
<td align="left">commission</td>
<td align="left">bigDecimal</td>
<td>累计产生交易手续费</td>
</tr>
<tr>
<td align="left">createdDate</td>
<td align="left">long</td>
<td>下单时间</td>
</tr>
<tr>
<td align="left"><strong>备注</strong></td>
<td align="left"></td>
<td></td>
</tr>
</tbody>
</table>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>用户历史委托</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/order/history/orders</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">是</td>
<td align="left">string</td>
<td>随机字符串</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">是</td>
<td align="left">string</td>
<td>时间戳</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">是</td>
<td align="left">string</td>
<td>VVBTC网站个人中心 APIKey管理中创建的KeyID</td>
</tr>
<tr>
<td align="left">pageNum</td>
<td align="left">是</td>
<td align="left">int</td>
<td>页码</td>
</tr>
<tr>
<td align="left">pageSize</td>
<td align="left">是</td>
<td align="left">int</td>
<td>每页显示条数</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">是</td>
<td align="left">string</td>
<td>所有参数使用ApiSecret加密获得的签名（sign本身不参与签名）</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">orderId</td>
<td align="left">long</td>
<td>订单ID</td>
</tr>
<tr>
<td align="left">userId</td>
<td align="left">long</td>
<td>用户ID</td>
</tr>
<tr>
<td align="left">pairId</td>
<td align="left">long</td>
<td>交易对ID</td>
</tr>
<tr>
<td align="left">actionType</td>
<td align="left">string</td>
<td>买卖方向 B - Buy S - Sell</td>
</tr>
<tr>
<td align="left">orderStatus</td>
<td align="left">string</td>
<td>订单状态  S - 已提交 P - 部分成交 F - 全部成交 C - 已撤销 CP - 部分成交已撤销 E - 失败  EP - 部分成交剩余失败 D - 仅用于市价单：没有成交，已经结束  DP - 仅用于市价单：部分成交，已经结束</td>
</tr>
<tr>
<td align="left">orderType</td>
<td align="left">string</td>
<td>订单类型  M -市价单  L - 限价单</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">bigDecimal</td>
<td>下单价格</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">bigDecimal</td>
<td>下单量</td>
</tr>
<tr>
<td align="left">filledSize</td>
<td align="left">bigDecimal</td>
<td>已成交数量</td>
</tr>
<tr>
<td align="left">lastFilledPrice</td>
<td align="left">bigDecimal</td>
<td>最后成交价格</td>
</tr>
<tr>
<td align="left">commission</td>
<td align="left">bigDecimal</td>
<td>累计产生交易手续费</td>
</tr>
<tr>
<td align="left">createdDate</td>
<td align="left">long</td>
<td>下单时间</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>用户历史成交</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li>
<code> /v1/order/matchresults</code>
<strong>请求方式：</strong>
</li>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT</td>
</tr>
<tr>
<td align="left">fromDate</td>
<td align="left">是</td>
<td align="left">string</td>
<td>起始日期 查询开始日期, 日期格式yyyy-mm-dd</td>
</tr>
<tr>
<td align="left">toDate</td>
<td align="left">是</td>
<td align="left">string</td>
<td>结束日期 查询结束日期, 日期格式yyyy-mm-dd</td>
</tr>
<tr>
<td align="left">from</td>
<td align="left">是</td>
<td align="left">string</td>
<td>查询起始ID （订单成交记录ID）</td>
</tr>
<tr>
<td align="left">direct</td>
<td align="left">是</td>
<td align="left">int</td>
<td>查询方向 （默认值next，成交记录ID由大到小排序） prev 向前  next 向后</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">是</td>
<td align="left">int</td>
<td>查询记录大小 默认值 100 取值范围 &lt;=100</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">是</td>
<td align="left">string</td>
<td>随机字符串</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">是</td>
<td align="left">string</td>
<td>时间戳</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">是</td>
<td align="left">string</td>
<td>VVBTC网站个人中心 APIKey管理中创建的KeyID</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">是</td>
<td align="left">string</td>
<td>所有参数使用ApiSecret加密获得的签名（sign本身不参与签名）</td>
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
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">symbol</td>
<td align="left">string</td>
<td>交易对</td>
</tr>
<tr>
<td align="left">match-id</td>
<td align="left">long</td>
<td>撮合ID</td>
</tr>
<tr>
<td align="left">filled-amount</td>
<td align="left">bigDecimal</td>
<td>成交数量</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">bigDecimal</td>
<td>成交价格</td>
</tr>
<tr>
<td align="left">filled-fees</td>
<td align="left">bigDecimal</td>
<td>成交手续费</td>
</tr>
<tr>
<td align="left">created-at</td>
<td align="left">bigDecimal</td>
<td>成交时间</td>
</tr>
<tr>
<td align="left">id</td>
<td align="left">long</td>
<td>订单成交记录ID</td>
</tr>
<tr>
<td align="left">order-id</td>
<td align="left">long</td>
<td>订单 ID</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>用户下单</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/order/placeOrder</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">symbol</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易对的名称 例如：BTCUSDT</td>
</tr>
<tr>
<td align="left">action</td>
<td align="left">是</td>
<td align="left">string</td>
<td>订单的买卖向操作 <code>B</code> 买 <code>S</code> 卖</td>
</tr>
<tr>
<td align="left">orderType</td>
<td align="left">是</td>
<td align="left">string</td>
<td>订单类型  0 现价单  1 市价单</td>
</tr>
<tr>
<td align="left">price</td>
<td align="left">是</td>
<td align="left">string</td>
<td>价格</td>
</tr>
<tr>
<td align="left">size</td>
<td align="left">是</td>
<td align="left">int</td>
<td>数量</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">是</td>
<td align="left">string</td>
<td>随机字符串</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">是</td>
<td align="left">string</td>
<td>时间戳</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">是</td>
<td align="left">string</td>
<td>VVBTC网站个人中心 APIKey管理中创建的KeyID</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">是</td>
<td align="left">string</td>
<td>所有参数使用ApiSecret加密获得的签名（sign本身不参与签名）</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
<pre><code>{
    "code": "0",
    "msg": "下单成功",
    "data": {
        "orderId": 1130
    }
}
</code></pre>
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
<tr>
<td align="left">orderId</td>
<td align="left">long</td>
<td>订单ID</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>
<p><strong>简要描述：</strong></p>
<ul>
<li>用户撤单</li>
</ul>
<p><strong>请求URL：</strong></p>
<ul>
<li><code>/v1/order/cancelOrder</code></li>
</ul>
<p><strong>请求方式：</strong></p>
<ul>
<li>POST</li>
</ul>
<p><strong>参数：</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">必选</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">orderId</td>
<td align="left">是</td>
<td align="left">string</td>
<td>交易ID</td>
</tr>
<tr>
<td align="left">nonceStr</td>
<td align="left">是</td>
<td align="left">string</td>
<td>随机字符串</td>
</tr>
<tr>
<td align="left">timestamp</td>
<td align="left">是</td>
<td align="left">string</td>
<td>时间戳</td>
</tr>
<tr>
<td align="left">accessKey</td>
<td align="left">是</td>
<td align="left">string</td>
<td>VVBTC网站个人中心 APIKey管理中创建的KeyID</td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">是</td>
<td align="left">string</td>
<td>所有参数使用ApiSecret加密获得的签名（sign本身不参与签名）</td>
</tr>
</tbody>
</table>
<p><strong>返回示例</strong></p>
<pre><code>{
    "code": "0",
    "msg": "撤单成功",
}
</code></pre>
<p><strong>返回参数说明</strong></p>
<table>
<thead>
<tr>
<th align="left">参数名</th>
<th align="left">类型</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">code</td>
<td align="left">string</td>
<td>状态码<br> 0 成功 <br> -1 失败</td>
</tr>
<tr>
<td align="left">msg</td>
<td align="left">string</td>
<td>错误信息</td>
</tr>
</tbody>
</table>
<p><strong>备注</strong></p>
<ul>
<li>更多返回错误代码请看首页的错误代码描述</li>
</ul>