**< NOTE >**

This documents are for ONE store IAP SDK v16(API v4).
If you are looking for the latest version of ONE store IAP SDK v17(API v5), please refer to the url below:

最新版本的IAP SDK文档 :
[https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn](https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn)

***


# 关于本文
* 本文以开发者角度，简单地编写了ONE商店所提供的支付解决方案（安卓SDK）和与服务器API连接的内容。
* 本文所编写的商业流程是ONE商店所建议的方式，开发商可以根据各系统特征适当变更进行开发。
* 各功能的详细内容，可以通过ONE商店开发者平台的正式指南确认。


# 术语定义
* IAP(In-App Purchase，应用内支付):应用内收费商品支付
* 开发商(Merchant): 是连接ONE商店提供的支付解决方案，提供支付服务的厂商
* 应用内商品（Product ID, 以下称 PID）：开发商发布的应用内销售的商品，该商品与ONE商店提供的商品ID以1对1的方式对应
* IAP SDK（以下称SDK）:是一种为连接安卓客户端支付服务的library，以.jar文档形式提供
* IapPlugin: 与IAP SDK相同
* 支付业务（Transaction） : 是指各支付的详细内容和整体步骤
* TXID : 是支付完毕后SDK提供的返回值，是ONE商店对各项支付所赋予的固有ID
* TID : 不同于TXID，是开发商对各项支付所赋予的固有ID
* 电子发票：是支付完毕后，SDK传递的返回值，也是支付详细内容的电子签字值


# ONE商店IAP的主要特征
* 根据应用内商品类型，可以设置不准重复购买，并可以控制购买时间 
>* 对支付完毕的商品无“使用完毕”或“消费”的概念
>* 开发商在应用服务器（Billing）中，有必要管理商品可使用与否的记录
* 支付完毕与否只有通过终端（SDK的相应）才可得知
>* 在支付完毕后的SDK的回应值当中，若开发商有需求，需自行保存加以管理
>* 今后对各项支付将提供服务器间通知（Server to Server Notification）


# 预先准备事项及开发流程
* 建立开发者平台的开发商账号
* 填写及生成应用及商品信息
* 在测试环境中连接SDK进行开发
* 申请应用的审核，并转换商品销售状态
>* 在Live模式（SDK的商用模式）中，商品只有通过ONE商店支付审核才能正常进行支付服务


# ONE商店所建议的开发流程
* 将SDK连接于实际终端APP开发支付功能
* 呼叫SDK提供的各种 Command API，确认返回正确与否
* 呼叫 ONE商店提供的Server to Server API，确认返回正确与否


# IAP SDK：连接支付功能（ Android 用）
* 为连接安卓终端而设置初期环境及整体内容见下面链接
>* [IAP Developer Guide](https://github.com/ONE-store/inapp-sdk/wiki/IAP-Developer-Guide) 
* 支付处理流程
>* 如下图IapPlugin等于SDK，安装于终端的APP等于YourApp
>* 下图中请求支付以及回应时其参数（Parameter）只标示必要的信息
>* 如果正常接收了来自SDK的回应，如下图显示，部分值（第3项，最低要求）需要传输至应用的服务器进行处理

![【图1】. SDK请求支付处理过程름](http://tstore.rbipt.com/one_store_v1_web/img/git_img/pic1-201704.jpg)

【图1】SDK请求支付处理过程


* 支付请求（SDK提供）时，呼叫IapPlugin.sendPaymentRequest API
>* 详见 : [sendPaymentRequest](https://github.com/ONE-store/inapp-sdk/wiki/IAP-SDK-Reference#1-sendpaymentrequest-1)
>* 分析各个请求参数（Parameter）的内容

|Parameter|Type| 必要 | 说明 | 
|:-----:|:-----:|:-----:|-----|
|appId |string|O|- 在开发者平台中创建发行的APP的ID<br />-十位数固定值（以“OA”开头<br />ex) OA00001234|
|pId |string|O|- - 在开发者平台中创建发行的APP内商品的ID值<br />- 十位数固定值<br />ex) 0900001234(以“09”或“00”开头)|
|productName |string|X|- 开发商自行创建并标示于支付页面的商品名称 <br />- pld虽相同，但开发者有活动等需要临时变更商品名称时可以使用 <br />ex) “金币100”  “金币120（奖励20）”<br />- 有多种商品，但如果金额一样，先设置一个pld，然后可选用各种商品名称|
|tid |string|X|- 开发商在支付阶段发行的支付固有ID <br /> （这是由开发商发行管理的支付transaction值，而非等同于ONE 商店发行的txid值）<br />****- 当使用tid时，可以通过服务器所提供的‘查询tid购买记录’API进行查询购买的记录，是否支付不会给予其影响。<br />（详见服务端API的说明）****|


* 有关支付的回应（由SDK提供）将接收requestCallback 对象。
>* 回应格式（实际开发时为“class object”格式）

```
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

>* 分析各个回应参数的内容

|Parameter|Type|必要|说明| 
|:-----:|:-----:|:-----:|-----|
|code|string|O|- 支付处里状态值，支付成功时为“0000”<br />- 除了“0000”以外的回应值，可视为支付失败<br />- 建议：需在开发商服务器（DB）中保存管理|
|txid|string|O|-ONE商店发行的支付固有ID<br />-支付成功的款项，可以至开发者平台结算页面确认 <br />- 可用于结算、核对、客户管理处理等运营业务<br />- 必要：需在开发商服务器中保存管理| 
|receipt|string|O|-支付时发行的电子发票（电子签名）值，可用于确认支付数据伪造等违法支付与否<br />-各个支付项目的电子发票数据值为5K byte以内<br />-强力建议：不可保存管理相应值本身，并不可反复呼叫| 
|product|string|O|- 支付时商品信息<br />- 建议：确认与实际开发商认知的商品ID价格一致与否| 

>* 回应代码值参见 : [AP Reference Result Code](https://github.com/ONE-store/inapp-sdk/wiki/IAP-Reference-Result-Code)


* 实际支付处理流程
>* 相较于【图1】，在开发商的APP中发生购买请求时，向开发商的服务器（YourServer）发送支付请求内容
>* 开发商服务器先确认用户所请求的商品购买与否、用户账号状态等后，生成开发商自己的购买业务

![图2. 实际支付请求流程](http://tstore.rbipt.com/one_store_v1_web/img/git_img/pic2-201704.jpg)

【图2】实际支付请求流程

>* 购买业务 有可能以如下值组成（有必要在开发商DB中保存管理）
>>* TID : 开发商发行的唯一购买ID
>>* 用户（玩家 ）ID : 开发商所管理的用户ID
>>* 商品ID: 由PLD或为开发商所管理的商品ID
>>* 其他：销售时临时设置的商品名称或价格

* 注意事项
>* 支付过程中，若有终端本身问题（资源不足或网络问题等），有可能无法获得SDK的支付结果
>>* 有必要利用筛选性查询SDK购买记录、 作为服务端 API的TID购买记录查询功能等开发修复逻辑以激活（发放、配送）商品。
>* 可根据所处环境及商品的ID分别管理销售状态，在商用环境下，如果出于无法销售的状态，将限制支付。


# DK : 订单查询等API连接
* SDK将提供与支付相关的附加API信息，在应用（终端）中可以利用SDK的API查询最终支付情况。
* 相关链接
>* API格式 : [sendCommandRequest](https://github.com/ONE-store/inapp-sdk/wiki/IAP-SDK-Reference#2-sendcommandrequest)
>* 购买记录API : [request_purchase_history](https://github.com/ONE-store/inapp-sdk/wiki/IAP-Sample-Specification#request_purchase_history)
* 建议流程如下
>* 用户在支付进行中，由于用户终端的非正常性关机等原因未收到支付结果（ response ）时，用户终端APP里很有可能发生虚拟物品未发放（未激活）状况
>* 在APP关闭后再启动的时刻呼叫IapPlugin.sendCommandPurchaseHistory API，获取各个商品ID购买记录后，与开发商相应服务器的购买记录核对，可补给用户未发放的商品

![图3.通过终端（SDK）支付记录查询](http://tstore.rbipt.com/one_store_v1_web/img/git_img/pic3-201704.jpg)

【图3】通过终端（SDK）支付记录查询


* 请求参数
>* 以APP ID为准，可进行全部购买记录查询（可进行各别商品查询）

```
{
    "method" : "request_purchase_history",
    "param" : {
        "appid" : "OA12345678"
    } 
}
```

* 回应参数
>* 可以确认订单商品的目录，可使用validity值，设置重复购买与否及使用状态（通过 IapPlugin.change_product_propertie扣除 validity 值 ）

```
{
    "api_version" : "4",
    "identifier" : "1234567890",
    "result" : {
        "code" : "0000",
        "message" : "已成功请求.", 
        "count" : 2,
        "product" : [ {
            "id" : "0000000020",
            "name": "2011 职业棒球道具 1000韩元", 
            "type": "one-time",
            "kind": "consumable",
            "validity": 0,
            "price": 1100,
            "startDate": "20121201173841",
            "endDate": "20121201173841",
            "status": {
                "code" : "PH02", 
                "message": "使用期间已到期。如果要继续使用，请在购买后使用。"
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
                "message": "已成功验证道具."
            } 
        }]
    }
}
```

* 注意事项
>* 不建议在APP进行状态中（不是初期启动时刻），反复呼叫API的逻辑

***
到现在介绍了安卓SDK连接方法，下面将介绍ONE商店提供的服务器API。开发商可自行选择是否与服务器API连接，即使不连接也不会影响支付进程，但为了进一步提高服务效率，建议与服务器API连接。


# 连接服务器API（服务端）：电子发票验证
* 电子发票为各别支付详细内容的电子签名（ Digital Signature），由于有可确认支付 业务本身伪造与否功能，因此可以辨别非正常支付与否
* 相应功能由SDK和服务器分别提供同样功能的API，鉴于安全性和运营性，建议与服务器API连接
* 详见：https://github.com/ONE-store/inapp-sdk/wiki/IAP-Reference-Server-API#%EC%A0%84%EC%9E%90-%EC%98%81%EC%88%98%EC%A6%9D-%EA%B2%80%EC%A6%9D-api
* 建议流程如下
>* 1）支付成功，电子发票从终端（SDK）传至APP，APP将相应数据传至APP服务器 
>* 2-3）APP服务器通过ONE商店电子发票验证API，验证所获取数据是否有误
>* 3-4）如果电子发票验证结果无误（status=0），将发放道具

![图4.电子发票验证流程](http://tstore.rbipt.com/one_store_v1_web/img/git_img/pic3a-201704.jpg)

【图3】电子发票验证流程


* 主要请求参数分析
>* 以 HTTP/JSON格式向ONE商店支付服务器传送以下内容

```
{
    "txid":"TSTORE0004_20150515102510XXXXXXXXXXXXXXX",
    "appid":"OA00012345",
    "signdata":”MIIH7QYJKoZIhvcNAQcCo … ozANBglghkgBZQMEA" 
} 
```

>* signdata值为支付完成后SDK返回的电子发票值，支付完毕后要通过上述API进行验证，不建议进行反复性呼叫

* 主要回应参数分析
>* 以 HTTP/JSON回应以下内容

```
{
    "status" : 0,
    "detail" : "0000",
    "message" : "已正常验证", 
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

>* status=0 and detail=”0000”意味着电子发票数字本身无伪造，开发商有必要与所认知的商品价格、TID、product_id等信息核对，判断返回值是否有误（建议）

* 注意事项
>* 电子发票是对各项支付发行的固有电子签名值，可用于确认支付伪造与否
>* 只有支付取得成功，才可发行电子发票，不能用于确认相应支付的最新状态


# 连接服务器API: TID购买记录查询
* TID是操作支付时，开发商发行的购买ID（支付ID），在ONE商店支付流程启动之前生成，鉴于开发商已认知相应值，其不同于支付成功后能获取的电子发票（由ONE商店发行）
* 开发商在支付完毕或未知支付完毕与否之时，可以呼叫TID购买记录查询API，确认支付成功与否
* 参考链接：https://github.com/ONE-store/inapp-sdk-eng/wiki/IAP-Reference-Server-API#tid-%EA%B5%AC%EB%A7%A4%EC%9D%B4%EB%A0%A5-%EC%A1%B0%ED%9A%8C-api

* 建议流程如下
>* 所建议的支付呼叫时机是支付完毕后，如同电子发票验证流程（见图3）
>* 如果开发商APP或服务器因为未收到终端的支付结果，而无法得知最终支付状态，如以下图可以通过 batch查询状态或实现同步

![图4.TID TID购买记录查询](http://tstore.rbipt.com/one_store_v1_web/img/git_img/pic4-201704.jpg)

【图4】TID购买记录查询

>* 用户的终端或APP发生非正常性关机现象后，在过一段时间后再启动之时，可从APP服务器收到支付商品信息实现相应购买的复原
* 注意事项
>* 相应API完成支付之时，或尚无法得知支付结果时，建议进行最基本的呼叫
>* APP最初loading之时、进入商店之时、变更用户之时等，如果可归属于APP的流程，将会成为 traffic符合以及服务故障等的原因 
>* 电子发票的用都一致，不建议重复使用


# ONE商店所建议的支付流程（SDK+服务器API）
* 【图5】是连接ONE商店IAP支付系统时的建议流程，支付成功（5）后的电子发票验证作为选项，开发商自行决定连接与否
* 由于终端支付进程（3-4）中的问题而未收到支付结果时，通过TID购买记录查询，可以复原支付状态
>* TID购买记录查询是通过batch或开发商操作，可考虑是否有必要实现支付记录的复原

![图5.ONE商店所建议的支付流程](http://tstore.rbipt.com/one_store_v1_web/img/git_img/pic5-201704.jpg)

【图5】ONE商店所建议的支付流程


* 用户在支付进行中出错而未收到道具时，作为对应方法，可使用上述TID购买记录查询，也可利用SDK所提供的购买记录查询API（ IapPlugin.request_purchase_history ）考虑用户未能接收道具时的复原逻辑
>* 详见【SDK: 订单查询等API连接】部分

