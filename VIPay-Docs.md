# API 文档


![](https://github.com/VIPaycool/VIPay/blob/main/ViLogo.jpg)

**特别说明1** : 开户后默认为测试环境，需登录商户后台绑定谷歌验证器，获取appKey与secret，绑定IP请求白名单

**特别说明2** : 测试环境下商户可以在后台手动模拟代收代付回调，测试完毕后需联系我司工作人员调整为生成环境

**特别说明2** : Vipay回调IP：8.222.252.153，如有需求请加白

## 验签说明

1.您需要按升序对所有参数进行排序，并添加“&”符号作为分隔符( **去除值为空字段，为空字段不参与签名** ),将secret拼接在字符串最后

输出如下：
```
appKey=88888888&callbackUrl=www.baidu.com&nonce=12345678&orderAmount=100&orderId=aaa1234&param=123456&skipUrl=www.qq.com&secret=1234567890
```

2.用md5方式加密,32位大写

输出如下：

```
0D20D91A4486A226A1D82AC371CFA6D9
```


## 入款


**接口地址**:`https://api.vipay.cool/api/inr/recharge`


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

## 入款异步通知回调


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求参数**:(请技术大哥一定要注意amount为订单实际到账金额，有可能与订单金额orderAmount不一致)


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|&emsp;&emsp;amount|实收金额-切记要验证|string||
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

请技术大哥一定要注意amount为订单实际到账金额，有可能与订单金额orderAmount不一致

收到回调，无论订单成功或失败，请立即返回字符串 success ,否则会认为请求失败，将会每间隔3s连续请求3次

```javascript
success
```



## 入款查询

**接口地址**:`https://api.vipay.cool/api/inr/recharge/query`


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


## 出款


**接口地址**:`https://api.vipay.cool/api/inr/payment`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
  "amount": "",
  "appKey": "",
  "callbackUrl": "",
  "account": "",
  "bankCode": "",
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
|bankCode|印度填写ifsc，其他国家填写银行编码（详情见文档尾部）||true|string||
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
## 出款异步通知回调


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


## 出款查询

**接口地址**:`https://api.vipay.cool/api/inr/payment/query`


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







## 余额查询


**接口地址**:`https://api.vipay.cool/api/inr/balance/query`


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

## UTR补单（仅适用于印度）


**接口地址**:`https://api.vipay.cool/api/inr/utr/order`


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


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey | appKey |   | true | string |  
|nonce | 随机字符串,最长不超过16位，注:不得使用重复字符串 |   | true | string |  
|orderId | 商户订单号 |   | true | string |  
|sign | sign |   | true | string |  
|utr | utr |   | true | string|





**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code | 响应状态码 | integer(int32) | 成功1，失败0
|data | 响应对象 | JSONObject | JSONObject
|remark | 补单描述 | string |  
|orderId | 商户订单号 | string |  
|amount | utr金额 | string |  
|status | nrcy:未收到 used:已被上分 rcy:补单成功 stp:账户已停止收款 aumt:金额不匹配 | string |  
|msg | 响应信息 | string|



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
## UTR查询（仅适用于印度）


**接口地址**:`https://api.vipay.cool/api/inr/utr/query`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
 "appKey": "",
  "nonce": "",
  "sign": ""
  "utr": ""
}
```


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey | appKey | query  | true | string |  
|nonce | 随机字符串,最长不超过16位，注:不得使用重复字符串 | query  | true | string |  
|sign | sign | query  | true | string |  
|utr | utr |  query | true | string|





**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code | 响应状态码 | integer(int32) | 成功1，失败0
|data | 响应对象 | JSONObject | JSONObject
|remark | 补单描述 | string |  
|orderId | 商户订单号 | string |  
|amount | utr金额 | string |  
|status | nrcy:未收到 used:已被上分 rcy:补单成功 stp:账户已停止收款 aumt:金额不匹配 | string |  
|msg | 响应信息 | string|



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
## UPI账户查询（仅适用于印度）


**接口地址**:`https://api.vipay.cool/api/inr/upi`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**请求示例**:


```javascript
{
 "appKey": "",
  "nonce": "",
  "sign": ""
  "upi": ""
}
```


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|appKey | appKey | query  | true | string |  
|nonce | 随机字符串,最长不超过16位，注:不得使用重复字符串 | query  | true | string |  
|sign | sign |  query | true | string |  
|upi | upi账户|  query | true | string|





**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code | 响应状态码 | integer(int32) | 成功1，失败0
|data | 响应对象 | JSONObject | JSONObject
|remark | upi账户描述 | string |  
|riskDate | 风控时间，当UPI已风控时，具备该字段 | string |  
|upiStatus | 当归属我方UPI时，具备该字段 0使用中 1已风控 | string |  
|belongStatus | 是否我方UPI 0不是我方UPI，1是我方UPI | string |  
|upi | upi | string |  
|msg | 响应信息 | string|

**响应示例**:
```javascript
{
"code": 1,
	"data": {
		"remark": "该UPI是我方收款账户!请提醒会员请勿保存付款!",
		"riskDate": "2023-05-02 05:05:00",
		"upiStatus": "0",
		"belongStatus": "1",
                "upi": "dragonPayment@upi"
	},
	"msg": ""
}
```
# 印尼银行编码

|	银行	|	银行编码
| -------- | -------- |
|	 BRI	|	002
|	 Mandiri	|	008
|	 BNI	|	009
|	 Danamon	|	011
|	 Permata	|	013
|	 BCA	|	014
|	 Maybank	|	016
|	 Panin	|	019
|	 CIMB Niaga	|	022
|	 CIMB Niaga Syariah	|	022-
|	 UOB	|	023
|	 OCBC NISP	|	028
|	 Citibank	|	031
|	 Artha Graha Internasional	|	037
|	 HSBC	|	041
|	 DBS	|	046
|	 STANDARD CHARTERED	|	050
|	 CAPITAL INDONESIA	|	054
|	 WOORI INDONESIA	|	068
|	 BOC	|	069
|	 MAYAPADA	|	097
|	 BJB	|	110
|	 Jateng	|	113
|	 Jatim	|	114
|	 Aceh	|	116
|	 BPD Nusa Tenggara Barat	|	128
|	 BPD BALI	|	129
|	 Maluku Malut	|	131
|	 BPD Papua	|	132
|	 Muamalat Indonesia	|	147
|	 MESTIKA DHARMA	|	151
|	 Sinarmas	|	153
|	 MASPION INDONESIA	|	157
|	 GANESHA	|	161
|	 ICBC	|	164
|	 QNB INDONESIA	|	167
|	 Maybank Syariah	|	200
|	 WOORI SAUDARA	|	212
|	 BTPN	|	213
|	 Jabar Banten Syariah	|	425
|	 Mega	|	426
|	 Syariah Indonesia	|	451
|	 JASA JAKARTA	|	472
|	 Hana	|	484
|	 Neo Commerce	|	490
|	 DIGITAL BCA	|	501
|	 Nationalnobu	|	503
|	 MEGA SYARIAH	|	506
|	 INA PERDANA	|	513
|	 Sahabat Sampoerna	|	523
|	 Seabank Indonesia	|	535
|	 BCA Syariah	|	536
|	 Jago	|	542
|	 Hibank	|	553
|	 INDEX SELINDO	|	555
|	 VICTORIA INTERNATIONAL	|	566
|	 CTBC INDONESIA	|	949
|	 Commonwealth	|	950
|	 DANA	|	 DANA
|	 GOPAY	|	 GOPAY
|	 LINKAJA	|	 LINKAJA
|	 OVO	|	 OVO
|	 SHOPEEPAY	|	 SHOPEEPAY

# 尼日利亚银行编码
|	银行	|	银行编码
| -------- | -------- |
|	Access Bank	|	NG0009
|	Access Bank (Diamond)	|	NG0010
|	Ecobank Nigeria	|	NG0073
|	Fidelity Bank	|	NG0095
|	First Bank of Nigeria	|	NG0101
|	First City Monument Bank	|	NG0102
|	Globus Bank	|	NG0117
|	Guaranty Trust Bank	|	NG0126
|	Heritage Bank	|	NG0133
|	Jaiz Bank	|	NG0148
|	Keystone Bank	|	NG0154
|	Kuda Bank	|	NG0156
|	One Finance	|	NG0204
|	Opay	|	NG0208
|	PalmPay	|	NG0210
|	Parallex Bank	|	NG0220
|	Polaris Bank	|	NG0223
|	Providus Bank	|	NG0242
|	Stanbic IBTC Bank	|	NG0243
|	Standard Chartered Bank	|	NG0245
|	Sterling Bank	|	NG0248
|	Suntrust Bank	|	NG0250
|	Sparkle Microfinance Bank	|	NG0251
|	TAJ Bank	|	NG0251
|	TCF	|	NG0252
|	TITAN TRUST BANK 	|	NG0256
|	Union Bank of Nigeria	|	NG0267
|	United Bank For Africa	|	NG0268
|	Unity Bank	|	NG0269
|	VFD Microfinance Bank	|	NG0272
|	Wema Bank	|	NG0277
|	Zenith Bank	|	NG0283


