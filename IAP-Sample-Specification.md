**< NOTE >**

This documents are for ONE store IAP SDK v16(API v4).
If you are looking for the latest version of ONE store IAP SDK v17(API v5), please refer to the url below:

最新版本的IAP SDK文档 :
[https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn](https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn)

***


## 指令内容
### 请求查询商品信息（request_product_info）

**请求**
 查询应用ID为“OA12345678”的所有销售中的应用内商品

```json
{
	"method" : "request_product_info", 
	"param" : {
		"appid" : "OA12345678", 
		"product_id" : []
	}
}
```

**成功回应**

* 商品查询成功
* 正销售的商品数量为1
* 商品ID: : 0000000020
* 商品类型：每项道具—消耗性
* 商品价格：1100韩币


```json
{
	"api_version" : "4",
	"identifier" : "1234567890", 
	"method" : "check_purchasability", 
	"result" : {
		"code" : "0000",
		"count" : 1,
		"product" : [ {
			"id" : "0000000020",
			"name": "开发者平台应用内商品名称", 
			"type": "one-time", 
			"kind": "consumable", 
			"price": 1100
		} ]
	} 
}
```

**Failure Response**

```json
{
	"api_version" : "4",
	"identifier" : "1234567890", 
	"method" : "request_product_info",
	"result" : {
		"code" : "3004",
		"message" : "请求失败"
	} 
}
```
### 请求查询购买记录（request_purchase_history）

**请求**

例）查询单项商品

	请求查询应用ID为“OA12345678”，购买商品ID为“0000000020”的商品有效性

```json
{
	"method" : "request_purchase_history", 
	"param" : {
		"appid" : "OA12345678", 
		"product_id" : ["0000000020"] 
	}
}
```

例）查询多数商品

	请求查询应用ID为“OA12345678”，购买商品ID分别为“0000000020”和“0000000021”的商品有效性

```json
{
	"method" : "request_purchase_history", 
	"param" : {
		"appid" : "OA12345678",
		"product_id" : [
			"0000000020", 
			"0000000021" ]
	} 
}
```

例）查询全部商品

	请求查询应用ID为“OA12345678”的商品全部购买记录

```json
{
	"method" : "request_purchase_history",
	"param" : {
		"appid" : "OA12345678"
	} 
}
```



**成功回应**

* 查询请求成功
* 购买商品的数量：2个
* 商品ID：0000000020
	* 商品类型：每项道具-消耗性商品
	* 可购买的商品数量：0个
	* 购买日：2012年12月1日（结束日不重要）
	* 查询状态：0000000020 查询购买商品的有效性——到期
* 商品ID：0000000021
	* 商品类型：包月支付商品
	* 可购买的商品数量：365（包月金额不重要）
	* 购买日：2012年12月1日
	* 终止日：2015年 12月31日
	* 查询状态：0000000021 查询购买商品的有效性——认证成功

```json
{
	"api_version" : "4",
	"identifier" : "1234567890",
	"result" : {
		"code" : "0000",
		"message" : "请求成功", 
		"count" : 2,
		"product" : [ {
			"id" : "0000000020",
			"name": "2011年职棒赛道具1000韩币", 
			"type": "one-time",
			"kind": "consumable",
			"validity": 0,
			"price": 1100,
			"startDate": "20121201173841",
			"endDate": "20121201173841",
			"status": {
				"code" : "PH02", 
				"message": "使用期间已到期。如果要继续使用，请再次购买后使用"
			}
		},{
			"id" : "0000000021",
			"name": "自动支付商品",
			"type": "auto-renewal-month ",
			"validity": 365,
			"price": 1100,
			"startDate": "20151201173841",
			"endDate": "20151231235959",
			"status": {
				"code" : "PH00", 
				"message": "已成功验证道具"
			} 
		}]
	}
}
```

**失败回应**

```json
{
	"api_version" : "4", 
	"identifier" : "1234567890",
	"method" : "request_purchase_history", 
	"result" : {
		"code" : "3004",
		"message" : "请求失败" 
	}
}
```

### 请求查询商品是否可购买（check_purchasability）

**请求**

	应用ID为“OA12345678”，购买商品ID为“0000000020”，请求查询商品是否可购买
	
```json
{
	"method" : "check_purchasability", 
	"param" : {
		"appid" : "OA12345678", 
		"product_id" : ["0000000020"] 
	}
}   

```

**成功回应**

	商品ID为“0000000020”，无法附加购买

```json
{
	"api_version" : "4",
	"identifier" : "1234567890", 
	"method" : "check_purchasability", 
	"result" : {
		"code" : "0000",
		"message" : "请求成功", 
		"count" : 1,
		"product" : [ {
			"id" : "0000000020", 
			"purchasability": false 
		}]
	} 
}   
```

**失败回应**

```json
{
	"api_version" : "4",
	"identifier" : "1234567890", 
	"method" : "check_purchasability", 
	"result" : {
		"code" : "3004",
		"message" : "请求失败" 
	}
}   
```

### 请求取消商品服务（change_product_properties）

**请求**

	应用ID为“OA12345678”，包月支付商品ID为“0000000021”，请求取消包月支付。

```json
{
	"method" : "change_product_properties", 
	"param" : {
		"appid" : "OA12345678", 
		"product_id" : ["0000000021"], 
		"action" : "cancel_subscription" 
	} 
}   
```

**成功回应**

- 已成功请求取消服务
- 商品ID：0000000021
- 商品状态：0000000021商品——取消成功

```json
{
	"api_version" : "4",
	"identifier" : "1234567890",
	"method" : "change_product_properties", 
	"result" : {
		"code" : "0000",
		"message" : "请求成功", 
		"count" : 1,
		"product" : [ {
			"id" : "0000000020",
			"status" : {
				"code": "CS00",
				"message" : "已成功取消包月自动支付商品 "
			} 
		}]
	}
}   
```

**失败回应**

```json
{
	"api_version" : "4",
	"identifier" : "1234567890",
	"method" : " change_product_properties",
	"result" : {
		"code" : "3004",
		"message" : "请求失败"
	} 
}   
```

<br>

# TID购买记录查询

**请求**

	查询在20160715通过 OA00027256商品所购买的12313和12324的支付

```http
http://iap.tstore.co.kr:8090/billIntf/billinglog/billloginquiry.action?DATE=20160715&APPID=OA00027256&TIDCNT=2&TID=12313|12324

```

**成功回应**

	购买2个T数据优惠券商品

```xml
<GXG_RES type="BillingLog">
	<result>
		<status>0</status>
		<detail>0000</detail>
		<message>查询成功</message>
		<appid>OA00285882</appid>
		<count>2</count>
		<billing_log>
			<item>
				<tid>20160709191552028174</tid
				<product_id>0901247195</product_id>
				<log_time>20160709191641</log_time>
				<charging_id>11111111111</charging_id>
				<charge_amount>33,000</charge_amount>
				<detail_pname>T数据优惠券 5GB</detail_pname>
				<bp_info/>
				<tcash_flag>N</tcash_flag>
			</item>
			<item>
				<tid>20160709191649869595</tid>
				<product_id>0901247195</product_id>
				<log_time>20160709191733</log_time>
				<charging_id>11111111111</charging_id>
				<charge_amount>33,000</charge_amount>
				<detail_pname>数据优惠券 5GB</detail_pname>
				<bp_info/>
				<tcash_flag>N</tcash_flag>
			</item>
		</billing_log>
	</result>
</GXG_RES>
```

**失败回应**

```xml
<GXG_RES type="BillingLog">
	<result>
		<status>9</status>
		<detail>9100</detail>
		<message>无与您请求的条件一致的信息</message>
		<appid>OA00285882</appid>
		<count>0</count>
	</result>
</GXG_RES>
```

<br>

# 电子发票验证API

**请求**

	查询在十分钟前通过 OA00012345商品所购买的 TSTORE0004_20150515102510XXXXXXXXXXXXXXX支付款项

```json
{
	"txid":"TSTORE0004_20150515102510XXXXXXXXXXXXXXX",
	"appid":"OA00012345",
	"signdata":"MIIH7QYJKoZIhvcNAQcCoIIH3jCCB9oCAQExDzANBglghkgBZQMEAMIIH7QYJKdDFDFFEFEFEFoZIhvcNAQcCoIIH3jCCB9oCAQExDzANBglghkgBZQMEA" 
}  
```

**成功回应**

```json
{
	"status" : 0,
	"detail" : "0000",
	"message" : "验证成功", 
	"count" : 1,
	"product" : [{
		"log_time" : "20120321154451", 
		"appid" : "OA12345678", 
		"product_id" : "0900012345", 
		"charge_amount" : 1000,
		"tid" : "201012226_01047637315_00000239",
		"detail_pname" : "用户商品名",
		"bp_info" : "X"}]
}

```

**失败回应**

```json
{
	"message":"电子发票数据无效", 
	"detail":"9113",
	"status":9
}

```
