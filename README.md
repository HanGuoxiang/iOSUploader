# iOSUploader
ipa ios review审核上架提包Transporter for window 防关联
## **1.最新下载地址**
https://iosuploader.xinxishehui.com/
https://iosuploader.xinxishehui.com/iosuploader.zip


 <img width="1419" height="864" alt="1 - 副本" src="https://github.com/user-attachments/assets/c68d5b28-1e4f-4940-a749-1498510e5517" />


 

 

## **2.首次打开软件报错，需要安装微软官方.NET 8.0 Core下载地址：**

https://builds.dotnet.microsoft.com/dotnet/WindowsDesktop/8.0.22/windowsdesktop-runtime-8.0.22-win-x64.exe


 <img width="692" height="270" alt="fc9a38da-4496-4d00-a8bd-371b568a5f0f" src="https://github.com/user-attachments/assets/922c6847-9ead-4fa4-944c-a3e7b6635489" />


 

 

 

 

 

 

 

 

 

**3.打开文件夹里iOSUploader.exe主程序就可以使用了**

 
<img width="692" height="473" alt="749a4c43-e632-4d71-87da-05e5bef2b763" src="https://github.com/user-attachments/assets/52d380ed-ee28-453a-bb19-f5dc724d943c" />

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

## **4.配置IssuerID、密钥KeyID、p8格式的证书路径**

具体获取地址苹果官方入口，https://appstoreconnect.apple.com/access/integrations/api

登录你的苹果开发者id和密码，【顶部集成】->【左侧的App Store Connect API】->【右侧团队密钥加号】就有了，p8文件只能下载一次，注意保存好；

比市面上Appleid和密码登录方式更加安全，不泄露密码，也防止了一台电脑多个appleid账户登录的问题

<img width="691" height="492" alt="78ca9f8f-6e4b-41ac-b39a-35e924826d64" src="https://github.com/user-attachments/assets/1d094331-eae9-46d5-b595-669a41302f2a" />


 <img width="1421" height="865" alt="7" src="https://github.com/user-attachments/assets/38b335f3-2bc3-4d67-9202-5aa61819755c" />


## 5. **ipa上传到AppStore Connect中心准备提交审核**

第一步：点击选择ipa按钮，选择打包签名好的ipa文件，然后程序会自动解析出来AppStoreConnect管理里的App ID

第二步：点击上传IPA按钮，进度条走到头就上传成功了。


 
<img width="1419" height="864" alt="1" src="https://github.com/user-attachments/assets/5809c2eb-0361-4e94-a520-06b9a6c9a645" />

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

##  

## 6. **证书管理**

可以创建证书，包括开发develope、发布上架distribute证书，证书右侧点击管理栏目，可以下载或者撤销当前证书
 <img width="1411" height="864" alt="3" src="https://github.com/user-attachments/assets/1ca9f070-843b-48c1-9c31-905547a95428" />


##### **输入Email创建证书**

 <img width="692" height="418" alt="81a8692c-9b2e-4250-beed-0117d61719c3" src="https://github.com/user-attachments/assets/34f0afd4-519c-4aae-ba90-80f56c272d57" />



## 7. **包名BundleIdentifier管理**



 <img width="1419" height="860" alt="4" src="https://github.com/user-attachments/assets/e1495a70-38bf-40d3-9019-0b639ee854f6" />


**点击【左下角创建Bundle】、每行的【管理】按钮可以弹出来创建更新框**


 

## 8. **设备DeviceID管理**

快速录入需要调试开发的苹果设备deviceid


 <img width="1420" height="865" alt="5" src="https://github.com/user-attachments/assets/24da0696-d614-4477-ac8a-b1503f46cebe" />


查看每个设备deviceid


 

 

 

 

 

## 9. **描述文件mobileprovision管理**

轻松快速新建和下载打包需要的描述文件

<img width="1421" height="868" alt="6" src="https://github.com/user-attachments/assets/0635accc-a38f-47e0-887f-63f731b248f3" />

 

快速创建描述文件，选择包名、证书、设备udid，


 <img width="1219" height="895" alt="8" src="https://github.com/user-attachments/assets/1c4f5d05-a893-4083-ad72-f2763a06cde6" />


 

 

 

## 10. **AppStoreConnect的App管理**

在这里可以快速的查看当前苹果开发者账号下的所有app和详情信息，


 <img width="1420" height="860" alt="2" src="https://github.com/user-attachments/assets/f515b9fe-18bb-4e8b-97dc-4a06bca153f1" />


##### **快速批量上传app对应每种语言的多种尺寸预览图，快捷实用**
<img width="691" height="314" alt="60944c9f-a68b-4778-bec9-bf13a22189ff" src="https://github.com/user-attachments/assets/e33f8d33-d5c0-4ec7-9ae5-56be849c3075" />




##### **快速查看、更新app的基本信息，包括版本号、版权信息、内容版权声明、主要语言等**

<img width="692" height="326" alt="202b9b80-ffaf-49ca-ae98-2f5beb512100" src="https://github.com/user-attachments/assets/40e31cdb-e3a5-45f6-bcab-df2d54440bd1" />

 

 

 

 

##### **本地化管理，快速查看更新多语言下的app详细信息，**

包括每种语言的，app名称、副标题

描述、关键词、更新内容、营销URL、隐私政策URL、技术支持URL等信息

<img width="748" height="319" alt="cabf2fd8-a5f9-43ac-b3f6-05ee5a68d0c1" src="https://github.com/user-attachments/assets/bb3c67cb-45b6-494e-bf9b-6154765b4b25" />

#####  

##### **快速更新查看app的分类**

<img width="693" height="389" alt="f51f9948-ec71-4040-af87-927cca1bbb7c" src="https://github.com/user-attachments/assets/ae70e3cc-52b8-43c1-a58d-a45b09b31d7d" />


 

#####  

##### **快速更新查看当前app的销售价格**
<img width="691" height="388" alt="5c18e5f3-c78e-40c2-bd9a-fd86de8df0e8" src="https://github.com/user-attachments/assets/82ad1cc6-b3ef-442c-aaca-e472ebe8e1ba" />



#####  

 

 

##### **快速查看更新app的销售国家和地区**
<img width="693" height="337" alt="5e336bc4-dbf4-4b48-8da5-1b2432c79da8" src="https://github.com/user-attachments/assets/d6429872-9dbf-4145-af56-872ef38ab7bb" />



 

##### **快速更新查看app的年龄管理**

<img width="691" height="358" alt="955e08f0-28eb-4e9f-a1c3-7f531616e9a9" src="https://github.com/user-attachments/assets/f61c8c90-6f74-47ce-9f6d-b47e0dcbfd1e" />

 


