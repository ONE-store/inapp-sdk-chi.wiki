**< NOTE >**

This documents are for ONE store IAP SDK v16(API v4).
If you are looking for the latest version of ONE store IAP SDK v17(API v5), please refer to the url below:

最新版本的IAP SDK文档 :
[https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn](https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn)

***


本文为Unity3D环境下安卓应用中的IAP SDK使用说明书。

Unity的基本Library（unity_adator）和测试应用，可至下载页面下载。

ONE商店所提供有关Unity的Library和测试应用，还提供其源代码和工程，建议开发商根据自己的需要修改使用。


> * [unity_adaptor](https://github.com/ONE-store/inapp-sdk/tree/unity_adaptor) : 将IAP适用于Unity的Library工程
> * [unity_sample](https://github.com/ONE-store/inapp-sdk/tree/unity_sample) : U使用unity_adaptor而实现的Unity应用工程

<br>

# 在Unity 3D中的应用内支付模型

## 与IAP SDK的关系
使用为应用内支付提供的Library（iap_plugin）即可。为了在Unity3D Layer中使用，制成了另一Library（unity_adaptor），这可在脚本文件（IapSample.cs）直接使用。

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/unity01.png)

<br>

## 关于Library的说明
|所提供的文档 |说明|备注|
|-----|-----|-----|
|libs/iap_plugin_[版本]_[创建日期].jar|IAP Library||
|libs/unity_adaptor_[版本]_[创建日期].jar|Unity3D Adaptor library||
|src/IapSample.cs|实现请求和回调的例子文档||
|src/AndroidManifest.xml|声明meta-data和Activity文档||
|src/Response.cs|对json格式结果进行解释时使用||
|src/Error.cs|对json格式结果进行解释时使用||
|src/Response.cs|对json格式结果进行解释时使用||

<br>

# 实现应用内支付
本文主要以unity_sample工程和IapSample.cs为主进行介绍。


## 将Library添加于Unity3D工程中

>将AndroidManifest.xml和Librari配置于/Assets/Plugins/Android中。

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/unity02.png)


## 初始化

```{c#}
	//-----------------
	// Initialize
	//-----------------
	unityPlayerClass = new AndroidJavaClass ("com.unity3d.player.UnityPlayer");
	currentActivity = unityPlayerClass.GetStatic<AndroidJavaObject> ("currentActivity");

	if (currentActivity != null) {
		// RequestAdapter 初始化
		// ---------------------------------
		// 函数parameter整理
		// ---------------------------------
		// (1) 回调类名称
		// (2) Activity Context
		// (3) 调式与否
		iapRequestAdapter = new AndroidJavaObject("com.onestore.iap.unity.RequestAdapter", "IapSample", currentActivity, false); //Release
		//iapRequestAdapter = new AndroidJavaObject("com.onestore.iap.unity.RequestAdapter", "IapSample", currentActivity, true); //Debug
	}
```

## 查询（Command）处理

>通过apRequestAdapter发送请求，并进行回调。

```{c#}
	//------------------------------------------------
	//
	// 函数parameter整理
	//
	//------------------------------------------------
	public void RequestPurchaseHistory() 
	{
		// ---------------------------------
		// 函数parameter整理
		// ---------------------------------
		// (0) 方法名称：购买记录查询
		// ---------------------------------
		// (1) 必要时显示UI
		// (2) appId
		// (3) productIds
		// ----------------------------------
		string[] productIds = {"0910024112"};
		iapRequestAdapter.Call ("requestPurchaseHistory", false, "OA00679020", productIds);
		//iapRequestAdapter.Call ("requestPurchaseHistory", true, "OA00679020", productIds); // 不显示UI，以Background运行
	}

	public void RequestProductInfo() 
	{
		// ---------------------------------
		// 函数parameter整理
		// ---------------------------------
		// (0) 方法名称：商品信息查询
		// ---------------------------------
		// (1) 必要时显示UI
		// (2) appId
		// ----------------------------------
		iapRequestAdapter.Call ("requestProductInfo", false, "OA00679020");
		//iapRequestAdapter.Call ("requestProductInfo", true, "OA00679020"); //不显示UI，以Background运行
	}

	public void RequestCheckPurchasability() 
	{
		// ---------------------------------
		// 函数parameter整理
		// ---------------------------------
		// (0) 方法名称 : 查询是否可购买
		// ---------------------------------
		// (1) 必要时显示UI
		// (2) appId
		// (3) productIds
		// ----------------------------------
		string[] productIds = {"0910024112"};
		iapRequestAdapter.Call ("requestCheckPurchasability", false, "OA00679020", productIds);
		//iapRequestAdapter.Call ("requestCheckPurchasability", true, "OA00679020", productIds); // 不显示UI，以Background运行
	}

	public void RequestSubtractPoints() 
	{
		// ---------------------------------
		// 函数parameter整理
		// ---------------------------------
		// (0) 方法名称：商品属性变更请求
		// ---------------------------------
		// (1) 必要时显示UI
		// (2)action（扣除道具）
		// (3) appId
		// (4) productIds
		// ----------------------------------
		string[] productIds = {"0910024112"};
		iapRequestAdapter.Call ("requestChangeProductProperties", false, "subtract_points", "OA00679020", productIds);
		//iapRequestAdapter.Call ("requestChangeProductProperties", true, "subtract_points", "OA00679020", productIds); // Background only without UI exposure
	}

	public void RequestCancelSubscription() 
	{
		// ---------------------------------
		// 函数parameter整理
		// ---------------------------------
		// (0) 方法名称：商品属性变更请求
		// ---------------------------------
		// (1) 必要时显示UI
		// (2) actiong（取消自动支付）
		// (3) appId
		// (4) productIds
		// ----------------------------------
		string[] productIds = {"0910042744"};
		iapRequestAdapter.Call ("requestChangeProductProperties", false, "cancel_subscription", "OA00697454", productIds);
		//iapRequestAdapter.Call ("requestChangeProductProperties", true, "cancel_subscription", "OA00697454", productIds); // // 不显示UI，以Background运行
	}


	//------------------------------------------------
	//
	// Command - Callback
	//
	//------------------------------------------------
	public void CommandResponse(string response) 
	{
		Debug.Log ("[UNITY] CommandResponse >>> " + response);
		// Parsing Json string to "Reponse" class
		Response data = JsonUtility.FromJson<Response> (response);
	}

	public void CommandError(string message) 
	{
		Debug.Log ("[UNITY] CommandError >>> " + message);
		// Parsing Json string to "Error" class
		Error data = JsonUtility.FromJson<Error> (message);
	}
```


## 支付（Payment）处理

```{c#}
	//------------------------------------------------
	//
	// Payment - Request
	//
	//------------------------------------------------
	public void RequestPaymenet()
	{
		// ---------------------------------
		// 函数parameter整理
		// ---------------------------------
		// (0) 方法名称：购买请求
		// ---------------------------------
		// (1) appId
		// (2) productId
		// (3) proudtName
		// (4) tId
		// (5) bpInfo
		// ----------------------------------
		iapRequestAdapter.Call ("requestPayment", "OA00679020", "0910024112", "UNITY支付", "TID_0123", "BPINFO_0123");
    }



	//------------------------------------------------
	//
	// Payment - Callback
	//
	//------------------------------------------------
	public void PaymentResponse(string response) 
	{
		Debug.Log ("[UNITY] PaymentResponse >>> " + response);
		// Parsing Json string to "Reponse" class
		Response data = JsonUtility.FromJson<Response> (response);
		// Try ReceiptVerification
		iapRequestAdapter.Call ("verifyReceipt", "OA00679020", data.result.txid, data.result.receipt);
	}

	public void PaymentError(string message) 
	{
		Debug.Log ("[UNITY] PaymentError >>> " + message);
		// Parsing Json string to "Error" class
		Error data = JsonUtility.FromJson<Error> (message);
	}
```

## 电子发票验证处理

```{c#}
	//------------------------------------------------
	//
	// 电子发票验证请求
	//
	//------------------------------------------------
	public void VerifyReceipt() 
	{
		// ---------------------------------
		// 函数parameter整理 
		// ---------------------------------
		// (0) 方法名称：购买请求
		// ---------------------------------
		// (1) appId
		// (2) txId
		// (3) signData
		// ----------------------------------
		iapRequestAdapter.Call ("verifyReceipt", appId, txId, signData);
	}


	//------------------------------------------------
	//
	// 电子发票验证回调
	//
	//------------------------------------------------
	public void ReceiptVerificationResponse(string result) 
	{
		Debug.Log ("[UNITY] ReceiptVerificationResponse >>> " + result);
		// Parsing Json string to "VerifyReceipt" class
		VerifyReceipt data = JsonUtility.FromJson<VerifyReceipt> (result);
	}

	public void ReceiptVerificationError(string message) 
	{
		Debug.Log ("[UNITY] ReceiptVerificationError >>> " + message);
		// Parsing Json string to "Error" class
		Error data = JsonUtility.FromJson<Error> (message);
	}
```


## 结束处理

```{c#}
iapRequestAdapter.Call ("exit");
```


## 对结果的解析（Parse）

所有以Unity layer传递的结果都以json格式的string传递。

并且，为了帮助对结果的解析，还以C#文档提供数据类，可能会成为解析结果。

* Response.cs : 包含请求（查询、支付）解析结果的数据类
* VerifyReceipt.cs : 有电子发票验证结果的数据类
* Error.cs : 有错误结果的数据类

>  要在 **[unity_sample](https://github.com/ONE-store/inapp-sdk/tree/unity_sample)**中解析，请使用在Unity版本5以上提供的JsonUtility 类。
>
>如果使用以下版本，请使用已有的Json Parser进行解析。

### Response例子（支付）

成功结果相同于应用内支付SDK传送的结果，可通过 **[请求及回应例子](./IAP-Sample-Specification)**来确认。

```{json}
{
	"api_version":"4",
	"identifier":"1477984099815",
	"method":"purchase",
	"result":
		{
			"code":"0000",
			"message":"请求成功",
			"count":1,
			"txid":"TSTOREXXXX_..",
			"receipt":"......."
		}
}
```

### 错误案例（支付）

如果出现错误，使用以下值，采取选择性传递。

* requestId : 请求标识符
* errorCode : 对请求的错误代码
* errorMessage : 对错误的结果信息


> 有时，会有无法传递的值，请留意。

```{json}
{
	"requestId":"",
	"errorCode":"-1001",
	"errorMessage":"Service has not allowed."
}
```


<br>

# 修改方法

>根据开发商条件，有时需要修改unity_adaptor Library。
>
>遇到这种情况，通过修改 **[工程](https://github.com/ONE-store/inapp-sdk/tree/unity_adaptor)**创建unity_adaptor Library。 
>

## 工程结构

```{java}
├── build.gradle
├── gradle
│   └── wrapper
│       └── gradle-wrapper.jar
├── gradlew
├── gradlew.bat
├── library
│   ├── build.gradle
│   ├── libs
│   │   ├── classes.jar
│   │   └── iap_plugin_[版本]_[创建日期].jar
│   ├── proguard-rules.pro
│   └── src
│       └── main
│           ├── AndroidManifest.xml
│           ├── java
│           │   └── com
│           │       └── onestore
│           │           └── iap
│           │               └── unity
│           │                   ├── AbsCallbackAdapter.java
│           │                   ├── MainActivity.java
│           │                   ├── MessageMaker.java
│           │                   ├── ReceiptVerificationCallbackAdapter.java
│           │                   ├── RequestAdapter.java
│           │                   └── RequestCallbackAdapter.java
│           └── res
│               └── values
│                   └── strings.xml
└── settings.gradle
```


## 关于主要文档的说明
|文档|说明|备注|
|-----|-----|-----|
|RequestCallbackAdapter.java|从Unity Layer接收请求后，定义回调方法。||


## Library创建方法
>在工程中，通过以下指令创建gradle。
>
>./gradlew buildUnityAdaptorJar
>
>其结果在以下路径中。
>
>unity_adaptor/library/build/outputs/aar/unity_adaptor_[version]_[build date].jar
