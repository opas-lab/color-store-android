# SuperAssistant  🤖

Introduction: SuperAssistant is the personal assistant Android client app for `ColorEcosystem`, which supports chatting with personal assistant by text/voice input, calling tools on smartphone such as phone calling and calendar. Follow the detailed operation guide step by step to complete installation and basic configuration before using it.

## I. Quick Start

### 1.Installation SuperAssistant
Choose one from the below 2 methods. ADB (Method 1) guarantees stable installation.
 - #### Method 1 – ADB (RECOMMENDED)
   1.Download SuperAssistant_{VERSION}.apk from `Releases`.

   2.To download the adb tool, click [Here](https://developer.android.com/tools/releases/platform-tools#downloads).

   3.Open a terminal / Command Prompt, move to the APK folder and run：
```
adb install SuperAssistant_{VERSION}.apk
```
The installation is complete when the "Success" prompt appears.

 - #### Method 2: Direct On-Device Installation
   1.Download SuperAssistant_{VERSION}.apk from `Releases` directly on your mobile device.

   2.Open the mobile file manager, locate the downloaded APK file, and tap it.

   3.Follow the on-screen prompts to complete the installation (if prompted with "Unknown Source App", you need to enable the corresponding permission).

### 2. On-Device Key Configuration (Optional)
**⚠ Important Reminder**：To use the voice input or call functions, you must configure the keys through one of the following methods. Key fields appear in pairs and must not be omitted.

 - #### Method 1: Manual Key Configuration
   1.Open SuperAssistant, which will automatically redirect to the configuration page. Select "Key Configuration".

   2.Copy and paste the corresponding keys into the matching input fields, then click "Save and Restart".

   3.The system will automatically close the app after verifying the keys. Reopen it to use the voice/call functions.

   4.If you click "Cancel", the voice input and call functions will be unavailable.

 - #### Method 2: Key Configuration via File Import
   1.Manually open "SuperAssistant" once to ensure the system generates the "files" folder (you may close the app immediately after opening it).

   2.Create a new file on your computer desktop, name it config.json, and copy the following content (replace the placeholder text with the actual keys):
  ```
  {
    "asrSignUtilsAppid": "Speech-to-text Appid",
    "asrSignUtilsSecretid": "Speech-to-text Secretid",
    "asrSignUtilsSecretkey": "Speech-to-text Secretkey",
    "asrSignUtilsPackagename": "Speech-to-text Packagename",
    "asrWebsocketSarServerUrl": "WebSocket long-connection url",
    "asrWebsocketSarAppid": "WebSocket long-connection Appid",
    "incallBaseUrl": "Phone-call Url",
    "incallApiKey": "Phone-call ApiKey",
    "incallLlm": "Phone-call Llm",
    "ttsKeyWebSocketUrl": "WebSocket long-connection URL",
    "ttsKeyImei": "Text-to-speech Imei",
    "ttsKeyAppid": "Text-to-speech Appid",
    "ttsKeyAppKey": "Text-to-speech AppKey",
    "ttsKeyAlgorithmHmacSha256key": "Text-to-speech 256-key",
    "ttsCallerPackageName": "Text-to-speech PackageName"
  }

   ```

 - ##### Key Description:
   1.Keys starting with "asr": Configuration related to the speech-to-text function.

   2.Keys starting with "incall/tts": Configuration related to the call and text-to-speech functions.


 - ##### Transfer the File to Your Mobile Device (Choose One Method)
   1.Via ADB: Connect your mobile device to the computer and execute the command:
 ```
 adb push ~/Downloads/config.json /sdcard/Android/data/research.tongtailab.superassistant/files/
```
   2.Via Windows File Explorer: Connect your mobile device to the computer, set it to "File Transfer" mode, and manually copy config.json to the following path:
 ```
 /sdcard/Android/data/research.tongtailab.superassistant/files/
```

## II. On-Device Initialization Configuration
Complete the following settings to ensure all functions work properly.

 - ### 1.Environment Configuration
   1.Open the SuperAssistant homepage and click the "three-dot" icon in the upper right corner.

   2.From the homepage, click the upper-right three-dot icon → Server Configuration → Select 【Local Environment】.

   ![App](docs/images/server.png)

 - ### 2.Key Configuration
   1.Open the SuperAssistant homepage and click the "three-dot" icon in the upper right corner.

   2.Select "Key Configuration", then click 【Key Configuration】 to enter the settings page.

   ![App](docs/images/config.png)

 - ### 3.Power Consumption Management Configuration
   1.Go to your mobile device's "Settings" → "Apps" → Locate and select "SuperAssistant".

   2.Click "Power Consumption Management" and enable "Allow Full Background Activity" (displayed as "Do Not Optimize" on some devices).

   ![App](docs/images/power_consumption.png)

 - ### 4.Call Function Configuration
   1.Go to your mobile device's "Settings" → "Apps" → "Default Apps".

   2.Select "Dialer" and set the default app to "SuperAssistant".

   ![App](docs/images/give_tacit_consent_to.png)

 - ### 5.Calendar Configuration
   1.Go to your mobile device's "Settings" → "Apps" → "SuperAssistant" → "Permission Management".

   2.Locate the "Calendar" permission and set it to "Allow".

   ![App](docs/images/calendar.png)