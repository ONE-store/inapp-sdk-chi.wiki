## 术语介绍

|主要术语|说明|备注|
|:-----:|-----|-----|
|PID|为Product ID的简称，如果新增应用内商品，系统则会发行固有应用内商品的固有ID|留意与AID混淆|

<br>

## 客户端支持版本

|商店版本|备注|包名|支持版本|
|:-----:|:-----:|:-----:|-----|
|T store| - |com.skt.skaf.A000Z00040 | 版本名称：4.54，版本代码: 121以上 |
|Olleh Market | 预载版本 |com.kt.olleh.storefront |版本代码: 4101，版本名称: 4.1.01 以上 |
|Olleh Market | 安装版本 | com.kt.olleh.istore |版本代码: 4001，版本名称: 4.0.01 이상 |
|U+Store | LTE终端 | com.lguplus.appstore | Version Name = 02.00.00 / Version Code = 20000 以上 |
|U+Store |3G终端 | android.lgt.appstore | Version Name = 02.00.00 / Version Code = 20000 以上 |

<br>

## 选定商店(Deprecated)

以下内容不建议使用（Deprecated处理）
作为选定商店的分隔符，建议使用common方式。



```{http}
onestore://{store selection }/product/{product PID}?view_type={value}

```

|选定商店 | 假设 | 动作 |
|:-----:|-----|-----|
|common  |只安装一个应用商品客户端时  | 立即连接相应商店 |
|common |已安装两个以上应用商品客户端时  | 首先显示一个画面，可自行选择欲连接的商品|
|tstore<br /><br />ollehmarket<br /><br />uplusstore  |只安装一个应用商品客户端时 |如果已安装相应商店客户端，立即连接 <br /><br />如果未安装相应商店客户度昂，停止操作（无回应）|
|tstore<br /><br />ollehmarket<br /><br />uplusstore  |已安装两个以上医用商品客户端时 | 如果已安装相应商店客户端，立即连接 <br /><br />如果未安装相应商店客户度昂，停止操作（无回应）|

**示例**
```{http}

onestore://common/product/{product PID}?view_type={view_type}
onestore://tstore/product/{product PID}?view_type={view_type}
onestore://ollehmarket/product/{product PID}?view_type={view_type}
onestore://uplusstore/product/{product PID}?view_type={view_type}

```


<br>

# 关于URL scheme连接的引用
## 1.商品详细查看的引用
> command `onestore://common/product/{product id}?[view_type={view_type}]`

|Parameter|Type|Mandatory|Limit |sample|Description|    
|:-----:|:-----:|:-----:|:-----:|:-----:|-----|
|product id|String|M|十位数数字|`0000252337`|商品的PID（数字）|
|view_type|integer|O|1|`1`|view_type=1 : 转移到使用留言<br />view_view_type=2 : 转移到相关商品<br />view_view_type=3 : 自动安装|

> T自动安装功能是首先转移到详细页面，确认使用者后继续进行。（要安装A吗？）<br/>
> (1) 如果商品为已购买的商品，将进行自动安装（即使已装有，也会再次安装）
> (2) 如果商品为免费商品，且无购买记录，将生成购买记录，此后再进行自动安装 
> (3) I如果商品为收费商品，将转移到支付页面（由于未进行自动安装，不需要确认使用者提示窗)  <br/>

<br>

## 2. 商品搜索查看的引用

> command  `onestore://common/search/{query}`

|Parameter|Type|Mandatory|Limit |sample|Description|    
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|搜索词|String|M|10 digit number|`0000252337`|输入搜索词|

<br>

## 3. 请求更新

> command  `onestore://common/product/bg_update/{product id}`

|Parameter|Type|Mandatory|Limit |sample|Description|    
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|product id|String|M|十位数数字|`0000252337`|商品的PID（数字）|

### 请求更新时规格的参考事项
 1. 更新在Background进行，通过提示（Noti）告诉用户进程。
 2. 若已经装有最新版本，将无视对于更新的请求。
 3. 该动作只针对会员，只有ONE商店会员操作，系统才会有反应。
 4. 用户若不是会员，或者失败登录，将显示登录画面。
 5. 收费应用：已有购买记录才可启动。
 6. 免费应用：自动进行购买处理，并下载。 

<br>


## 4. 查询referrer统计

> command  `onestore://common/{Individual connection commands}?refType=(Int)&referrer=(STRING)&callerType=(INT)`

|refType|referrer|callerType|备注|
|:-----:|:-----:|-----|-----|
|1|package name|7: Android app<br />8: 网页浏览器<br />9: 短息(SMS)<br />10: 推送信息（GCM 等）<br />11: 广告网络 (T-AD 等）|通过应用呼叫时，建议使用包名（PKG Name）,除外都使用URL (UTF-8)呼叫 |
|2|URL|相同|相同|
|3|合作伙伴名称 + PID|如果与合作伙伴共同进行营销活动，建议使用该方法|

<br>

# 服务端API

## 使用包名（packageName）确认PID及版本名称

> command `http://m.onestore.co.kr/mobilepoc/api/getAppVersion.omp?pkgNm={Package Name}&deviceModelCd={Model name}&osVer={OS version}`

**Request Parameters**

|Parameter|Type|Mandatory|Limit |sample|Description|    
|:-----:|-----|:-----:|-----|-----|-----|
|pkgNm|String|M|`??100`|`com.nhn.android.search` | 应用的包名|
|deviceModelCd|String|O|`??100`|终端设备的型号|
|osVer|String|O|5|`6.0.1`|终端设备的OS版本|

**Response Parameters**

|Parameter|Type|Mandatory |sample|Description|    
|:-----:|:-----:|:-----:|-----|-----|
|menuId|String|M|`DP04202`|详细分类代码|
|menuNm|String|M|信息/常识|详细分类名称|
|game|T/F|M|`false`|是否为游戏分类|
|result| - | M | - | - |
|desc|String|M|`success`|结果信息|
|code|String|M|`000`|结果码（请见下面说明）|
|prodId|String|M|`0000252337`|商品PID  |
|title|String|M|`naver  - NAVER`|商品名称|
|verNm|String|O|`7.3.2`|版本名称，只有注册终端设备名称和OS版本才会显示|
|verCd|String|O|`732`|版本名称，只有注册终端设备名称和OS版本才会显示|
|topMenuId|String|M|`DP30`|最大分类代码|
|topMenuNm|String|M|`App`|最大分类名称|
|sellerNm|String|M|`NAVER Corp.`|销售者名称|

**不输入型号时回应**

```{json}
{
    "menuId": "DP04202",
    "game": false,
    "result": {
        "desc": "success",
        "code": "000"
    },
    "verNm": "",
    "verCd": "",
    "topMenuId": "DP30",
    "topMenuNm": "app",
    "menuNm": "information/common sense",
    "sellerNm": "NAVER Corp.",
    "prodId": "0000030320",
    "title": "naver  - NAVER"
}
```


**输入型号时回应**

```{json}
{
    "menuId": "DP04202",
    "game": false,
    "result": {
        "desc": "success",
        "code": "000"
    },
    "verNm": "7.3.2",
    "verCd": "732",
    "topMenuId": "DP30",
    "topMenuNm": "app",
    "menuNm": "information/common sense ",
    "sellerNm": "NAVER Corp.",
    "prodId": "0000030320",
    "title": "naver  - NAVER"
}
```
