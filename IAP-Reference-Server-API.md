**< NOTE >**

This documents are for ONE store IAP SDK v16(API v4).
If you are looking for the latest version of ONE store IAP SDK v17(API v5), please refer to the url below:

最新版本的IAP SDK文档 :
[https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn](https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn)

***


# 服务器API
ONE商店提供两种服务器API，以查询用户是否通过正当程序购买道具。


### TID购买记录查询用API

用户在请求购买时，使用开发商发行的TID，查询应用内商品购买记录。

### 电子发票验证用API

用户在完成购买时，利用ONE商店发行的TXID和发票，通过服务器来验证是否是IAP服务器发行的真实凭据，同时确认是否有购买记录。（虽然SDK也提供该功能，但如果开发商有自己的服务器，建议采用服务器间交互（Server to Server）方式。）


## TID购买记录查询用API

出现购买请求时，以开发商生成后传递的TID作为Key值，查询购买记录。

### API交互流程

![alt text](https://github.com/ONE-store/inapp-sdk/wiki/images/img_tid_api_flow.png)


> **注意事项** 
> 
* 如果不运作应用服务器，建议使用电子发票验证用API。
* 开发商需将TID作为唯一值加以管理。
* 如果使用重复TID请求购买时，系统将最后一次请求作为正式请求，赋予TID，不可查询之前购买的记录。

<br>

### TID购买记录查询请求

**请求URI**

|区分|URI|
|-----|-----|
|商用|http://iap.tstore.co.kr:8090/billIntf/billinglog/billloginquiry.action|
|开发|http://iapdev.tstore.co.kr:8082/billIntf/billinglog/billloginquiry.action|


**Reference**

|Parameter|Limit |sample|Description|	
|:-----:|:-----:|-----|-----|
|DATE|8|20161130|商品购买日 |
|APPID|10|OA00012345|应用ID|
|TIDCNT|2|20|最多可查询20项为确认支付信息的TID数量|
|TID|100|`TIDCNT=2&TID=12313|12324`|开发商发行的支付ID|

> 根据TIDCNT的数量，可最多请求20个TID，并以‘l’区分。

**Sample**

- **Example: 向开发用 IAP Server请求**

```http
http://iapdev.tstore.co.kr:8082/billIntf/billinglog/billloginquiry.action?DATE=20160715&APPID=OA00027256&TIDCNT=2&TID=12313|12324
```

- **Example: 向商用IAP Server请求**

```http
http://iap.tstore.co.kr:8090/billIntf/billinglog/billloginquiry.action?DATE=20160715&APPID=OA00027256&TIDCNT=2&TID=12313|12324
```

### TID购买记录查询回应

**Reference（引用）** 

|Parameter|Limit|sample|Description|	
|:-----:|:-----:|-----|-----|
|type||`BillingLog`|Reference（引用）|
|result|-||支付信息集合标签（Tag）|
|status|4|`<status>0</status>`|支付信息查询结果代码|
|detail|4|`<detail>0000</detail>`|支付信息查询结果详细内容代码|
|message|-|`<message>It is successfully checked.</message>`|支付信息查询结果信息|
|appid|10|`<appid>OA00027256</appid>`|AID	|
|count|2|`<count>20</count>`|已确认的支付信息数量|
|billing_log|-|在IAP服务器确认的各别支付记录信息的集合，还包含多数<Item>element|
|Item|-|以Billing log提供的各别支付项，为说明支付详细内容，包含下端元素（element）|
|tid|100|`<tid>201012226_01047637315_00000239</tid>`|TID|
|product_id| 10|`<product_id>0000044056</product_id>`|应用内商品ID|
|log_time|10 |`<log_time>20101227103643</log_time>`|商品购买时间 |
|charging_id|11|`<charging_id>11111111111</charging_id >`|支付成功代码（固定值）|
|charge_amount|7|`<charge_amount>300000</charge_amount>`|商品金额|
|detail_pname |100|`<detail_pname>product name</detail_pname>`|在请求购买阶段，输入所需的商品名称时的返回值，如果无输入值，将设定为“X”|
|bp_info|1024|`utm_source=onestore&utm_medium=iap&utm_campaign=20160325_promotion` |开发商应用服务器要确认的信息|
|tcash_flag|1|`<tcash_flag>N</tcash_flag>`|T商店币使用与否|

**Status**

|Code|Description|
|:-----:|-----|
|0|成功|
|9|无查询结果或参数及系统错误 |

**Detail**

|Code|Description|
|:-----:|-----|
|0000|成功|
|1000|必选参数错误|
|2000|无定义的请求|
|3000|请求数量错误|
|9100|无支付信息查询结果|
|9200|请求数量超出范围（20）|
|9999|系统错误|

<br>

## 电子发票验证用API

当完成应用内商品的购买时，可通过该API验证发行的电子发票的真伪，并通过SDK向App2Server进行请求或接受回应。电子发票的验证仅限于购买后的10分钟以内操作，就目前而言只能进行单一查询。

### API交互流程

**内建模型 (Built-in Model)**

内建模型在没有服务器的情况下启动，移动应用通过IAP Library接收支付成功通知。如下图流程，移动应用在处理道具发放（权限赋予等）之前，通过实际IAP服务器，可确认相应商品支付成功与否。


![alt text](https://github.com/ONE-store/inapp-sdk/wiki/images/img_txid_builtin_api_flow.png)

> 实线：必要

> 虚线：选项


**服务器间交互模型（Server to Server）**

服务器间交互型商品是通过应用服务器与IAP服务器交互，请求所发行的电子发票验证的。下图流程是个例子，可根据各应用服务方案，适当运作。
 


![alt text](https://github.com/ONE-store/inapp-sdk/wiki/images/img_txid_stos_api_flow.png)

> 实线：必要

> 虚线：选项

<br>

### 验证电子发票的请求

请求数据格式为“JSON”，详细格式如下。

**请求URI**

|区分|URI|
|-----|-----|
|商用|https://iap.tstore.co.kr/digitalsignconfirm.iap|
|开发|https://iapdev.tstore.co.kr/digitalsignconfirm.iap|

**Reference**

|Parameter|Type|Mandatory|Limit|sample|Description|	
|:-----:|:-----:|:-----:|-----|-----|-----|
|txid|String|M|40|`TSTOREXXXX_20150515102510XXXXXXXXXXXXXXX` |发票编号|
|appid|String|M|10|`OA00012345`|AID|
|signdata|String|M|~5kb|-|电子发票数据|

**Sample**

```json
{
	"txid":"TSTORE0004_20150515102510XXXXXXXXXXXXXXX",
	"appid":"OA00012345",
	"signdata":"MIIH7QYJKoZIhvcNAQcCoIIH3jCCB9oCAQExDzANBglghkgBZQMEAMIIH7QYJKdDFDFFEFEFEFoZIhvcNAQcCoIIH3jCCB9oCAQExDzANBglghkgBZQMEA" 
}  
```
<br>

### 电子发票验证的回应

IAP服务器对请求协议所包含的电子发票进行验证后，将结果值生成为JSON数据，并传递给请求者。

**Reference**

|Parameter|Type|Mandatory|Limit|sample|Description|	
|:-----:|:-----:|:-----:|:-----:|-----|-----|
|status|Number|M|1|`0`|验证结果返回码|
|detail|String|M|4|`0000`|This is the detailed code for verification result|
|message|String|M|-|验证成功`|验证结果详细内容代码|
|count|Number|O|1|1| 查询商品数，就目前而言仅可查询一项| 
|product|Array|O|-|-| 已购买的商品信息（成功时，必要）|

**Product**

|Parameter|Type|Mandatory|Limit|sample|Description|	
|:-----:|:-----:|:-----:|:-----:|-----|-----|
|log_time|String|M|14|`20160321154451` 	|购买记录时间 (YYYYMMDDHHMMSS)|
|appid|String|M|10|`OA00012345` |AID|
|product_id|String|M|10|`0000044056` |应用内商品ID|
|charge_amount|Number|M|6|`300000`|购买商品金额|
|tid|String|O|100|`201012226_01047637315_00000239` |请求购买时，开发商所发行的TID|
|detail_pname|String|O|100|用户商品名称|在请求购买阶段，输入所需的商品名称时返回值，如果无输入值将设定为“X””|
|bp_info|String|O|1024|`utm_source=onestore&utm_medium=iap&utm_campaign=20160325_promotion` |开发商应用服务器要确认的信息|



**Status**

|Code|Description|
|:-----:|-----|
|0|成功|
|9|无查询结构或参数及系统错误|

**Detail**

|Code|Description|Note|
|:-----:|-----|-----|
|0000|成功||
|1000|必选参数不足|请求查询时，TXID、APPID、signdata中参数不足而发生的代码|
|9100|无支付信息查询结果|无利用signdata购买的记录|
|9113|电子发票数据有效性验证错误 ||
|9999|系统错误|系统错误是IAP内部的错误，如果发生该错误，有必要与开发者平台联系|

**Sample**

```json
{
	"status" : 0,
	"detail" : "0000",
	"message" : "正常验证成功 ", 
	"count" : 1,
	"product" : [{
		"log_time" : "20120321154451", 
		"appid" : "OA12345678", 
		"product_id" : "0900012345", 
		"charge_amount" : 1000,
		"tid" : "201012226_01047637315_00000239",
		"detail_pname" : "用户商品名称",
		"bp_info" : "X"}]
}

```

**注意事项**

安卓应用可以以各种不正当手法获取道具，因此，应用服务器将不断地确认从IAP服务器获取的回应内容，以进行道具发放。ONE商店建议开发者在应用服务器采用以下方法，以防范各种不正当行为。

> * 应核对应用中所请求道具发放的商品信息与通过电子发票验证用API来回应的信息（appid、product_id、charge_amount等）是否一致
> * 先确认购买记录时间（log_time），对超过一定时限（建议设定5分钟以内）的购买拒绝发放道具
> * 如果对一个TID已提供道具，先储存相应记录，如果用户又以同样的TID请求发放道具，则视为不正当行为，拒绝发放道具。
> * 在支付过程中，如果发生应用非正常性关闭或网络错误等问题，建议使用sendCommandRequest方法，确认购买记录后，使用已购买的道具。