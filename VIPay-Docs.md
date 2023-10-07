# API 文档




**特别说明** : 纯原生接入无需utr补单查单接口

**需要加白名单** : 请前往商户后台自主添加白名单及获取对接信息

## 验签说明

1.您需要按升序对所有参数进行排序，并添加“&”符号作为分隔符( **去除值为空字段，为空字段不参与签名** )

输出如下：
```
key1=1&key2=usuua&key3=https://www.fasfrt.com/&key4=test123460111&key5=https://pay.asqwwqqwas.com/pay/index.html&key6=12122112
```

2.将secret拼接在字符串最后

输出如下：
```
key1=1&key2=usuua&key3=https://www.fasfrt.com/&key4=test123460111&key5=https://pay.asqwwqqwas.com/pay/index.html&key6=12122112&secret=123123
```

3.用md5方式加密

输出如下：
```
7280f1678b688e0973b5e70b1c8ad423
```

4.将MD5后得值转大写

```
7280F1678B688E0973B5E70B1C8AD423
```


## 余额查询


**接口地址**:`/inr/balance/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "sign": ""
}
```


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||



**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码1|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;balance|商户余额|string||
|&emsp;&emsp;platDate|平台时间|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 1,
	"data": {
		"balance": "100",
		"platDate": ""
	},
	"msg": ""
}
```


## 出款


**接口地址**:`/inr/payment`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "amount": "",
  "appKey": "",
  "callbackUrl": "",
  "account": "",
  "ifsc": "",
  "nonce": "",
  "orderId": "",
  "param": "",
  "personName": "",
  "sign": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|amount|出款金额||true|string||
|appKey|appKey||true|string||
|callbackUrl|回调地址||true|string||
|account|账户||true|string||
|ifsc|ifsc||true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||true|string||
|orderId|商户订单号||true|string||
|param|额外参数||false|string||
|personName|收款人姓名||true|string||
|sign|sign||true|string||




**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;amount|出款金额-字符串传递,避免损失精度|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderId|商户订单号|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 1,
	"data": {
		"amount": "",
		"commission": "",
		"orderId": ""
	},
	"msg": ""
}
```


## 出款查询

**接口地址**:`/inr/payment/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "orderId": "",
  "sign": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||
|orderId|商户订单号|query|true|string||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;amount|出款金额|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;message|失败信息，成功返回success,失败返回失败原因|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;param|额外参数|string||
|&emsp;&emsp;sign|sign|string||
|&emsp;&emsp;utr|utr|string||
|&emsp;&emsp;status|出款状态（0:出款中,1:成功,2:失败）|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"amount": "",
		"commission": "",
		"message": "",
		"orderId": "",
		"param": "",
		"status": "",
	        "utr": ""
	},
	"msg": ""
}
```


## 入款


**接口地址**:`/inr/recharge`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "callbackUrl": "",
  "nonce": "",
  "orderAmount": "",
  "orderId": "",
  "param": "",
  "sign": "",
  "skipUrl": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey||true|string||
|callbackUrl|回调地址||true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||true|string||
|orderAmount|订单金额-字符串传递,避免损失精度||true|string||
|orderId|商户订单号||true|string||
|param|额外参数||false|string||
|sign|sign||true|string||
|skipUrl|跳转地址||true|string||
|timestamp|时间戳(时区:上海时间,单位:毫秒)，每次提交3s内有效||true|string||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;orderAmount|订单金额|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;rechargeUrl|付款地址|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"orderAmount": "",
		"orderId": "",
		"rechargeUrl": ""
	},
	"msg": ""
}
```


## 入款查询

**接口地址**:`/inr/recharge/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "orderId": "",
  "sign": ""
}
```

**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||
|orderId|商户订单号|query|true|string||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;amount|实收金额-处理订单请使用实收金额，订单金额仅供对单使用|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderAmount|订单金额-仅供对单使用|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;param|额外参数|string||
|&emsp;&emsp;sign|sign|string||
|&emsp;&emsp;status|入款状态（0:失败,1:成功）|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"amount": "",
		"commission": "",
		"orderAmount": "",
		"orderId": "",
		"param": "",
		"status": ""
	},
	"msg": ""
}
```


## utr补单


**接口地址**:`/inr/utr/order`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "orderId": "",
  "sign": ""
  "utr": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey||true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串||true|string||
|orderId|商户订单号||true|string||
|sign|sign||true|string||
|utr|utr||true|string||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | ---- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;remark|补单描述|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;amount|utr金额|string||
|&emsp;&emsp;status|nrcy:未收到 used:已被上分 rcy:补单成功 stp:账户已停止收款 aumt:金额不匹配|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"remark": "",
		"orderId": "",
		"amount": "",
		"status": ""
	},
	"msg": ""
}
```


## utr查询


**接口地址**:`/inr/utr/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "sign": "",
  "utr": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||
|utr|utr|query|true|string||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | ---- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;remark|补单描述|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;amount|utr金额|string||
|&emsp;&emsp;status|nrcy:未收到 used:已被上分 rcy:可补单 stp:账户已停止收款|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 1,
	"data": {
		"remark": "",
		"orderId": "",
		"amount": "",
		"status": ""
	},
	"msg": ""
}
```

## upi账户查询


**接口地址**:`/inr/upi`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "appKey": "",
  "nonce": "",
  "sign": "",
  "upi": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey|appKey|query|true|string||
|nonce|随机字符串,最长不超过16位，注:不得使用重复字符串|query|true|string||
|sign|sign|query|true|string||
|upi|upi账户|query|true|string||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | ---- | ----- |----- | 
|code|响应状态码|integer(int32)|成功1，失败0|
|data|响应对象|JSONObject|JSONObject|
|&emsp;&emsp;remark|upi账户描述|string||
|&emsp;&emsp;riskDate|风控时间，当UPI已风控时，具备该字段|string||
|&emsp;&emsp;upiStatus|当归属我方UPI时，具备该字段 0使用中 1已风控|string||
|&emsp;&emsp;belongStatus|是否我方UPI 0不是我方UPI，1是我方UPI|string||
|&emsp;&emsp;upi|upi|string||
|msg|响应信息|string||


**响应示例**:
```javascript
{
	"code": 1,
	"data": {
		"remark": "该UPI是我方收款账户!请提醒会员请勿保存付款!",
		"riskDate": "2023-05-02 05:05:00",
		"upiStatus": "0",
		"belongStatus": "1",
                "upi": "VipPayment@upi"
	},
	"msg": ""
}
```


## 出款回调


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|&emsp;&emsp;amount|出款金额|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;message|失败信息，成功返回success,失败返回失败原因|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;param|额外参数|string||
|&emsp;&emsp;sign|sign|string||
|&emsp;&emsp;utr|出款utr|string||
|&emsp;&emsp;status|出款状态（0:出款中,1:成功,2:失败）|string||



**请求示例**:
```javascript
{
        "amount": "",
	"commission": "",
	"message": "",
	"orderId": "",
	"param": "",
	"sign": "",
	"utr": "",
	"status": ""
}
```

**响应示例**:

收到回调，无论订单成功或失败，请立即返回字符串 success ,否则会认为请求失败，将会每间隔3s连续请求3次

```javascript
success
```


## 入款回调


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|&emsp;&emsp;amount|实收金额-处理订单请使用实收金额，订单金额仅供对单使用|string||
|&emsp;&emsp;commission|手续费|string||
|&emsp;&emsp;orderAmount|订单金额-仅供对单使用|string||
|&emsp;&emsp;orderId|商户订单号|string||
|&emsp;&emsp;param|额外参数|string||
|&emsp;&emsp;sign|sign|string||
|&emsp;&emsp;status|入款状态（0:失败,1:成功）|string||


**请求示例**:
```javascript
{
                "amount": "",
		"commission": "",
		"orderAmount": "",
		"orderId": "",
		"param": "",
		"sign": "",
		"status": ""
}
```


**响应示例**:

收到回调，无论订单成功或失败，请立即返回字符串 success ,否则会认为请求失败，将会每间隔3s连续请求3次

```javascript
success
```