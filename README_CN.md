# 小酷助理 🤖

简介：小酷助理是一款支持语音输入、打电话、日历联动等功能的应用，需完成安装与基础配置后使用。以下是详细的操作指南，推荐按顺序执行步骤。

## 一、快速开始

### 1.安装小酷助理
选择以下任一方式完成安装，推荐使用方式一，确保安装稳定性。
 - #### 方式一：通过ADB安装(推荐)
   1.点击下载  [superAssistant.apk](https://developer.android.com/tools/releases/platform-tools#downloads)。

   2.下载adb工具, 请点击 [这里](https://developer.android.com/tools/releases/platform-tools#downloads)。

   3.打开电脑终端/命令提示符，进入 APK 所在文件夹，执行以下命令：
 ```
adb install  superAssistant.apk
```
出现 “Success” 提示即安装完成。

 - #### 方式二：端侧直接安装
   1.在手机上直接下载 [superAssistant.apk](https://developer.android.com/tools/releases/platform-tools#downloads)。

   2.打开手机文件管理器，找到下载的 APK 文件并点击。

   3.按屏幕提示完成安装（若提示 “未知来源应用”，需开启对应权限）。

### 2. 端侧密钥配置(可选)
**⚠️特别提醒**：需体验语音输入或打电话功能时，必须通过以下任一方式配置密钥；密钥字段均为成对出现，不可遗漏。

 - #### 方式一:手输密钥配置
   1.打开小酷助理，自动跳转至配置页面，选择 “密钥配置”。

   2.将对应密钥复制粘贴到匹配的输入框中，点击 “保存并重启”。

   3.系统校验密钥后会自动关闭应用，重新打开即可使用语音 / 打电话功能。

   4.若点击 “取消”，语音输入和打电话功能将无法使用。

 - #### 方式二:文件导入配置
   1.手动打开一次 “小酷助理”，确保系统生成 files 文件夹（打开后可直接关闭）。

   2.在电脑桌面新建文件，命名为 config.json，并复制以下内容（替换占位文字为实际密钥）：
  ```
  {
    "asrSignUtilsAppid": "语音转文字Appid",
    "asrSignUtilsSecretid": "语音转文字Secretid",
    "asrSignUtilsSecretkey": "语音转文字Secretkey",
    "asrSignUtilsPackagename": "语音转文字Packagename",
    "asrWebsocketSarServerUrl": "Websocket长连接url",
    "asrWebsocketSarAppid": "Websocket长连接Appid",
    "incallBaseUrl": "打电话Url",
    "incallApiKey": "打电话ApiKey",
    "incallLlm": "打电话Llm",
    "ttsKeyWebSocketUrl": "Websocket长连接URL",
    "ttsKeyImei": "文字转语音的Imei",
    "ttsKeyAppid": "文字转语音的Appid",
    "ttsKeyAppKey": "文字转语音的AppKey",
    "ttsKeyAlgorithmHmacSha256key": "文字转语音的256编码",
    "ttsCallerPackageName": "文字转语音的ckageName"
  }

   ```

 - ##### 密钥说明:
   1.asr 开头：语音转文字功能相关配置。

   2.incall/tts 开头：打电话、文字转语音功能相关配置。


 - ##### 传输文件到手机，二选一即可
   1.通过 ADB：手机连接电脑，执行命令：
 ```
 adb push ~/Downloads/config.json /sdcard/Android/data/research.tongtailab.superassistant/files/
```
   2.通过 Windows 资源管理器：手机连接电脑并设置为 “文件传输” 模式，手动将 config.json 复制到路径：
 ```
 /sdcard/Android/data/research.tongtailab.superassistant/files/
```

## 二、端侧相关初始化配置
需完成以下设置，确保所有功能正常运行。

 - ### 1.环境配置
   1.打开小酷助理首页，点击右上角 “三个点” 图标。

   2.首页打开右上角三个点点->服务器配置->选择【本地环境】。

   ![App](docs/images/server.png)

 - ### 2.密钥配置
   1.打开小酷助理首页，点击右上角 “三个点” 图标。

   2.选择 “密钥配置”，点击【密钥配置】进入设置页。

   ![App](docs/images/config.png)

 - ### 3.耗电管理配置
   1.进入手机 “设置”→“应用”→找到并选择 “小酷助理”。

   2.点击 “耗电管理”，开启 “完全允许后台行为”（部分手机显示为 “不优化”）。

   ![App](docs/images/power_consumption.png)

 - ### 4.打电话功能配置
   1.进入手机 “设置”→“应用”→“默认应用”。

   2.选择 “拨号”，将默认应用改为 “小酷助理”。

   ![App](docs/images/give_tacit_consent_to.png)

 - ### 5.日历配置
   1.进入手机 “设置”→“应用”→“小酷助理”→“权限管理”。

   2.找到 “日历” 权限，设置为 “允许”。

   ![App](docs/images/calendar.png)