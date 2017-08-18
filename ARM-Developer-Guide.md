
# Overview 

This guide describes Application DRM (hereafter referred to as “ARM”), which is provided by ONE store as a solution to prevent illegal copying of Apps. 

<br>

# Application DRM 

ONE store 2nd Generation ARM is a dedicated Appication DRM of ONE store developer center. It intends to prevent illegal copying and falsification of the Apps distributed on ONE store.
If a user purchases an App with the 2nd ARM on ONE store developer center and then runs the App, the encrypted code is unlocked and the App is executed after confirming if the user purchased the App that he/she runs and the user has proper permissions. 
If an App is illegally distributed and a user has no permission, the user cannot run the App. Illegal falsification of the App is not possible since the code is encrypted. 

<br>
 
## How ARM Works

The following picture briefly describes how ONE store 2nd Generation ARM is applied when an App developer uploads an App and how ARM works while a user buys/runs an App. 


![ONE 스토어 2세대 ARM 동작 방식 ](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM01.png)


1.	The App developer can apply ARM to Apps that he/she wants to publish by clicking ‘Apply ARM’ button provided by the security center of ONE store developer center. At that point, the developer can select the option of signing. If not selected, S-APK (Secure-APK) is generated and can be downloaded. If selected, SS-APK (Signed Secure- APK) is generated and can be downloaded.

2.	At the time when ‘Apply ARM’ button is clicked, the code is encrypted in the App, and ARM Client Loader is loaded to decode and execute the code. 

3.	After that, the developer registers the finally signed SS-APK as a final Binary according to the App uploading process of ONE store developer center. 

4.	When you purchse/execute an App applied with ONE store 2nd Generation ARM, the ARM Client Loader applied to the App is connected to the ARM Service to decipher the code and control execution according to permissions.

5.	First-time network connection is required to check if the purchase is successfully made as you run the App applied with the ONE store 2nd Generation ARM. If the normal purchase history is checked, a license is saved in the device. Since then, if the license does not exist in the device, you can check through the network connection if the purchase is successfully made. 


<br>

## How to Apply ARM

**Acces the security center page via ONE store developer center > Apps > Security Center**



![개발자 사이트 – 보안 센터 접속](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM02.png)


**‘Select Applied by OneStore developer center (Automatically)’(2nd Generation ARM)**

Click Confirm button via Select Applied by OneStore developer center > Confirm

![보안 센터 – 시스템 자동 적용 방식 선택 후 확인](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM03.png)


**Upload APK & Request Signing**

Upload the APK file to be encrypted.

![보안 센터 –APK 파일 등록](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM04.png)

![ARM 적용중](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM05.png)


**Download SS-APK (Signed Secure APK) or S-APK**

Once ARM is applied, you can download the encrypted and signed SS-APK.  
However, if you have not entered signing information, you could download the unsigned S-APK. 


> Keystore uploaded for signing is deleted from the server and not saved after signing.
> If the Keystone file is not uploaded, it will not be signed and the developer is required to directly sign it. 

![보안 센터 – ARM 적용된 SS-APK 다운로드](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM06.png)



**Download ARM Verification Tool & Register Test Device**

>Download ARM verification tool at: Verification Tool Download.
> <span name="download">**[Tool Download.](http://dev.tstore.co.kr/devpoc/reference/attach/ARM_Developer_release_apk.zip/TstoreDevCenter/Tools_ARM)**</span>
> 

You can register the mobile phone numbr or MAC address to test ARM at [ Security Ceneter> Manage Test Device]()

![Self 검증 – App 보안센터 > Test 단말 관리](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM07.png)

![Test 단말정보 관리](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM08.png)

**Install SS-APK (Signed Secure APK) in Test Device & Perform Test**

For the test checklist detail, refer to Tools *[Reference](./Tools-Reference)* 


> <span name="signing"> Refer to Signing & Zipalign</span>
> 
> If ARM is applied, the signing information applied to the original APK (P-APK) changes. So you are required to upload keystore, or sign again and execute Zipalign to upload Apps and update the existing Apps
> 
> ![사이닝 안내](https://github.com/ONE-store/inapp-sdk/wiki/images/ARM09.png)
> 
>   - jarsigner is included in  jdk/bin, and zipalign is in android-sdk/tools.
>   - For more detail, refer to the following URLs
>       * [http://developer.android.com/tools/publishing/app-signing.html](http://developer.android.com/tools/publishing/app-signing.html)
>       * [http://developer.android.com/intl/ko/tools/help/zipalign.html](http://developer.android.com/intl/ko/tools/help/zipalign.html)
