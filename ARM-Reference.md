## 术语介绍

|主要术语|说明|备注|
|:-----:|-----|-----|
|P-APK|未装有ARM的普通APK文档|Plain APK|
|S-APK|装有ARM的加密APK|Secure-APK|
|SS-APK|为发布S-APK，进行私钥签名（private key signing）的APK |Signed Secure-APK|

<br>

# ARM引用

## ARM组成部分

如果启动装有第二代ARM的APK（SS-APK），将会与已安装在终端设备的ARM Client Service相连接，确认使用者应用的授权与否，如果符合条件的授权，将允许启动应用，并对于加密代码进行解密。终端设备里所安装的第二代ARM组成部分如下。

* ONE 商店开发者平台ARM Client Loader 
    * 应用内适用ARM时，附加的ARM组件
    * 与 ARM Service连接，核对授权并启动
* ONE商店开发者平台ARM Service v3.0
    * 根据授权控制启动操作的 Android Service形式Contents Provider
    * 启动装有第二代ARM的应用时，与应用内Client Loader连接，核对授权，并辨别启动与否
 

![ONE 스토어 2세대 ARM 동작 방식 ](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM01.png)

<br>

## ARM测试确认事项

* 启动应用后，确认是否正常运作
* 第一次启动应用时，必须与网络连接。
* 只有注册于SS-APK开发者账号的【ARM测试终端管理】中的终端设备，才能正常启动。
* 启动异常时确认事项
    * 确认手机号码是否注册于【ARM测试终端管理】中
    * 确认是否装有ARM，是否为已签名的APK
    * 确认该商品是否上传后处于【销售中】，终端设备管理号码是否为【商用】
    * 此外，按照指南文件操作后，没有异常时，请通过Q&A询问

* 审核时注意事项
    * 开发者注册保存ARM测试终端设备号码后，只确认应用正常启动与否即可。（确认成功与否，不需要审核失败例子）
    * 被注册为【ARM测试终端管理】的终端设备启动SS-APK时，每次都将发放Licence。
    * 被注册为【ARM测试终端设备】的各种信息，仅限于审核时使用，切记不得泄露或被滥用。


<br>

## ARM建议事项及注意事项

1.	如果将基于加密、解密的安全解决方案适用于应用时，有可能无法兼容ONE商店开发者中心第二代ARM。 
2.	如果开发者直接进行“Signing”，注册SS-APK过程中，除了signing & zipalign以外，不建议进行其他任何APK变更。
3.	适用ARM时，由于适用APK内加密方式，难免发生APK文档信息变更的情况，因此，如果适用了防止伪造商品的APK物理性文档信息确认功能，很有可能出现错误操作的状况。
4.	如果确认Code-Signing的逻辑体现在 Shared-Library(SO)，可以通过以下方式实现。

 *  开发P-APK时，将确认逻辑体现在SO
 *  将ARM适用于P-APK，下载S-APK
 *  将S-APK进行 Code-Signing和 Zip-Align后，制作SS-APK
 *  修改Code-Signing确认逻辑，再创建SO
 *  以再创建的SO取代已在SS-APK里的SO文档
 *  将修改好的SS-APK再次进行 Code-Signing和Zip-Align
 *  将最终完成的SS-APK上传到ONE商店开发者平台

