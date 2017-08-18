
# Overview

This guide describes URL Scheme connection and various APIs of the ONE store App.

<br>

# URL Scheme Connection of ONE store App

Please try `custom URL scheme` to run mobile Apps and ONE store Apps in the browser. Strings like `http://`, `ftp://`, `market:`// are called `URL scheme’` The way to execute an App via the URL scheme is as follows:    

- The URL scheme is passed to the system when hyperlink is clicked in the App or web page
- Check the URL scheme passed by the system to see if the App is executable
- If the App can receive this URL scheme, the App is run and delivered with this URL.
- While being executed, the App performs certain features by referring to the contents included in the URL.

> If you run ONE store App on the web page using the URL scheme, you are required to implement an exception handling feature for an App, which is not installed. 

<br>

## URL Scheme Configuration

> For more on each call specification, refer to Tools [**Reference**.](./Tools-Reference)

  
### App/Game Detail Call

In Product View, the clients of each mobile operator move to ‘See Details’ sceen for the corresponding product ID (‘See Details’ screen of a single product).



**Specification**
```{http}
onestore://common/product/{product ID = PID}?view_type={value}

```

**Sample**
```{http}
onestore://common/product/0000252337?view_type=1

```

<br>

### Search Call

In Search View, the ONE store App shows the search result screen for the corresponding query.


**Specification**
```{http}
onestore://common/search/{query}

```

**Sample**
```{http}
onestore://common/search/naver app

```

<br>

### Request Update (Automatic Installation)

If the corresponding product is not the latest version, the updated version is automatically downloaded and installed at the update request of App/game products. The update works when the PKG name of the product to request update does match the PKG name of the product to be downloaded.


**Specification**
```{http}
onestore://common/product/bg_update/{product ID = PID}

```

**Sample**
```{http}
onestore://common/product/bg_update/0000252337

```

<br>

### Connection to Shorten URLs

You can easily generate a connection address of App detail page by using product ID.

**Specification**
```{http}
http://onesto.re/{productID}

```

**Sample**
```{http}
http://onesto.re/0000252337

```

> **Process Redirects of Current Specification**
> 
> The current connection specification individually used in each store is automatically redirected. That means, an additional development is separately needed for the currently published products. 

 
> |Current Spec.|Redirect|New Spec.|
> |-----|-----|-----|
> |![기존연동규격](https://github.com/ONE-store/inapp-sdk/wiki/images/OneStore004.png)|![리다이렉트](https://github.com/ONE-store/inapp-sdk/wiki/images/OneStore006.png)|![신규 규격](https://github.com/ONE-store/inapp-sdk/wiki/images/OneStore005.png)|
> 

<br>

### Check referrer Statistics

If the statistic value of intent is required, enter the following items in common after command according to the following criteria. 


> For more detail, refer to Tool [**Reference**.](./Tools-Reference)


**Specification**
```{http}
onestore://common/{individual connection command}?refType=(Int)&referrer=(STRING)&callerType=(INT) 

```

**Sample**

If you connect to the FINAL FANTASY VI (0000652407) download page in FINAL FANTASY I(com.square_enix.android.finalfantasy_sp),

```{http}
onestore://common/product/0000652407?refType=1&referrer=com.square_enix.android.finalfantasy_sp&callerType=7

```


If you connect to the FINAL FANTASY VI (0000652407) download page in the event web page,

```{http}
onestore://common/product/0000652407?refType=2&referrer=http://goo.gl/tQu1mP&callerType=8
```

If you connect to the FINAL FANTASY VI (0000652407) download page in partnership with HUNGRY APP(0000309884), 

```{http}
onestore://common/product/0000652407?refType=3&referrer=HUNGRY APP+0000309884&callerType=15
```

<br>

## Call URL scheme from Mobile Web page

Enter the custom URL, which is defiend above as the html hyperlink reference. Configure the html page to branch as seen below when the user clicks the corresponding link.

### How to Implement Processing Method When App Is Not Installed

It can be immediately executed with an App. However, if setTimeout occurs using javascript timer without an App, use a method of branching to other stores, including mobile web pages or Google Play (if the App is not installed, an error pop-up could be shown for a while before moving to other pages). Seen below is an example script configuration. 

> You may need to process iframe to hide system error messages. The use of intent scheme allows simpler processing.

```{javascript}

var url = "onestore://common/product/0000252337?view_type=1"; 
var ONEstoreUrl = "http://onesto.re/0000252337" 

function onClickApp(url) { 
    var clickedAt = +new Date; 
                                               
    AppCheckTimer = setTimeout(function() { 
    if (+new Date - clickedAt < 2000){ 
        if (window.confirm("The latest version of the ONE store app is not installed. \Move to n mobile web page")) 
        { location.href = ONEstoreUrl; } 
            }
    }, 1500);
}
    location.href = url; 

```

<br>

# Server side API

## Check PID & Version Name with packageName

If the product has already been launched, you can check PID and a range of information with packageName `openAPI`

> For more detail, refer to Tool [**Reference**.](./Tools-Reference)

**Request Specification**
```{http}
http://m.onestore.co.kr/mobilepoc/api/getAppVersion.omp?pkgNm={package name}&deviceModelCd={model name}&osVer={OS version}
```

**Request Sample**
```{http}
http://m.onestore.co.kr/mobilepoc/api/getAppVersion.omp?pkgNm=com.nhn.android.search&deviceModelCd=SM-N920S&osVer=6.0
```

**Response Sample**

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
    "title": "naver - NAVER"
}
```

