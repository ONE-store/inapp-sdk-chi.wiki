# 术语介绍

|主要术语|说明|
|:-----:|-----|
|AID|Application ID的简称，开发者在ONE商店开发者平台中注册应用后，ONE商店赋予应用的固有ID。 |
|PID|Product ID的简称，若开发者新增应用中将销售的应用内商品，ONE商店赋予应用内商品的固有ID。 |
|MDN|Mobile Device Number的简称，是指手机号码。|
|TID|TID不是通过IAP API生成，要通过应用本身自行生成，若使用TID查询API，要保障唯一性。|
|TxID|IAP生成，并与电子发票一起传送的标识符|


<br>

# 应用内商品类型

开发者在ONE商店开发者平台IAP中可销售的应用内商品（In-app-product）分别有 单项商品、期间性商品、正版切换商品等。开发者在设计应用的阶段，需考虑应用的服务特征，选择符合特征的应用内商品类型。

## 单项商品
单项商品是购买后即可使用的商品，根据商品的永久性与否，分为永久性商品和消耗性商品。

|区分|说明|
|------|------|
|永久性商品(Non-consumable)|用户购买一次就能永久使用. 以手机号码（MDN）为准加以管理，不可重复购买|
|消耗性商品(Consumable)|用户需限量使用的商品 <br> 比如，星星100颗或药水1000瓶等，使用后应用自动扣除数量的商品类型 <br> 可以重复购买，扣除的方式与管理由应用或应用的服务器来自行处理，开发者平台IAP不提供相关功能|


## 期间性商品

* 期间性商品是指购买后在指定期间内可使用的商品，根据商品使用期间分为如下类型。
* 通过对终端（MDN）进行管理，所有相应商品不可重复购买。
* 通过对终端（MDN）进行管理，所有相应商品不可重复购买。

|区分|说明|
|-------|-------|
|一日商品 |购买后商品的使用时间限于24小时|
|一周商品|购买后商品的使用时间限于7天（168小时|
|一月商品 |购买后商品的使用时间限于30天|
|包月商品 |每月固定支付的商品 <br> 为期一年每月自动支付，限用户申请取消除外|



## 正版切换商品

用户在免费发布的体验版应用中进行应用内支付时，可通过解除锁定功能切换为正版应用。
> Legacy商品类型，不建议使用。

<br>

# IAP SDK引用

IAP SDK共提供7个Java class（接口）。

|组件|说明|备注|
|-------|-------|-------|
|IapPlugin |与IAP服务器互动的基础 IAP Plugin类 |
|IapPlugin.RequestCallback |为接收请求结果的回调接口 |
|IapPlugin.AbsRequestCallback |为接收请求结果的回调抽象类 |新增|
|Response | 回应数据类 |新增|
|ProcessType |请求处理方式的定义 |新增|
|ReceiptVerificationTask.RequestCallback |接收发票验证结果的回调接口 |新增|
|ReceiptVerificationTask.AbsRequestCallback |为接收发票验证接口的回调抽象类 |新增|
|IapResponse |回应数据接口 |

[表] com.skplanet.dodo 包



__主要函数如下。__

|column name|Description|
|-----|-----|
|Description |函数说明|
|Syntax|函数代码 Signature |
|Parameters|函数里所使用的参数说明|
|Return|呼叫时返回值

<br>

## IapPlugin类

### 基础

|Methods |Return |Note|
|-------|-------|-------|
|getPlugin(Context context, String pluginmMode) |IapPlugin |
|exit() |void |  |

- - - 

#### (1) getPlugin(Context context, String pluginmMode) 

- - - 

**说明**

将生成并退回新 IapPlugin，以处理支付或查询请求。
呼叫时，需以参数形式传递 pluginmode文字串。若该传递值有误，将会设定为商用服务器模式。



> 每当呼叫时，将退还新对象。根据每个对象的不同，服务器的设定也将不一致。

**代码**

```java
static final IapPlugin getPlugin(Context context, String pluginmMode)

```

**参数**

_context_

- Android Context：该context，建议设定安卓Activity context

_pluginmode_

- string：商用、开发服务器设定用字符串

- development : 开发服务器 (IapPlugin.DEVELOPMENT_MODE) 
- release : 商用服务器 (IapPlugin.RELEASE_MODE)


**返回**
返回成功时， 返回IapPlugin实例


- - - 

#### (2) exit() 

- - - 

**说明**

不再接入IapPlugin实例时（ex.开发者应用关闭时）应呼叫。未呼叫会产生存储漏洞，建议呼叫。

**代码**

```java
void exit()

```

<br>

### Explicit请求方式

>呼叫函数时，各种函数转换成参数进行请求。不得直接将“请求声明”改为String。

|Methods|Return| Note
|-----|-----|-----|
|sendPaymentRequest |String |新增|
|sendCommandPurchaseHistory |String |新增|
|sendCommandProductInfo |String |新增|
|sendCommandCheckPurchasability |String |新增|
|sendCommandChangeProductProperties|String |新增|
|sendReceiptVerificationRequest|void |新增|

- - - 

#### (1) sendPaymentRequest

- - - 

**说明**

请求支付。呼叫时，使用PaymentParams.Builder创建所需的支付参数值 。

**代码**

```java
String sendPaymentRequest(RequestCallback requestCallback, PaymentParams params)

```

**参数**

_requestCallback_

- 接收支付请求结果的回调

_params_

- 以PaymentParams.Builder生成的支付请求内容

**返回**
正常请求返回时，返回请求标识符（RequestId）


- - - 

#### (2) sendCommandPurchaseHistory

- - - 

**说明**

请求查询购买记录。可进行单一、多数、全部商品的查询。

**代码**

```java
String sendCommandPurchaseHistory(RequestCallback requestCallback, ProcessType type, String appId, String... productIds)

```

**参数**

_requestCallback_

- 接收查询请求结果的Callback

_type_

- 需决定仅以Background（不显示UI）处理或根据所需以Foreground（显示UI）处理
- ProcessType.BACKGROUND_ONLY
- ProcessType.FOREGROUND_IF_NEEDED

_appId_

- 要查询的商品ID

_productIds_

- 要查询的商品ID
- 可以输入要查询的多个商品
- 若输入null，可进行全部商品（应用内商品）的查询

**返回**
正常请求返回时，返回请求标识符（RequestId）


- - - 

#### (3) sendCommandProductInfo

- - - 

**说明**

请求查询应用（应用内商品）信息。

**代码**

```java
String sendCommandProductInfo(RequestCallback requestCallback, ProcessType type, String appId)

```

**参数**

_requestCallback_

- 接收查询请求结果的Callback

_type_

- 需决定仅以Background（不显示UI）处理或根据所需以Foreground（显示UI）处理
- ProcessType.BACKGROUND_ONLY
- ProcessType.FOREGROUND_IF_NEEDED

_appId_

- 要查询的商品（应用）ID

**返回**
正常请求返回时，返回请求标识符（RequestId）


- - - 

#### (4) sendCommandCheckPurchasability

- - - 

**说明**

请求查询是否可购买。可以进行单一、多数、全部商品的查询。

**代码**

```java
String sendCommandCheckPurchasability(RequestCallback requestCallback, ProcessType type, String appId, String... productIds)

```

**参数**

_requestCallback_

- 接收查询请求结果的Callback

_type_

- 需决定仅以Background（不显示UI）处理或根据所需以Foreground（显示UI）处理
- ProcessType.BACKGROUND_ONLY
- ProcessType.FOREGROUND_IF_NEEDED

_appId_

- 要查询的商品（应用）ID

_productIds_

- 要查询的应用内商品ID的商品ID
- 可输入要查询的多个商品（不可输入null）

**返回**
正常请求返回时，返回请求标识符（RequestId）

- - - 

#### (5) sendCommandChangeProductProperties

- - - 

**说明**

请求变更已购买的商品状态。若是包月商品，需变更为解除，若是消耗性商品，需请求扣除积分

**代码**

```java
String sendCommandChnageProductProperties(RequestCallback requestCallback, ProcessType type, String appId, String action, String... productIds)

```

**参数**

_requestCallback_

- 接收查询请求结果的Callback

_type_

- 需决定仅以Background（不显示UI）处理或根据所需以Foreground（显示UI）处理
- ProcessType.BACKGROUND_ONLY
- ProcessType.FOREGROUND_IF_NEEDED

_appId_

- 要变更状态的商品（应用）ID

_action_

- cancel_subscription : 请求取消包月支付(Action.cancel_subscription.action())
- subtract_points : 请求扣除可用积分(Action.subtract_points.action())
- 不可输入null

_productIds_

- 要变更状态的商品（应用）ID
- 可输入多个要变更状态的商品（不可输入null）

**返回**
正常请求返回时，返回请求标识符（RequestId）


- - - 

#### (6) sendReceiptVerificationRequest

- - - 

**说明**

请求验证电子发票。

**代码**

```java
void sendVerifyReceiptRequest(String appId, String txId, String signData, ReceiptVerificationTask.RequestCallback callback)

```

**参数**

_txId_

- 购买后接收的TxID

_appId_

- 要验证的商品ID

_signData_

- 购买后接收的发票（receipt）

_callback_

- 接收验证请求结果的Callback 


<br>

### Implicit请求方式

直接以请求声明作成String进行请求。

|Methods|Return| Note|
|-----|-----|-----|
|sendPaymentRequest |Bundle | |
|sendCommandRequest |Bundle |(种类)<br>request_product_info<br>request_purchase_history<br>check_purchasability<br>change_product_properties <br>|
|sendCommandRequest |Bundle |新增|



- - - 


#### (1) sendPaymentRequest 

- - - 

**说明**

请求支付。这是已有版本所提供的服务，为了保障向后兼容提供。


**代码**

```java
Bundle sendPaymentRequest(String appId, String pId, String productName, String tId, String bpInfo, RequestCallback requestCallback)

```

**参数**

_appId, pId, productName, tId, bpInfo_

|Parameter|Type|Mandatory|Limit |sample|Description|	
|:-----:|:-----:|:-----:|:-----:|-----|-----|
|appid|String|M|10|appid=`OA12345678`|应用ID（AID），包括英文OA在内的十位字数| 
|pId|String|M|10|product_id=`0000000011`|应用内商品ID，十位数数字|
|productName|String|O|50|开发商所生成的ID|
|tid|String|O|100|tid=`20150301_purchase_1110112`|应用内商品名称|
|bpInfo|String|O|1024|`utm_source=onestore&utm_medium=iap&utm_campaign=20160325_promotion`|T开发商为了促销等自由使用的Tag |

>* 拟定应用内商品名称时，建议韩文限50字以内，英文虽然可输入100字，但建议输入50字以内

>* 开发商生成的ID（TID）和应用内商品名称不准使用引用符号（“”，double quotation）
>* TID不准有空格

_requestCallback_

- 接收支付请求结果的Callback

**返回**
正常请求返回时，返回请求标识符（RequestId）（若失败返回null）

***bundle的Extra Key***

 - req.id : 请求标识符
 - req.rescode : 请求的错误代码
 - req.resmsg : 请求的结果信息


##### 以回调传送的结果文本

IAP服务器将请求购买的结果以JSON形式生成回应数据并传送。购买处理的返回数字形式如下：

> 结果及错误码请 **[结果码引用](./IAP-Reference-Result-Code)**

|Parameter|Type|Mandatory|Limit |sample|Description|	
|:-----:|:-----:|:-----:|:-----:|-----|-----|
|api_version|String|M|1|4|AP API版本|
|identifier|String|M|10|`1234567890`|请求标识符|
|method|String|M|-|`purchase`|请求方法对购买请求的方法始终是“purchase”|
|result|Object|M|-||根据请求方法的返回Object|
|code|String|M|4|`1000`|结果代码（请参考）[引用](./IAP-Reference-Result-Code))说明|
|message|String|M|-|The required parameters are insufficient.|根据结果码的相应信息|
|txid|String|O|40|`TSTOREXXXX_20160515102510XXXXXXXXXXXXXXX`|电子发票ID|
|receipt|String|O|Up to 5kbyte|-|电子发票和购买有效性的鉴权值|
|count|Number|O|1|`1`|购买成功的商品数量|
|tid|String|O|1024|`20150301_purchase_1110112`|开发商发行的TID|
|product|Array|O|||商品信息Array|
|id|String|O|10|`0000000011` |应用内商品ID|
|name|String|O|200|`custom in-app product name`| 应用内商品名称 |
|kind|String|O|-|`consumable`<br /><br />- non-consumable<br />- consumable<br />- one-day-pass<br />- one-week-pass<br />- one-month-pass|商品类型|
|price|Number|O|6|`300000`|应用内商品价格（最多三十万韩币） |

> 应用内商品名称需在 请求时返回所传递的值（如果没有请使用开发商平台的注册名称）
> bp_info 无法通过json回应返回。 
> 

>**[各通信公司的TXID实例]**
>
|区分|样本|备注|
|:-----:|-----|-----|
|SKT|TSTOREXXXX_20150515102510XXXXXXXXXXXXXXX|TSTORE+4位标识符|
|KT|KTXXXXXXXX_20150515102510XXXXXXXXXXXXXXX|KT+8位标识符|
|LG|LGXXXXXXXX_20150515102510XXXXXXXXXXXXXXX|LG+8位标识符|


##### Example(结果全文)
```json
{
	"api_version" : "(api version)", 
	"identifier" : "(request id)", 
	"method" : "purchase", 
	"result" : {
		"code" : "(result code)",
		"message" : "(result message)",
		"txid" : "(id)",
		"receipt" : "(encode receipt using Base64)", 
		"count" : "(count of product)",
		"product" : [ { "(product information)" } ]
		}
}

```

- - - 

#### (2) sendCommandRequest 

- - - 

**说明**

进行多个查询（请求）业务。

 - 查询购买记录
 - 获取商品信息
 - 确认是否可购买
 - 请求变更已购买商品的状态


**代码**

```java
Bundle sendCommandRequest(String param, RequestCallback requestCallback)

```

**代码**

_param_ 

- 为查询的JSON格式请求文本

_requestCallback_ 

- 接收支付请求结果的回调

**Return**
正常请求返回时，返回请求标识符（RequestId）（若失败返回null）

***Extra Key in Bundle***

 - req.id : 请求标识符
 - req.rescode : 请求的错误代码
 - req.resmsg : 请求的结果信息


##### 对param的附加说明（JSON）

|Parameter|Type|Mandatory|Limit |sample|Description|	
|:-----:|:-----:|:-----:|-----|-----|-----|
|method |String |M|-|`request_purchase_history`|所定义的方法名称|
|param 	|Object |M|-||方法所需的参数信息|
|appid|String|M|10|`"appid" : "OA12345678",`|应用ID（AID）|
|product_id|Array|O|-|`"product_id" : ["0000000020", "0000000021"] }`| 应用内商品ID，用Array可以注册多数商品|
|action|String|O|-|`cancel_subscription` OR `subtract_points`|方法的次动作|
|filter|Object|O|-|-|设置各结果的filter(类型、种类、日期）|

**方法种类**

|Method|Description|Req Parameters|
|-----|-----|-----|
|request_product_info 	|查询AID中注册的所有应用内商品信息|appid|
|request_purchase_history 	|查询购买记录（单项、多数、全部）|appid, product_id|
|check_purchasability 	|查询可购买的商品|appid, product_id |
|change_product_properties 	|请求变更已购买商品的状态|appid, product_id, **action**|

> * action: cancel_subscription 请求取消包月商品
* action: subtract_points 请求扣除可用的积分 


> **向后兼容方法**
> 
> 如下方法是旧版IAP所使用的规格，不建议使用
> 
> |Method|Description|Req Parameters|
|-----|-----|-----|
|auth_item|请求查询已购买的单一或多数商品|appid, product_id|
|whole_auth_item |请求查询已购买的全部商品	|appid|
|monthly_withdraw |请求取消包月商品 |appid, product_id|
|item_use |请求扣除消耗性商品的积分|appid, product_id|


##### Example(param)
```json
{
	"method" : "(method name)", 
	"param" : {
		"appid" : "(application id)", 
		"product_id" : ["(product id)"], 
		"action" : "(sub action of method)" 
		}
}
```


##### response  (json)

> 结果及错误码请见。**[结果码引用](./IAP-Reference-Result-Code).**

|Parameter|Type|Mandatory|Limit |sample|Description|	
|-----|-----|-----|-----|-----|-----|
|api_version |String |M|1|`4`|IAP API版本|
|identifier|String|M|10|`1234567890`|请求标识符|
|method|String|M|-|`request_product_info`|请求方法|
|result|Object|M|-||根据请求方法结果对象|
|code|String|M|4|`0000`|结果代码|
|message|String|M|-|道具查询成功。|根据结果码的信息|
|count|Number|O|1|`3`|查询成功的商品数|
|product|Array|O|||商品信息Array|
|appid|String|O|10|`OA00012345`|AID|
|id|String|M|10|`0000000020` |应用内商品ID|
|name|String|O|200|`用户商品名称` |应用内商品名称|
|type|String|O|-|one-time: 单项商品 <br> subscription:期间性商品<br>entitlement: 正版切换商品<br>auto-renewal-month: 包月性商品|商品类型|
|kind|String|O|-|non-consumable: 永久性商品<br />consumable: 消耗性商品<br />one-day-pass: 一日商品<br /one-week-pass: 一周商品<br /one-month-pass: 一月商品|商品种类|
|validity|Number|O|-|永久性商品：1（有效）<br>期间性商品：7（剩余7天） <br>包月性商品：365（剩余1年） |永久性商品的有效性或者期间性商品的剩余日数|
|price|Number|O|6|`300000`|商品价格（最多30万韩币）|
|startDate|String|O|14|`20160714104950`<br />(Format: YYYYMMDDhhmmss)|商品购买日 |
|endDate|String|O|14|`20170714104950`|商品到期日（期间性或包月性商品的到期日）|
|purchasability|Boolean|O|-|`true` / `false`|商品是否可购买|
|status|Object|O|-|若是特定方法的回应，必须包含 status领域|request_purchase_history<br />change_product_properties<br /><br />- - - <br />auth_item<br />item_use<br />monthly_withdraw
|code|String|M|4|`PH00`|(Hex) 结果码|
|message|String|M|-|道具认证成功|结果信息 |



> **注意事项**
> 
- 若是包月性商品[auto-renewal-month]，不可按照可使用的日数来操作，应该以endDate（到期）为准先在应用中确认后操作。
- Status仅可在以下方法回应时才会一定返回结果代码与信息
	- request_purchase_history
	- change_product_properties
	- auth_item
	- item_use
	- monthly_withdraw

##### Example(结果全文)

**回应数据基本形式**

```json
{
	"api_version" : "(api version)", 
	"identifier" : "(request id)", 
	"method" : "purchase", 
	"result" : { 
		"code" : "(result code)", 
		"message" : "(result message)" 
   }
}

```


*如果是用户所提出的查询性qurey的回应数据格式的请求，那么回应数据 result内将包含 product领域，并且其功能将根据各个不同的方法而相异。

```json
{
	"api_version" : "(api version)", 
	"identifier" : "(request id)", 
	"method" : "purchase", 
	"result" : {
		"code" : "(result code)",
		"message" : "(result message)",
		"count" : "(count of product)",
		"product" : [ { "(product information)" } ] 
	}
} 
 
```

- - - 

#### (3) sendCommandRequest 

- - - 

> 与上述功能相同，可选择是否允许Foreground

**说明**

可进行各种查询（请求）业务。

 - 查询购买记录
 - 获取商品信息
 - 确认是否可购买
 - 请求变更已购买商品的状态


**代码**

```java
Bundle sendCommandRequest(String param, RequestCallback requestCallback, ProcessType type)

```

**参数**

_param_ 

- 为查询的JSON格式请求全文

_requestCallback_ 

- 接收支付请求结果的Callback

_type_

- 需决定仅以Background（不显示UI）处理或根据所需以Foreground（显示UI）处理
- ProcessType.BACKGROUND_ONLY
- ProcessType.FOREGROUND_IF_NEEDED


**Return**
正常请求返回时，返回请求标识符（RequestId）（若失败返回null）

- - - 

<br>

## IapPlugin.AbsRequestCallback类

为接收请求结果的抽象类（abstract class）。先实现该抽象类，生成对象后，请求时作为参数传递。

```{java}

private IapPlugin.AbsRequestCallback mAbsRequestCallback = new IapPlugin.AbsRequestCallback() {
        @Override
        protected void onResponse(Response response) {
            // 成功接收回应
        }

        @Override
        public void onError(String reqid, String errcode, String errmsg) {
            // 出现错误
        }
    };
```

AbsRequestCallback提供以下方法。

|Methods|Description|
|:------:|:------:|
|onError|处理请求失败时调用的回调函数|
|onResponse|请求处理成功后，接到回应时调用的回调函数|


### onError

- - - 

**说明**

处理请求失败时调用的回调函数

> onError错误代码和错误信息请见 **[结果码引用](./IAP-Reference-Result-Code)**资料。


**代码**

```java
void onError(String reqid, String errcode, String errmsg)

```

**参数**

- reqid 请求ID
- errcode 错误代码e
- errmsg 错误信息



- - - 

### onResponse

- - - 

**说明**

 请求处理成功后，接到回应时调用的回调函数
 

**代码**

```java
void onResponse(Response response)

```

- - - 

<br>

## Response Class

IapResultCallback. 
This class converts the string type results received from the server into the class type. 

In the previous versions, the developer directly converted the results through the helper package in the sample project. However a modification is made in this version to pass the converted results to the developer.

All the fields allow direct access as public. All the fields could be null. If information is not received from the server, the default value will be null.

```{java}

public class Response {
    public final String api_version;
    public final String identifier;
    public final String method;
    public final Result result;
    ...
}
```

```{java}

public static class Result {
    public final String message;
    public final String code;
    public final String txid;
    public final String receipt;
    public final Integer count;
    public final List<Product> product;
    ...
}
```

```{java}

public static class Product {
    public String appid;
    public String id;
    public String name;
    public String type;
    public String kind;
    public Integer validity;
    public Double price;
    public String startDate;
    public String endDate;
    public Boolean purchasability;
    public Status status;
    ...
}
```

```{java}

public static class Status {
    public String code;
    public String message;
    ...
}
```

<br>

## ProcessType Enum 

This enum defines the type of request processing
```{java}

public enum ProcessType {
    BACKGROUND_ONLY,
    FOREGROUND_IF_NEEDED,
}
```

> It is recommended to set FOREGROUND_IF_NEEDED by default.

In some cases, UI exposure is requested in the processing of request. For instance, 

- Permission request screen
- ONE store service installation request screen

The cases mentioned above exist. If you want stop the request in these cases and receive error, request BACKGROUND_ONLY. 

<br>

## RequestCallback Interface

This callback interface is to receive results by calling IapPlugin.

The callback is set by passing RequestCallback instance. RequestCallback instance is implemented by calling the request method. The corresponsing interface method is called according to the success or failure of request processing. 

RequestCallback provides methods as below:

|Methods|Description|
|:------:|------|
|onError|This callback function is called when request processing failed|
|onResponse|This callback function is called when request processing succeeded|



### onError

- - - 

**Description**

This callback function is called when request processing failed.

> For the onError error code and message definition, refer to **[Home](./Reference-(ErrorCode))**


**Syntax**

```java
void onError(String rid, String errcode, String errmsg)

```

**Parameters**

- rid: request ID
- errcode: error code
- errmsg: error message



- - - 

### onResponse

- - - 

**Description**

 This callback function is called when request processing succeeded
 
> For the onResponse result code and message definition, refer to **[ IAP Reference Result Code](./IAP-Reference-Result-Code)**


**Syntax**

```java
public void onResponse(IapResponse response)

```

**Parameters**

response
`IapResponse` The onResponse is the response data as listed below:

|Methods|Descreption|
|------|------|
|getContentLength|This returns the length of the response data|
|getContent|This returns the response data as InputStream|
|getContentToString|This returns the response data as String |
|getContentEncoding|This returns the character data encoding type|


- - - 

<br>

## IapResponse Interface

This is an interface to the server response data. The methods are listed as below:

|Methods|Descreption|
|------|------|
|getContentLength|This returns the length of the response data|
|getContent|This returns the response data as InputStream|
|getContentToString|This returns the response data as String |
|getContentEncoding|This returns the character data encoding type|



### getContentLength

- - - 

**Description**

This method returns the length of the response data.
 

**Syntax**

```java
long getContentLength())

```

**Return**
  
The length of the response data 

- - - 

### getContent

- - - 

**Description**

This method returns the response data as InputStream.
 

**Syntax**

```java
InputStream getContent() throws IOException 

```

**Return**
  
Returns InputStream that can read the response data

- - - 

### getContentToString
- - - 
**Description**

This method returns the response data as String. The string is converted to the encoding method, which is returned as getContentEncoding (utf-8 is used as the default encoding method).

**Syntax**

```java
String getContentToString()

```

**Return**
  
Returns the encoded result as String

- - - 

### getContentEncoding
- - - 
**Description**

This method returns the character data encoding type (utf-8 is used as the default encoding method).

**Syntax**

```java
String getContentEncoding()

```

**Return**
Returns the encoding type as String.
- - - 