# 预先准备

## SDK下载 

ONE商店为开发者提供library、源代码、测试用APK。

 * [下载页面](./IAP-Download)

指南文件可在网站确认，不另发布。
示例代码在GitHub共享，不另发布。
 * [示例代码页面](https://github.com/ONE-store/inapp-sdk-eng)
 * Clone URL : https://github.com/ONE-store/inapp-sdk-eng.git

工程以branch区分，区分方式如下。
 * [master](https://github.com/ONE-store/inapp-sdk-eng/tree/master) : 基本说明
 * [iap_sample_dev](https://github.com/ONE-store/inapp-sdk-eng/tree/iap_sample_dev) : 是适用IAP而体现的应用工程
 * [unity_adaptor](https://github.com/ONE-store/inapp-sdk-eng/tree/unity_adaptor) :为在Unity环境中适用IAP的sample library工程
 * [unity_sample](https://github.com/ONE-store/inapp-sdk-eng/tree/unity_sample) : 适用unity_adaptor而体现的Unity应用工程


*GitHub is the name of the program (website) that provides the guide. 


IAP library如果需要变更服务政策、新增功能或修补错误，可以进行非定期性更新。IAP库有更新，会在ONE商店开发者平台的公告栏提示相关信息，并向ONE商店开发者平台的开发者发送电子邮件进行公告。
开发者要开发APP，必须使用在ONE商店开发者平台的最新Library进行开发。否则无法操作应用内购买，并开发的应用无法注册于ONE商店开发者平台。


## 应用内商品注册

如果要使用IAP，必须有商品的AID和应用内商品ID，因此，开发者有必要提早注册欲在开发者平台销售的商品和应用内商品。应用内商品类型如下。

> 获取AID即可，不必提早上传APK文档。

ONE商店支付系统不同于谷歌IAB，必须提早区分应用内商品类型，并没有开发者直接消费（consume）处理概念。

|区分|内容|备注|
|-----|-----|-----|
|消耗性商品|可随时再购买或反复购买的商品|不消费也可以反复购买|
|永久性商品|只可购买一次，无法再次购买的商品||
|期间性商品|购买一次后，在特定期间内无法再次购买的商品|剩余期间可在SDK中通过查询确认|
|包月自动支付商品|每月自动付一定金额的商品，最长为一年 |要解除该功能，可以在SDK通过查询变更有关状态|

> 不建议使用正版切换商品

### 注册方法

应用内商品注册方法共有二种，为统一注册和各别注册。

#### 应用内商品统一注册
 
 应用内商品目录（CSV）可先在GoolePlay开发者凭条、NAVER应用商店开发者平台等下载，简单地编辑后统一注册。
 
 1. 在他公司开发者平台中下载应用内商品目录
 1. 下载ONE商店开发者平台的上传格式或者点击链接  [图中①](http://dev.onestore.co.kr/devpoc/reference/attach/inapp-excel-sample-kr.xlsx/TstoreDevCenter/FAQ_googlePlay2ONEstore) **(Refer to ① in the picture)**
 1. 将他公司CSV文档复制后贴在格式中
 1. 将文档（Xls）上传于ONE商店开发者平台 (图中②) **(Refer to ② in the picture)**
 1. 确认所注册的应用内商品AID和商品ID
 


![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_inapp_products_csv.png "Registering In-app products by uploading csv file.png")



#### How to Register In-App Products Individually

Log in to ONE store developer center, go to [Apps] menu, and register an In-App by clicking [Register App].

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_app.png "Registering Application.png")

- - - 

Register an In-App product at **[In-App]**
> Before registering an In-App product, you are required to register payment and financial information, including bank account information
> 
![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_inapp_product.png "Registering In-app product.png")
- - - 

Click [Register In-App] to enter In-App information.

* Enter In-App product title in [In-App Title] and select the type of the In-App.
* The In-App path is used later for review by ONE store developer center. Type in the path where the corresponding product is located.
* Enter the product price including VAT in [Basic Price] of In-App.
* When all inputs are complete, click [Save] button.

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_inapp_information.png "Detailed information for In-app product.png")

- - - 
Check the registered In-App item, "AID" and "product ID".

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_product_id.png "How to find the AID and PID.png")


## Download ONE store & service App 

ONE store IAP vesion 4 works normally when the latest versions of ONE store App and ONE store service are installed on the user’s mobile device.

Once ONE store app is executed, ONE store service is automatically downloaded.

If the ONE store app is not installed on the Android device for development, you can download the app at: http://m.onestore.co.kr/mobilepoc/main/main.omp

<br>

# In-App Purchase Model

You need to consider model before using IAP SDK. Here, the model means a whole flow taking into account the items below: 

 - Purchase (payment) through the IAP SDK
 - Authentication for purchase (payment) 
 - How to get permissions within an App 

## Built-in Model

The built-in model is used to immediately deliver an In-App product through an App alone installed on the Smartphone without connecting to the App server.

This model unlocks the In-App embedded in and purchased through the App once the payment is completed.

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/img_builtin_model.png "Built-in Model.png")

**Flow**
1. An App calls the IAP API to request a payment
1. IAP Plug-in sends a payment request to IAP server, and the IAP server processes the request and delivers the payment result.
1. The IAP Plug-in passes the payment result to the App.
1. The purchased In-App product is approved to be used
<br>**[caution]**
 > Flows of 3-1 and 3-2 are strongly recommended where the App approves the In-App to be used after receiving the payment result and verifying **TxID (Transaction Identifier) e-Receipt**.

## Server Model

The server model allows an App to connect to the App server after the payment for an In-App purchase is completed. The model is used either to request and receive permission for the use of the In-App product or to download the corresponding product. 

ONE store provides **TID Purchase History API** and **TxID e-Receipt Verification API** for you to identify the permission in the App server in real-time by checking the purchase history in the IAP server in real-time. 

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/img_server_model.png  "Server Model.png")

**Flow**
 1. An App calls the IAP API to request a payment.
 1. IAP Plug-in sends a payment request to IAP server, and the IAP server processes the request and delivers the payment result.
 1. The IAP Plug-in passes the payment result to the App.
 1. The App sends a request to the App server to confirm permission to use the purchased In-App
 1. The App server confirms the permission. 
 1. The use of the In-App item is approved according to the confirmation made by the App server.
<br>**[caution]**
  > Flow of 5.1 is strongly recommended where the App server approves the use of the In-App product after sending a request to the IAP server to re-confirm the purchase. 

<br>

# Implement In-App Purchase (with IAP SDK)

The IAP SDK is a development tool to support ONE store payment feature for an App.  
Library is provided in two types as seen below (currently, providing ‘. aar’ is under consideration).


> * Android Library (.aar)
> * Java Library (.jar)

The IAP SDK is provided in .jar for Android and structured as follows:

```
iap_plugin folder
    L iap_plugin_[version].aar
    L iap_plugin_[version].jar
```

> For more detail, refer to  [Reference](./IAP-SDK-Reference) and [Sample Code](./IAP-Reference-Result-Code)

<br>

## Set up Library
Locate the library included in the IAP SDK in a proper position as seen below: 

> ex: [Project folder]/app/libs/

Set up Build Script(ex: app/build.gradle) file to include the library. 

 - Java Library (.jar)
```{gradle}
dependencies {
    compile files('libs/iap_plugin_[version]_[build date].jar')
}
```
 - Android Library (.aar)
```{gradle}
allprojects {
    repositories {
        flatDir {
            dirs 'libs'
        }
    }
}

dependencies {
    compile(name:'iap_plugin_[version]_[build date]', ext:'aar')
}

```

## Set up AndroidManifest.xml

IAP version information must be set up in AndroidManifest.xml file for the normal operation of the IAP module. 
If the information below is not set, normal operation will not work and App uploading will fail.
From version 16.XX onward, you don’t have to declare permissions related to the IAP SDK in AndroidManifest.xml..

> In addition, you will also no longer need to implement runtime permissions for the SDK since the SDK processes response to the runtime permissions.


### Set up iap:api_version
The App must set up all listed meta data. The value of **name** is fixed, however the value of **value** changes according to the API version.

> As for version 16.XX.XX, enter the meta data as seen below.

```{xml}
<application ...... >
   <meta-data
      android:name="iap:api_version" 
      android:value="4" />
```

### Changes in Orientation

At the time when requests for payment or query (if UI is exposed) are made, Payment Activity with the portrait attribute is shown. 

If the Payment Request Activity has the landscape attribute, the event that fetches changes to the system environment will take place. If there are no special settings, lifecycle functions (ex: onDestroy) can be called. 

If IapPlugin instance and callback instance are regenerated in the Activity, a problem could occur where the callback is not received. 

> You can easily solve the problem by setting the value of configChanges as seen below in the Activity, which uses IapPlugin

```{xml}
<activity 
    ...
    android:configChanges="orientation|screenSize" />
```


<br>

## Package

The IAP SDK provides three main packages. All can be implemented by using the com.skplanet.dodo package alone. 


In the previous versions, helper and pdu packages were separately provided to help the implementation. API_VERSION 4 does not require the use of these packages. However, the packages with enhanced reliability are included in the SDK to take into account backward compatibility.

|Component |Description |
|-----|-----|
|com.skplanet.dodo | This has a class required for implementation 
|com.skplanet.dodo.helper | This is provided for the previous versions
|com.skplanet.dodo.pdu | This is provided for the previous versions


<br>

## Class

The IAP SDK uses an asynchronous method where requests are made to IapPlugin and results are delivered through listener. 

The developer has to define and implement proper processing depending on the In-App purchase request/callback result.

<br>

### IapPlugin Class 

Requests can be made via this IapPlugin Class. The Class can have duplicate objects, and each object is set up with Development/Release.

>When it is finished, exit() method must be called. If requests are made to IapPlugin after the exit() method is called, runtime exception occurs. 

```{java}

/**
 * Create IapPlugin objects for requests 
 */
IapPlugin getPlugin(Context context, String pluginmMode)

...

// For debug
//mPlugin = IapPlugin.getPlugin(activity, IapPlugin.DEVELOPMENT_MODE);

// For commercialize
mPlugin = IapPlugin.getPlugin(activity, IapPlugin.RELEASE_MODE);
```


```{java}

/**
 * Payment request (recommended)
 */
String sendPaymentRequest(IapPlugin.RequestCallback requestCallback, PaymentParams params)


/**
 * Payment request
 */
Bundle sendPaymentRequest(String appId, String pId, String productName, String tId, String bpInfo, IapPlugin.RequestCallback requestCallback)
```

```{java}

/**
 * Check purchase history
 * Checking single and multi products is allowed
 */
String sendCommandPurchaseHistory(IapPlugin.RequestCallback requestCallback, ProcessType type, String appId, String... productIds)
```

```{java}

/**
 * Get title/description
 */
String sendCommandProductInfo(IapPlugin.RequestCallback requestCallback, ProcessType type, String appId)
```

```{java}

/**
 * Check purchase availability
 * Checking single and multi products is allowed
 */
String sendCommandCheckPurchasability(IapPlugin.RequestCallback requestCallback, ProcessType type, String appId, String... productIds)
```

```{java}

/**
 * Change the status of purchased product
 * Request to cancel subscription and deduct the points of consumable products
 */
String sendCommandChangeProductProperties(IapPlugin.RequestCallback requestCallback, ProcessType type, String appId, String action, String... productIds)
```

```{java}

/**
 * Function for e-receipt verification
 */
void sendReceiptVerificationRequest(String appId, String txId, String signData, ReceiptVerificationTask.RequestCallback callback)
```

```{java}

/**
 * Termination function
 * After that, send(request) is unavailable (IllegalStateException occurs)
 */
void exit()
```

<br>

### IapPlugin.RequestCallback Interface

```{java}

public interface RequestCallback {
    void onResponse(IapResponse data);
    void onError(String reqid, String errcode, String errmsg);
}
```
Callback for requests (query/payment) must implement the corresponding interface.

> The use of IapPlugin.AbsRequestCallback is recommended instead of the direct implementation of the interface.

<br>

### IapPlugin.AbsRequestCallback Abstract Class

This abstract class implements IapPlugin.RequestCallback interface and receives request results.
If the interface is directly implemented, JSON results can be acquired in the full string text, and parsing must be implemented separately. 

If IapPlugin.AbsRequestCallback abstract class is implemented as seen below and passed as parameters at the time of request (query, payment), the request results can be received in the type of Data Class. 


> Listener is managed as WeakReference, so a listener must not be created and passed as an anonymous class within method. 
> (As of SDK v16.03.00 release, the listener is managed as StrongReference. So the mentioned above is not applicable) 

```{java}

private IapPlugin.AbsRequestCallback mAbsRequestCallback = new IapPlugin.AbsRequestCallback() {
        @Override
        protected void onResponse(Response response) {
            // Receive normal responses 
        }

        @Override
        public void onError(String reqid, String errcode, String errmsg) {
            // Error occurs
        }
    };
```

<br>
Error codes and messages are passed through onError() method in RequestCallback interface.

> Refer to Reference for onError codes and the definition of messages.
> 
- reqid : request ID
- errcode: error code
- errmsg: error message

<br>

### Response Class

This class has the response to your request. The response result includes object-type values. It is sent as parameters on the onResponse call (callback) of IapPlugin.AbsRequestCallback. 
This class converts the string-type results received from the server into the type of data class. 

In the previous versions, developers directly convert the results through the helper package in the sample project. However, a modification is made in the version (16.xx.xx) onward to pass the converted results to the developer.
All the fields allow direct access as public.

> All the fields could be null. If information is not received from the server, the default value will be null. 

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

### ProcessType Enum 

This enum defines the type of request processing.
```{java}

public enum ProcessType {
    BACKGROUND_ONLY,
    FOREGROUND_IF_NEEDED,
}
```

It is recommended to set FOREGROUND_IF_NEEDED by default.
In some cases, UI exposure is requested in the processing of request. For instance:


- Permission request screen
- ONE store service(OSS) installation request screen
The cases mentioned above exist. If you want stop the request in these cases and receive error, request BACKGROUND_ONLY.

<br>

## <span id="example_request">Example(Request)</span>

- Initialization

```{java}

// Declare IapPlugin reference
private IapPlugin mPlugin;

// Declare and create class to receive request results (query/payment)
private IapPlugin.AbsRequestCallback mAbsRequestCallback = new IapPlugin.AbsRequestCallback() {
	@Override
	protected void onResponse(Response response) {
		// Callback
	}

	@Override
	public void onError(String reqid, String errcode, String errmsg) {
		// Error
	}
};

...

// Create object and save reference for requests
mPlugin = IapPlugin.getPlugin(activity, IapPlugin.RELEASE_MODE);

```

- Payment Request

```{java}

// Create PaymentParams object for payment
PaymentParams params = new PaymentParams.Builder("OA00123456", "0910012345").build();

...

// Payment request
mPlugin.sendPaymentRequest(mAbsRequestCallback, params);

```

- Check Purchase History

```{java}

mPlugin.sendCommandPurchaseHistory(mAbsRequestCallback, ProcessType.FOREGROUND_IF_NEEDED, "OA00123456", "0910012345");

```

- Get Title/Description

```{java}

mPlugin.sendCommandProductInfo(mAbsRequestCallback, ProcessType.FOREGROUND_IF_NEEDED, "OA00123456");

```

- Check Purchase Availability

```{java}

mPlugin.sendCommandCheckPurchasability(mAbsRequestCallback, ProcessType.FOREGROUND_IF_NEEDED, "OA00123456", "0910012345");

```

- Change the Status of Purchased Product

```{java}

mPlugin.sendCommandChangeProductProperties(mAbsRequestCallback, ProcessType.FOREGROUND_IF_NEEDED, "OA00123456", Action.cancel_subscription.action(), "0910012345");

```

- Function for e-Receipt Verification

```{java}

//Declare and create class to receive request results (e-receipt verification)
private ReceiptVerificationTask.AbsRequestCallback mRvRequestCallback = new ReceiptVerificationTask.AbsRequestCallback {
  
    @Override
    protected void onResponse(VerifyReceipt response) {
    	// Callback
    }

    @Override
    public void onError(int code) {
    	// Error
    }
};
    
...

// Request e-receipt verification
mPlugin.sendVerifyReceiptRequest(mRvRequestCallback, response.result.txid, "OA00123456", response.result.receipt);

```

<br>

## <span id="example_response">Example(Callback)</span>

- Payment Callback

```{java}

@Override
protected void onResponse(Response response) {
	// Success code
	final String successCode = "0000";	
	
	// Success confirm
	if (successCode.equals(response.result.code)) {
		// Payment success
	}
}

```

- •	Check Purchase History

```{java}

@Override
protected void onResponse(Response response) {
	final String successCode = "0000"; // Check success code
	if (successCode.equals(response.result.code)) {
		// Confirm the purchase history of specific product
		// Get the desired product since there are multiple products in the result
        for (Response.Product p : response.result.product) {
            // Check product verification success
            final String successStatusCode = "PH00";
            if (successStatusCode.equals(p.status.code)) {
                //Get the information you want from Product p
            }
        }
	}
}

```

- •	Get Title/Description

```{java}

@Override
protected void onResponse(Response response) {
	final String successCode = "0000"; // Check success code
	if (successCode.equals(response.result.code)) {
		// Confirm specific product information
		// Get the desired product since there are multiple products in the result
        for (Response.Product p : response.result.product) {
	        // Get the information you want from Product p
        }
	}
}

```

- Check Purchase Availability

```{java}

@Override
protected void onResponse(Response response) {
	final String successCode = "0000"; // Check success code
	if (successCode.equals(response.result.code)) {
		if (response.result.product != null && response.result.product.size() > 0) {
            Response.Product p = response.result.product.get(0);
			if (p.purchasability) {
				// Purchase is available
            }
        }
	}
}

```

- Change the Status of Purchased Product

```{java}

@Override
protected void onResponse(Response response) {
	final String successCode = "0000"; // Check success code
    if (successCode.equals(response.result.code)) {
        if (response.result.product != null && response.result.product.size() > 0) {
            Response.Product p = response.result.product.get(0);
            final String successStatusCode = "CS00"; // Success result code that indicates the product status is changed
            if (successStatusCode.equals(p.status)) {
                // Cancel auto renewal subscription
            }
        }
    }
}

```

```{java}

@Override
protected void onResponse(Response response) {
	final String successCode = "0000"; // Check success code
    if (successCode.equals(response.result.code)) {
        if (response.result.product != null && response.result.product.size() > 0) {
            Response.Product p = response.result.product.get(0);
            final String successStatusCode = "SP00"; // Success result code that indicates the product status is changed
            if (successStatusCode.equals(p.status)) {
                // Success in the deduction of the item
            }
        }
    }
}

```

- Function for e-Receipt Verificaiton

```{java}

@Override
public void onResponse(final VerifyReceipt verifyReceipt) {
    // Success code
    final Integer successStatusCode = 0;
    final String successDetailCode = "0000";
    if (successStatusCode == verifyReceipt.status && successDetailCode.equals(verifyReceipt.detail)) {
        if (verifyReceipt.product != null && verifyReceipt.product.size() > 0) {
            VerifyReceipt.Product p = verifyReceipt.product.get(0);
            // Get the information you want from Product p
        }
    }
}

```

<br>

# In-App Purchase Test

Once the IAP SDK is applied to an App, the App must undergo Self Test before a review request for the App is made. Without the billing log and purchase history generated as a result of normal Self Test (developer center), the App cannot go through the inspection procedure and cannot be published. 

> Additional tests on the commercial server have a range of restrictions. 
> Therefore, once the Self Test is completed, the inspection request can be made after just switching to commercial server settings.


## Register Test Device

Select [In-App] tap and click [Test] botton at [My Applications] page

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_selftest_device_1.png "Self-test for In-app product.png")


Once [Test] button is clicked, the Self Test window pops up as seen below. Register information to be used for the Self Test, including the MDN (Mobile Device Number) of the test device, T-store Cash, etc. in [Test] tap. 

The Self Test is available only when the test phone number registered in the test device is used.


![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_selftest_device_2.png "Setup information for In-app self-test.png")


> **Set Required Self Test** 
> 
If you have difficulty in performing the Self Test as a foreign developer or you use the devices that are not supported by ONE store, use “IAP Setting App”, and you can run a normal test. 
Download the App above, and set up the App following the instructions below.
>
<a class="c_btn" id="MDMsetting" style="color:#ffebee;"> [Download IAP Setting App](http://dev.onestore.co.kr/devpoc/reference/attach/iap_mdn_setting.apk/TstoreDevCenter/Tools_IAP)</a>
>
>>1. Check "Enable Setting".
2. Set up "Mobile Operator (Carrier)"and enter "Mobile Phone Number(MDN)".
3. Click "Save" button and save the setting.
4. Set "Foreign dev mode" to "true" at "Setup State".
5. Turn off Settings App and test the App

## Set up In-App Product Test

 [Settgin per In-App] tap in the Self Test pop-up window shows a list of In-App products for an App you want to test. Select any In-App products in the list that you want to test and move to the page to configure the test environment for indicidual In-App products. If you click [In-App Title], you can move to the test configuration page. 

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_setup_selftest_1.png "List of In-apps registered.png")

You can test various situations in the test configuration page for In-App products. If you choose one of the values shown in [Customized Result] and click [Save] button, you can move to the previous In-App product list. 

Billing can be made only when “Normal” is selected in [Customized Result]. Billing cannot be made when the rest of the values are chosen. 


![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_setup_selftest_2.png "Setup In-app self-test environment.png")

## Perform Test

Run a completely-developed App, and then purchase/test an In-App for which Customized Result is already set. Once the payment is successful, the test result of the corresponding In-App product is changed to Y as seen below.

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_selftest.png "In-app self-test result.png")

## Check Billing

In [Billing Logs] tap in the Self Test pop-up window, you can confirm the test result according to the test configuration, which was set in the previous stage. [Customized Result Billing Test Result] row shows the value of “Customized Result”set in the previous stage and the “Succes” or “Failure” of the billing test.

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_selftest_billing_1.png "Test result of In-app self-test_success.png")


If you want to check the details of billing failure log, please select a billing log, which has a billing test result of “Failure”. You will be moved to the detailed information log tab and can identify the cause of error as seen below.

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_selftest_billing_2.png "Test result of In-app self-test_failed.png")

## Commercial Test

The status of App determines if the commercial test is available or not. 

* __Draft__ : the test is not available. -1001 error occurs in the process of connecting to the IAP SDK [refer to IAP Reference Result Code ](./IAP-Reference-Result-Code)
* __In Review__
	* As for reviewing a new App: the test is not available (no App is published)
	* As for reviewing an App update: the test is available only for Published App
* __Published__ : the test is available

<br>

# Request Review

You can distribute and publish Apps after completing the commercial payment test through App Review in ONE store developer center. Once the Self Test is completed, the developer is required to build the App and request review after changing the development server settings applied to the App into the commercial server settings. 


 [Request for Review] button is activated only when the test results of ALL In-App products are “Y”. Otherwise, the button is not activated.
 > For more detail, refer to  [IAP Developer Guide]() 

```{java}
// For debug
//mPlugin = IapPlugin.getPlugin(activity, IapPlugin.DEVELOPMENT_MODE);

// For commercialize
mPlugin = IapPlugin.getPlugin(activity, IapPlugin.RELEASE_MODE);
```

<br>

# Refund In-App Purchase


For the user who requests purchase cancellation for reasons, such as the items not provided in the App that he/she purchased, the cancellation procedure is as follows:

1. The user sends a purchase cancellation request to the developer or ONE store customer center.
1. The developer identifies the purchase history at the developer center and makes a request to cancel the purchase.
1. ONE store’s department in charge confirms the request and addresses the cancellation of the purchase.


> You can identify the customer’s purchase history as follows: 
 
1. Developer Center > Customer Support > Manage TxID Purchase History
2. Developer Center > Directly Inquire > Voice of Customer (VOC)> See Details (pop-up)

Fore more detail, refer to  [CS Developer Guide](https://github.com/ONE-store/inapp-sdk/wiki/CS-Developer-Guide)