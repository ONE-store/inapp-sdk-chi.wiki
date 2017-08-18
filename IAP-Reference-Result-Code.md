# 结果码及信息

## 请求方法返回值

随着新版SDK（v16.xx.xx）的发布，新增了API。
新增API的请求方法返回String。相反已有的API返回Bundle。已有的API和新增API都只提供请求标识符。


**String 返回**

返回以Integer组成的请求标识符。传送结果时包含着相应值。

```{java}

String requestId = mPlugin.sendCommandCheckPurchasability(mRequestCallbackImpl, ProcessType.FOREGROUND_IF_NEEDED, appId, productId);

```

**Bundle 返回**

返回包括以Integer形式请求标识符的Bundle。取得成功时，Bundle里所包含的内容如下。如果遭到失败则传送null。Bundle值是通过各Key来取得。

Bundle 结果码及信息


|结果码|结果信息|备注|
|:-----:|-----|-----|
|0   |Request success| 请求成功|

```{java}

Bundle bundle = mPlugin.sendCommandRequest(param, mRequestCallback);
String requestId = bundle.getString(IapPlugin.EXTRA_REQUEST_ID);

```

<br>

## onResponse 结果码及信息

**关于查询和支付**
> void onResponse(Response response)
>
> void onResponse(IapResponse response)

**关于电子发票验证**
>void onResponse(VerifyReceipt result);



来自于IAP服务器的结果码及信息。如果占据着SDK的页面，部分结果码与信息将直接显示。下面内容记述了所有信息。

**成功代码** 

|结果码|结果信息|备注|
|:-----:|-----|-----|
|0000|已成功查询道具|request_product_info|
|0000|已成功请求验证道具。|request_purchase_history|
|0000|已成功请求确认是否可购买。|check_purchasability|
|0000|已成功取消包月自动支付商品。|change_product_properties - cancel_subscription|
|0000|已成功请求扣除道具。|change_product_properties - subtract_points|

**有效性错误代码**

|结果码|结果信息|
|:-----:|-----|
|1000|必选参数不足。|
|1001|无定义的请求。|
|1002|无必选参数APPID。|
|1003|无必选参数PRODUCTID。|
|1004|无必选参数API_VERSION。|   
|1005|无必选参数IDENTIFIER。|
|1006|无必选参数MDN。|
|1007|无必选参数CARRIER。|
|1008|无必选参数NETWORK_TYPE。|
|1009|无必选参数UACD。|
|1010|无必选参数 IMEI。|
|1011|无必选参数PARAM ACTION。|
|1012|无必选参数 MODEL。|
|1013|Filter req_date长度无效。|
|1014|Filter req_date数据无效。|
|1015|Filter product_price长度无效。|
|1016|Filter product_price数据无效。|
|1017|请求JSON格式无效。|
|1027|无必选参数T会员卡号码。|
|1028|不是有效的MDN。|
|1029|不是有效的MONTH。|

**使用者认证错误代码**

|结果码|结果信息|
|:-----:|-----|
|2001|您不是SK通信的会员。请加入会员后使用。|
|2002|使用预付费手机（PPS）的客户不能支付信息使用费。|
|2003|您的终端设备正处于停机状态。|
|2004|您不是T商店会员。请加入后使用。|
|2005|您未同意个人信息采集条款。|
|2006|您的终端设备尚未注册开发者平台。请注册后使用。|
|2007|已保存个人信息采集同意与否。|
|2008|个人信息采集同意流程失败。请与工作人员联系。|
|2009|您已同意个人信息采集。|
|2010|T商店会员认证失败。| 
|2011|未满19岁的人群不得使用该商品。|
|2012|请通过实名认证后使用。|
|2013|请获得法定监护人同意后使用。|
|2014|终端设备无法使用。|
|2100|您已注册该服务。|
|2101|您是准加入状态的用户。|
|2102|该终端设备无法注册。|
|2013|在当前网络状态下无法购买。|
|2016|SK通信客户认证失败。|
|2107|T商店会员加入失败。请与工作人员联系。|

**购买失败错误**

|结果码|结果信息|
|:-----:|-----|
|3001|无道具购买记录。|
|3002|无查询商品。|
|3003|无商品购买记录。|
|3101|使用部分收费版本不可进行购买。请升级版本后使用。|
|3102|您处于限购状态。|
|3103|您的终端设备信息无效。（IMEI不一致）|
|3104|您的终端设备信息无效。（SIM不一致）|
|3105|ICAS会员信息查询失败。|
|3106|您的终端设备信息无效。（UACD不一致）|
|3107|T商店会员状态查询流程出错。请稍后使用。|
|3108|该商品不是销售中商品，无法进行支付。|
|3109|销售状态查询中出错。请稍后使用。|
|3110|该终端设备不支持部分收费模式。|
|3111|您正在使用永久性单项商品。请到期后使用。|
|3112|您正在使用期间性商品。 请到期后再购买。|
|3113|您有正版切换商品购买记录。|
|3114|正版购买与否查询流程出错。请稍后使用。|
|3115|该包月自动支付商品，只提供给SK通信用户。|
|3116|一个移动应用中，不可购买两个以上包月自动支付商品。|
|3117|您正在使用自动支付商品。 请到期后再购买。|
|3118|该商品已被您取消，以取消当月为准，下月才可重新购买。|
|3119|已超过单个商品的限额50万韩币。请于下月使用。|
|3120|已超过单个应用的每月限额50万韩币。请于下月使用。|
|3121|已超过每月限额50万韩币。请于下月使用。|
|3122|已超过您的套餐限额。详情请与客户中心联系。|
|3123|该商品正处于审核中。|
|3124|由于未设定商品，无法测试。|
|3125|您使用的包月自动支付商品服务即将到期。谢谢您的使用。|
|3126|测试用手机无法支付。|
|3127|已取消包月自动支付商品。|
|3132|无法操作手机支付。请使用T商店中其他支付手段。|
|3133|无法操作手机支付。详情请与MVNO客户中心（114）联系。|
|3201|后付支付金额无效。|
|3202|支付无效。请重新操作。|
|3203|包月自动支付商品只限个人客户购买。|
|3204|T币支付金额无效。|
|3205|Dotory 支付金额无效。|
|3206|OK cashback支付金额无效。|
|3207|CULTURE LAND 支付金额无效。|
|3208|CULTURE LAND 支付金额无效。|
|3209|PayPin金额无效。|
|3210|无交易TID。请重新操作。|
|3211|交易已经完毕。|

**有关外界连接系统的错误**

|结果码|结果信息。|
|:-----:|-----|
|4100|UAPS连接结果失败。|
|4199|UAPS连接失败。|
|4200|IDP连接结果失败。|
|4299|IDP连接失败。|
|4300|T商店连接结果失败。请与工作人员联系。|
|4301|[T-STORE] T币取消失败。|
|4302|[T-STORE] 无T币使用记录。|
|4303|[T-STORE] 已经取消。|
|4304|[T-STORE] 请求取消的积分有误。|
|4305|[T-STORE] 认证失败。（认证码错误）|
|4306|[T-STORE] 余额不足。|
|4307|[T-STORE] 扣除T币失败。|
|4308|[T-STORE]] 您无法查询SK通信公司通信计费服务使用同意。|
|4309|[T-STORE] 您无法加入SK通信公司通信计费服务使用同意。|
|4310|CMS 连接失败。|
|4398|[T-STORE] 连接中超时。|
|4399|[T-STORE] T-STORE连接失败。 |
|4499|ICAS 连接结果失败。|
|4500|[Danal] Danal连接结果失败。|
|4501|[Danal] 请再次输入移动通信公司、手机号码、身份证件号码。|
|4502|[Danal] 身份证件号码不一致，请查正是否是开通手机时的身份证件号码|
|4503|[Danal] 您的手机号码正处于停机状态。|
|4504|[Danal] 您的手机号码已被取消。|
|4505|[Danal] 法人手机无法使用该服务。|
|4506|[Danal] 未支付通信费，无法利用该服务。|
|4507|[Danal] 支付超额。您可使用的金额为:{xxxxx}元。（请确认使用金额。）|
|4508|[Danal] 您的手机号码被移动通信公司转换为临时停机状态|
|4509|[Danal] 您的手机号码已经申请停止小额支付服务。请向移动通信公司询问。|
|4510|[Danal] 超出一次支付限额。【Danal客户中心：1566-3355】|
|4511|[Danal] 未成年者（20岁以下）无法使用。（但19岁以上20岁以下用户取得法定监护人同意后可以使用。） |
|4512|[Danal] 使用预付套餐的手机无法使用该服务。|
|4513|[Danal] 加入后未满60天。使用限额为1万/月。|
|4514|[Danal] 您的终端设备可非法复制，于通信公司通过本人验证后才可使用。请与移动通信公司联系。|
|4515|[Danal] 您无法在本网站使用手机支付服务。请与Danal客户中心1566- 3355联系。|
|4516|[Danal] 加入后未满180天。|
|4517|[Danal] 您已经申请停止小额支付服务。要解除停止服务，请与通信公司联系。|
|4518|[Danal] 已经超出本月手机支付限额。 请与Danal客户中心1566- 3355联系。|
|4519|[Danal] 加入（转让名义）后未满3天，无法进行小额支付。|
|4520|[Danal] 您的手机号码已申请停止自动支付服务。请与移动通信公司联系。|
|4521|[Danal] This month’s mobile payment limit is exceeded. Please contact our customer center (1566-3355).|
|4522|[Danal] The mobile operator’s policy does not allow you to use automatic payment. |
|4523|[Danal] The mobile operator’s policy does not allow you to use micropayments. |
|4524|[Danal] Please re-enter the Resident Registration Number (RRN) of the mobile phone number subscriber.|
|4525|[Danal] This month’s payment limit is exceeded, and payment is not available. [Dana customer center: 1566-3355]|
|4526|[Danal] Authentication error: the approval number is incorrect. Please check the text message again.|
|4527|[Danal] Age limit error: underage subscribers are not allowed to use Danal’s micropayment service.|
|4596|[Danal] Authentication information and payment information do not match. Please check again.|
|4597|[Danal] Refund failed. Please contact the person in charge.|
|4598|[Danal] The approval number is incorrect. Please check again.|
|4599|[Danal] Danal connection failed.|
|4600|[Culture Land] Culture Land connection result is Failure|
|4601|[Culture Land] This ID has limited login access, and is not available. For inquiry, call to :1577-2111|
|4602|[Culture Land] This IP has limited login access. Please use other computer. For inquiry, call to: 1577-2111|
|4603|[Culture Land] This IP is not available due to multiple failed login attempts made from this IP. For inquiry, call to: 1577-5211|
|4604|[Culture Land] This computer is not available due to multiple failed login attempts made from this computer. For inquiry, call to: 1577-5211|
|4605|[Culture Land] Access is restricted by the use of multiple Culture Land IDs. For inquiry, call to: 1577-2111|
|4606|[Culture Land] You entered an incorrect ID or password. Please check it at Culture Land.|
|4607|[Culture Land] Culture Cash has been stored in the Culture Land Security Vault. Please withdraw Culture Cash from the Security Vault.|
|4608|[Culture Land] Login failed. Please try it out later. Customer center: 1577-2111|
|4609|[Culture Land] This IP is not specified. Please check the specified IPs in the Culture Land Security 4609 Center. |
|4610|[Culture Land] Login failed. Please try it out again.|
|4611|[Culture Land] Payment authentication number does not exist. Please create a payment authentication number in the Culture Land and make payment.|
|4612|[Culture Land] Culture Land login failed. Please check the authentication method and try it out again. |
|4613|[Culture Land] This gift certificate number is not registered. Please enter a correct gift certificate number. [For inquiry, call to: 1577-2111]|
|4614|[Culture Land] This gift certificate has already been used. Please check if the certificate is used in the Culture Land homepage. [For inquiry, call to: 1577-2111]|
|4615|[Culture Land] The number of failed attempts to register the gift certificate is exceeded. Please contact Culture Land customer center (1577-2111).|
|4616|[Culture Land] The limit of use for the one-day cultural gift certificate is exceeded. Please try it again tomorrow.|
|4617|[Culture Land] The Culture Cash balance is negative in your account. Please charge Culture Cash and try it out again. |
|4618|[Culture Land] Your information is incorrect. Please log in again and make payment.|
|4619|[Culture Land] Payment amount is not sufficient. Please charge Culture Cash and try it out.|
|4620|[Culture Land] Please confirm your identification in the Culture Land homepage and try it out. |
|4621|[Culture Land] The payment authentication number that you entered is incorrect. Please check it again and make payment. |
|4622|[Culture Land] The membership information is incorrect. Please log in again and make payment.|
|4623|[Culture Land] The mobile phone number is incorrect. Please check the mobile phone number in the Culture Land homepage. |
|4624|[Culture Land] Payment authentication number does not exist. Please generate a payment authentication number in the Culture Land and make payment.|
|4798|[Culture Land] Time-out occurs during connection|
|4699|[Culture Land] Culture Land connection failed.|
|4700|[OK CASHBAG] OK CASHBAG connection result is Failure.|
|4701|[OK CASHBAG] This conversion-requested point is not registered.|
|4702|[OK CASHBAG] This conversion point is not registered.|
|4703|[OK CASHBAG] Membership conversion limit is exceeded. | 
|4704|[OK CASHBAG] Franchise conversion limit is exceeded.|
|4705|[OK CASHBAG] This card does not provide the service.|
|4706|[OK CASHBAG] Membership point does not exist. |
|4707|[OK CASHBAG] Discount amount is exceeded.|
|4708|[OK CASHBAG] The maximum number of failed attempts per day is exceeded.|
|4709|[OK CASHBAG] The coupon is not available.|
|4710|[OK CASHBAG] The monthly limit is exceeded|
|4711|[OK CASHBAG] The number of use limit is exceeded.|
|4712|[OK CASHBAG] The use limit point is exceeded.|
|4713|[OK CASHBAG] Membership limit criteria are not registered.|
|4714|[OK CASHBAG] The number of deduction limit is exceeded.|
|4715|[OK CASHBAG] This membership is confirmed to be deactivated.|
|4716|[OK CASHBAG] The membership status is not normal. |
|4717|[OK CASHBAG] This membership is deactivated.|
|4718|[OK CASHBAG] The sales amount of more than KRW500K cannot be processed. |
|4719|[OK CASHBAG] The sales amount above the limit cannot be processed.|
|4720|[OK CASHBAG] This is not a discount membership.|
|4721|[OK CASHBAG] You are not eligible for discount. |
|4722|[OK CASHBAG] Error occurred since an incorrect password was entered more than 3 times.|
|4723|[OK CASHBAG] The password does not match.|
|4724|[OK CASHBAG] If the available points are less than 5K, you cannot use the points.|
|4725|[OK CASHBAG]If the available points are less than 50K, you cannot redeem the points in cash. |
|4726|[OK CASHBAG] If the password is the date of birth, you cannot use the points.|
|4727|[OK CASHBAG] You cannot use the points due to the lack of points.|
|4728|[OK CASHBAG] You cannot use this card since its validity period expired. |
|4729|[OK CASHBAG] It is not available because usage is restricted in this franchise.|
|4730|[OK CASHBAG] Password number/Authentication number Error|
|4731|[OK CASHBAG] 10 cumulative errors occur with the incorrect password. |
|4732|[OK CASHBAG] It is not available because the approval for use is not made.| 
|4733|[OK CASHBAG] The exceeded purchase amount cannot be processed.|
|4734|[OK CASHBAG] Error occurs because the password type is not entered.|
|4735|[OK CASHBAG] The password and the date of birth do match.|
|4736|[OK CASHBAG] Error occurs in the number of online passowords.|
|4737|[OK CASHBAG] Error occurs in 4 consecutive digits.|
|4738|[OK CASHBAG] The online password does not match.|
|4739|[OK CASHBAG] The online password does not exist.|
|4794|Time-out occurs during connection to OK CASHBAG.|
|4795|[OK CASHBAG] This card is not available.|   
|4796|[OK CASHBAG] The card cannot be changed and registered.|
|4797|[OK CASHBAG] The card cannot be deleted.|
|4798|[OK CASHBAG] The card cannot be registered. |
|4799|[OK CASHBAG] OK CASHBAG connection failed..|
|4800|[DOTORI] DOTORI connection result is Failure.|
|4801|[DOTORI] Error occurs in membership information. Please check the membership status. |
|4802|[DOTORI] The available DOTORI amount is insufficient.|
|4803|[DOTORI] DOTORI payment limit is exceeded.|
|4804|[DOTORI] The paid amount is larger than the reserved amount. Please make payment again. |
|4805|[DOTORI] The paid amount is negative.|
|4806|[DOTORI] It is not an allowed IP address. Please check if the IP address is allowed in the website.|
|4807|[DOTORI] The TID was already reserved. Please contact the person in charge.|
|4808|[DOTORI] This service ID is registered to block international IP. Please contact the person in charge.|
|4809|[DOTORI] The mobile phone is suspected of being stolen. Please contact the person in charge.|
|4810|[DOTORI] DOTORI gift is suspected of being stolen. Please contact the person in charge.|
|4897|[DOTORI] Time-out occurs during connection to DOTORI server.|
|4898|[DOTORI] Sending SMS failed. Please contact the person in charge.|
|4899|[DOTORI] DOTORI connection failed.|
|4900|ECG connection result is Failure.|
|4999|ECG connection failed.|
|5000|[T-money] T-money connection result is Failure.|
|5001|[T-money] The USIM chip inserted in the mobile device cannot use Mobile T-money.|
|5002|[T-money] If you cannot continue to check the T-money balance, please check through the Mobile T-money service.  |
|5003|[T-money] The payment error is caused by the network failure. Please make payment again.|
|5004|[T-money] You cannot make payment because the version of the Mobile T-money installed in the device is low. Please upgrade the Mobile T-money App.|
|5005|[T-money] The Mobile T-money balance is insufficient. Please check again and make payment.|
|5006|[T-money] The transaction history does not exist.|
|5007|[T-money] Payment failed.|
|5098|[T-money] Time-out occurs during connection.|
|5099|[T-money] T-money connection failed.|
|5199|OCG connection failed.|
|5200|PayPin payment failed.|
|5300|T-membership points are not checked. Please contact the customer center via 114.|
|5301|T- membership card validity period expired. Please contact customer center via 114.|
|5302|T- membership point limit is increased and available.|
|5303|The number of T- membership point use is exceeded, and not available.|
|5304|The date of birth and gender that you entered do not match the membership information.|
|5397|Time-out occurs during connection to the T- membership. |
|5398|T- membership payment amount is not valid.|
|5401|INICIS user authentication failed.|
|5402|INICIS user authentication failed.|
|5403|Failed to issue ISP Billing Key.|
|5404|Card payment TID is not valid.|
|5405|Credit card payment amount is not valid.|
|5406|Credit card payment failed.|
|5407|INICIS connection failed.|  

**Urgent Notice Message**

|Result Code|Result Message|
|:-----:|-----|
|9001|Urgent notice message is passed (ex: The server is under maintenance until 12:00. Please try it out later.)|

**User Cancellation & Others**

|Result Code|Result Message|
|:-----:|-----|
|9000|Encrypted data is incorrect.|
|9100|Purchase is cancelled.|
|9113|e-Receipt data is not valid.|
|9114|Failed to generate e-Receipt data|
|9115|Failed to generate original receipt data|
|9116|The receipt does not match the purchased product information.|

## Status Result Code & Message of Inquiry Response


**request_purchase_history Method**


|Result Code|Result Message|Remarks|
|:-----:|-----|-----|
|PH00|Item authentication succeeded.|Success|
|PH01|Item purchase history does not exist.|Failure|
|PH02|The use period expired. Repurchase is required for contined use.|Failure|
|PH03|The test is not available since the product is not set up.|Failure|

 
**change_product_properties - cancel_subscription Method**

|Result Code|Result Message|Remarks|
|:-----:|-----|-----|
|CS00|The monthly auto renewable subscription is successfully cancelled.|Success|
|CS01|Failed to cancel the automatic payment additional service.|Failure|
|CS02|Failed to cancel the purchase history of monthly automatic payment.|Failure|
|CS03|Failed to transfer the purchase history of monthly automatic payment.|Failure|
|CS04|It was already cancelled.|Failure|
|CS05|The purchase history of automatic payment service does not exist.|Failure|
|CS06|Failed to refund. Please contact the person in charge.|Failure|
|CS07|The product was already refunded.|Failure|


**change_product_properties - subtract_points Method**

|Result Code|Result Message|Remarks|
|:-----:|-----|-----|
|SP00|The deduction of the item is successfully requested.|Success|
|SP01|The remaining number of products is 0|Failure|
|SP02|The item purchase history does not exist.|Failure|

<br>

## onError Error Code & Message

> void onError(String rid, String errcode, String errmsg);

This defines the error codes and messages passed via the RequestCallback.onError call parameter that is called when an error occurs. 
This value intends to infer a problem that is created by the system status. It is not defined for the purpose of exposing the user. As for some errors that request the exposure of user, the SDK directly exposes when the screen is occupied.


|Error Code|Message|Description|
|:-----:|-----|-----|
|-1|error (command fail)<br>error (pay fail)<br>error (request convert fail)|This indicates a tansient error.(ex: server connection failure, connection timed out, urgent notice, etc.) |
|-2|error (Login fail)|If an error occurs during the login process|
|-3|error (purchase)|If an error occurs during the authentication process for purchase|
|-4|error (Login is required)|If an explicit Foreground login is needed|
|-1000|error (permission)<br> ONE store service doesn't have permission|If permission is needed for processing requests|
|-1001|Service has not allowed|If a binay authentication failed|
|-1002|Service not response|If the module connection timed out|
|-1003|Service disconnect|If the module connection is suspended|
|-1004|In Progress|If requests are received while processing the requests|
|-3000|ONE store service is not installed|If the proper version of the module has not been installed|
|-3001|ONE store service install is not allowed by user|If the user does not allow the installation of the proper version of the module|
|-3002|Trying to install ONE store service|The installation of the proper version of the module is attempted|
|-5000|not defined|If an error occurs during the abnormal drive|

