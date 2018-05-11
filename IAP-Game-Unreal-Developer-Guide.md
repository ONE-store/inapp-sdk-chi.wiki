**< NOTE >**

This documents are for ONE store IAP SDK v16(API v4).
If you are looking for the latest version of ONE store IAP SDK v17(API v5), please refer to the url below:

最新版本的IAP SDK文档 :
[https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn](https://dev.onestore.co.kr/devpoc/reference/view/IAP_v17_cn)

***


本文是在使用Unreal的安卓应用程序中帮助IAP SDK适用的说明书。为此，ONE商店提供OnestoreIapHelper（ONE商店应用内支付助手），以下称OIAPhelper。
<br>

### 1. OIAPhelper介绍
----
OIAPhelper是一种示例代码，呼叫IAP SDK内有关支付的方法，并将返回结果向本地层次传递。由于通过OIAPhelper里所定义的本地方法（本地方法）来传递返回结果，**OIAPhelper里所定义的本地方法必须实现于引擎（或其他本地层次）。**
<br>

|Folder|File Name|Description|
|----|----|----|
|UE4/src|OnestoreIapHelper.java|为与IAP SDK 支付API连接的示例代码  <br><br> T呼叫结果时通过本地方法（native methode）传递


### 2. OIAPhelper适用
---

为了使用 IAP SDK(.jar)所提供的API，将OIAPhelper与引擎连接。

1) 将最新IAP SDK(.jar)复制到工程 libs文件夹

2) 将OnestoreIapHelper.java复制到下面引擎文件夹（有GameActivity.java的文件夹）
    
    \Engine\Build\Android\Java\src\com\epicgames\ue4\

3) 修改GameActivity.java
  
 import声明

  ```{java}
  import com.epicgames.ue4.OnestoreIapHelper;
  ```
  <br>
  增加有关OIAPhelper的方法 

  ```{java}
    // Onestore manager objects
   private OnestoreIapHelper mOnestoreIapHelper = null;
   
   // Onestore In-App-Purchase functionality
   public void AndroidThunkJava_OnestoreIapSetupService(boolean isDebugMode) {
       Log.debug("[JAVA] - AndroidThunkJava_OnestoreIapSetupService. DebugMode : " + isDebugMode);

       if(mOnestoreIapHelper == null){
           mOnestoreIapHelper = new OnestoreIapHelper(this, isDebugMode);
       }
   }
   
   public void AndroidThunkJava_OnestoreIapRequestPurchase(final String appId, final String pId, final String pName, final String tId, final String bpInfo)   {
	   if (mOnestoreIapHelper == null) {
	      Log.debug("[JAVA] - OneStoreIapHelper is invalid");
	           return;
	   }
       mOnestoreIapHelper.requestPurchase(appId, pId, pName, tId, bpInfo);
   }
   
   public void AndroidThunkJava_OnestoreIapReceiptVerify(final String appId, final String txId, final String receiptSignData)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }       
       mOnestoreIapHelper.doReceiptVerification(appId, txId, receiptSignData);
   }

  public void AndroidThunkJava_OnestoreIapCmdPurchaseHistory(final String appId, final String pId)
{
	   if (mOnestoreIapHelper == null) {
	      Log.debug("[JAVA] - OneStoreIapHelper is invalid");
	           return;
	    }
	    mOnestoreIapHelper.doCmdPurchaseHistory(appId, pId);
   }
   
   public void AndroidThunkJava_OnestoreIapCmdProductInfo(final String appId)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }
       mOnestoreIapHelper.doCmdProductInfo(appId);
   }
   
   public void AndroidThunkJava_OnestoreIapCmdCheckPurchasability(final String appId, final String pId)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }
       mOnestoreIapHelper.doCmdCheckPurchasability(appId, pId);
   }
   
   public void AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription(final String appId, final String pId)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }       
       mOnestoreIapHelper.doCmdChangeProduct_withDrawSubscription(appId, pId);
   }
   
   public void AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints(final String appId, final String pId)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }
       mOnestoreIapHelper.doCmdChangeProduct_descentPoints(appId, pId);
   }
   
   public void AndroidThunkJava_OnestoreIapCmdPurchaseHistory_bg(final String appId, final String pId)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }
       mOnestoreIapHelper.doCmdPurchaseHistory_bg(appId, pId);
   }
   
  public void AndroidThunkJava_OnestoreIapCmdProductInfo_bg(final String appId)
   {
       if (mOnestoreIapHelper == null) {
                  Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }
        mOnestoreIapHelper.doCmdProductInfo_bg(appId);
}

   public void AndroidThunkJava_OnestoreIapCmdCheckPurchasability_bg(final String appId, final String pId)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }
       mOnestoreIapHelper.doCmdCheckPurchasability_bg(appId, pId);
   }
   
   public void AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription_bg(final String appId, final String pId)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }
       mOnestoreIapHelper.doCmdChangeProduct_withDrawSubscription_bg(appId, pId);
   }
   
   public void AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints_bg(final String appId, final String pId)
   {
       if (mOnestoreIapHelper == null) {
           Log.debug("[JAVA] - OneStoreIapHelper is invalid");
           return;
       }
  }       
  ```

4) 修改AndroidJNI.h 以及Android.cpp：为了从Native领域切入Java领域（GameActivity.java类）所定义的方法，需要修改AndroidJNI.h文档和 AndroidJNI.cpp文档。该文档位于以下路径（以UE4 4.12 为准）

> \Engine\Source\Runtime\Launch\Private\Android\AndroidJNI.cpp
> \Engine\Source\Runtime\Launch\Public\Android\AndroidJNI.h

 < AndroidJNI.h >

 ```{java}
   class FJavaWrapper{
    public:
    ... 
    // In app purchase functionality for Onestore
    static jmethodID AndroidThunkJava_OnestoreIapSetupService;
    static jmethodID AndroidThunkJava_OnestoreIapRequestPurchase;
    static jmethodID AndroidThunkJava_OnestoreIapReceiptVerify;
    
    static jmethodID AndroidThunkJava_OnestoreIapCmdPurchaseHistory;
    static jmethodID AndroidThunkJava_OnestoreIapCmdProductInfo;
    static jmethodID AndroidThunkJava_OnestoreIapCmdCheckPurchasability;
    static jmethodID AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription;
    static jmethodID AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints;

    static jmethodID AndroidThunkJava_OnestoreIapCmdPurchaseHistory_bg;
    static jmethodID AndroidThunkJava_OnestoreIapCmdProductInfo_bg;
    static jmethodID AndroidThunkJava_OnestoreIapCmdCheckPurchasability_bg;
    static jmethodID AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription_bg;
    static jmethodID AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints_bg;
	...
 ```

 
<br>
 < Android.cpp >

```{java}
//Declare all the static members of the class defs 

...

// In app purchase functionality for Onestore
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapSetupService;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapRequestPurchase;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapReceiptVerify;

jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdPurchaseHistory;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdProductInfo;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdCheckPurchasability;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints;

jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdPurchaseHistory_bg;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdProductInfo_bg;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdCheckPurchasability_bg;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription_bg;
jmethodID FJavaWrapper::AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints_bg;
```
<br>

```{java}
void FJavaWrapper::FindClassesAndMethods(JNIEnv* Env)
{

...

// Onestore IAP method id
    AndroidThunkJava_OnestoreIapSetupService = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapSetupService", "(Z)V", bIsOptional);
    AndroidThunkJava_OnestoreIapRequestPurchase = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapRequestPurchase", "(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)V", bIsOptional);
    AndroidThunkJava_OnestoreIapReceiptVerify = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapReceiptVerify", "(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);

    AndroidThunkJava_OnestoreIapCmdPurchaseHistory = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdPurchaseHistory", "(Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);
    AndroidThunkJava_OnestoreIapCmdProductInfo = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdProductInfo", "(Ljava/lang/String;)V",bIsOptional);
    AndroidThunkJava_OnestoreIapCmdCheckPurchasability = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdCheckPurchasability", "(Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);
    AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription", "(Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);
    AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints", "(Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);

    AndroidThunkJava_OnestoreIapCmdPurchaseHistory_bg = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdPurchaseHistory_bg", "(Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);
    AndroidThunkJava_OnestoreIapCmdProductInfo_bg = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdProductInfo_bg", "(Ljava/lang/String;)V",bIsOptional);
    AndroidThunkJava_OnestoreIapCmdCheckPurchasability_bg = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdCheckPurchasability_bg", "(Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);
    AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription_bg = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription_bg", "(Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);
    AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints_bg = FindMethod(Env, GameActivityClassID, "AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints_bg", "(Ljava/lang/String;Ljava/lang/String;)V",bIsOptional);
```

通过上述步骤，在Nitive领域，可以通过JavaWrapper类所含的FindClassesAndMethods函数，切入到GameActivity中的方法，在需要支付的时候呼叫使用即可。 <br><br>

5) 实现本地方法：对于支付的回调是通过OnestoreIapHelper.java里所定义的本地方法来传递，因此应该在native领域中实现相应方法。一般来说，会实现作为支付回应的电子发票信息验证（服务器间服务器），以及根据该动作的道具发放等逻辑。<br><br>

6) 安卓设置：为了与IAP SDK正常连接，必须对安卓Manifest重新设置。可以在Ureal引擎工程设置菜单中操作，详情如图。
 


![enter image description here](https://raw.githubusercontent.com/wiki/ONE-store/inapp-sdk/images/unreal01_setup.png)

附加信息有以下三种。将Meta-data添加于“Extra Settings for section..”项，将Permission添加于“'Extra Permissions..”项。

**Meta-data**
```{java}
<meta-data 
    android:name="iap:api_version"
    android:value="4" />
```

**Permission**
```{java}
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECEIVE_SMS" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

<br>
安卓（android）应用内支付服务manifest文档的案例

```{java}
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.skplanet.iapexample"
    android:versionCode="1"
    android:versionName="1.0" >

    <uses-sdk
        android:minSdkVersion="14"
        android:targetSdkVersion="23" />

<uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECEIVE_SMS" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    
    <application
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
        
        <meta-data
            android:name="iap:api_version"
            android:value="4" />
        
        <activity
            android:name=".MainActivity"
            android:label="@string/app_name" 
            android:theme="@android:style/Theme.Holo.Light">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

### 3. 实现应用内支付
#### 初始化
-----

```{java}
// Onestore manager objects
private OnestoreIapHelper mOnestoreIapHelper = null;
    
// Onestore In-App-Purchase functionality
public void AndroidThunkJava_OnestoreIapSetupService(boolean isDebugMode) {
        Log.debug("[JAVA] - AndroidThunkJava_OnestoreIapSetupService. DebugMode : " + isDebugMode);

        if(mOnestoreIapHelper == null){
            mOnestoreIapHelper = new OnestoreIapHelper(this, isDebugMode);
        }
}
```
<br>

#### 支付（payment）处理
---

```{java}
public void AndroidThunkJava_OnestoreIapRequestPurchase(final String appId, final String pId, final String pName, final String tId, final String bpInfo)	{
		if (mOnestoreIapHelper == null) {
			Log.debug("[JAVA] - OneStoreIapHelper is invalid");
            return;
		}

        mOnestoreIapHelper.requestPurchase(appId, pId, pName, tId, bpInfo);
}

// Callback
public native void nativeOnPaymentComplete(String resultString);
public native void nativeOnPaymentError(String reqId, String errCode, String errMsg);
```

<br>

#### 查询（Query）处理
---

```{java}
public void AndroidThunkJava_OnestoreIapCmdPurchaseHistory(final String appId, final String pId)
{
		if (mOnestoreIapHelper == null) {
			Log.debug("[JAVA] - OneStoreIapHelper is invalid");
            return;
		}
        
        mOnestoreIapHelper.doCmdPurchaseHistory(appId, pId);
        //mOnestoreIapHelper.doCmdPurchaseHistory_bg(appId, pId);
}
    
public void AndroidThunkJava_OnestoreIapCmdProductInfo(final String appId)
{
        if (mOnestoreIapHelper == null) {
            Log.debug("[JAVA] - OneStoreIapHelper is invalid");
            return;
        }
        
        mOnestoreIapHelper.doCmdProductInfo(appId);
        //mOnestoreIapHelper.doCmdProductInfo_bg(appId);
}
    
public void AndroidThunkJava_OnestoreIapCmdCheckPurchasability(final String appId, final String pId)
{ 
        if (mOnestoreIapHelper == null) {
            Log.debug("[JAVA] - OneStoreIapHelper is invalid");
            return;
        }
       
        mOnestoreIapHelper.doCmdCheckPurchasability(appId, pId);
        //mOnestoreIapHelper.doCmdCheckPurchasability_bg(appId, pId);
}
    
public void AndroidThunkJava_OnestoreIapCmdChangeProduct_withDrawSubscription(final String appId, final String pId)
    {
        if (mOnestoreIapHelper == null) {
            Log.debug("[JAVA] - OneStoreIapHelper is invalid");
            return;
        }
        
        mOnestoreIapHelper.doCmdChangeProduct_withDrawSubscription(appId, pId);
        //mOnestoreIapHelper.doCmdChangeProduct_withDrawSubscription_bg(appId, pId);
}
    
public void AndroidThunkJava_OnestoreIapCmdChangeProduct_descentPoints(final String appId, final String pId)
{      
        if (mOnestoreIapHelper == null) {
            Log.debug("[JAVA] - OneStoreIapHelper is invalid");
            return;
        }
        
        mOnestoreIapHelper.doCmdChangeProduct_descentPoints(appId, pId);
        //mOnestoreIapHelper.doCmdChangeProduct_descentPoints_bg(appId, pId);
}

// Callback
public native void nativeOnCommandComplete(String resultString);
public native void nativeOnCommandError(String reqId, String errCode, String errMsg);
```


<br>

#### 电子发票验证处理
---
对支付后发票进行验证。建议在没有专门开发服务器时使用，且最好通过开发服务器的服务端API来呼叫。

<br> 
**Reference : [IAP Reference Server API](./IAP-Reference-Server-API)**

```{java}
public void AndroidThunkJava_OnestoreIapReceiptVerify(final String appId, final String txId, final String receiptSignData)
{
        if (mOnestoreIapHelper == null) {
            Log.debug("[JAVA] - OneStoreIapHelper is invalid");
            return;
        }
        
        mOnestoreIapHelper.doReceiptVerification(appId, txId, receiptSignData);
}

// Callback
public native void nativeOnVerifyReceiptComplete(String resultString);
public native void nativeOnVerifyReceiptError(String errCode);
```

