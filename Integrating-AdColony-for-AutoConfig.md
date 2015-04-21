Since 3.0.0 the sponsorpay module supports automatically configuring providers once they have been correctly set up in the plugin. 

NOTE: this process is NOT NECESSARY to use any of the existing auto-configurable networks -- these are simply example intstructions from adding AdColony so that they might serve as a guide to developers who want to take a new provider and make it automatically configurable like the others. Check [the readme](https://github.com/gameclosure/sponsorpay/blob/master/README.md) for a list of supported auto-configurable providers.


# AdColony Integration
This is a walkthrough of the process of integrating AdColony so that it is now one of the automatically configurable providers. This (plus [the readme](https://github.com/gameclosure/sponsorpay/blob/master/README.md)) should serve as a rough guide for integrating a new provider. If you add a new provider, consider writing a similar document and submitting the working integration as a pull request. 


## iOS Integration
Download the AdColony SDK v2.5.0 and the Fyber-AdColony Mediation bundle v2.2.0

Create build/providers/adcolony with the following structure:
```
build/providers/adcolony/
- ios/
  - config.json
  - files/
    - Fyber_AdColony_Mediation_2.2.0/
    - AdColony.framework
```
Note - devkit's build doesn't like symlinks, so you need to copy the current version folder contents from AdColony.framework/versions/A to AdColony.framework. You can delete the other files (the symlinks and the now-empty Versions folder).
```
AdColony.framework/Version/A/Headers/*
AdColony.framework/Version/A/AdColony
```
becomes
```
AdColony.framework/Headers/*
AdColony.framework/AdColony
```


Create build/providers/adcolony/android/config.json

- The Fyber-AdColony mediation needs ARC, so add those files to the `arccode` list.
- Add the AdColony.framework and all the other required frameworks listed by fyber to the `frameworks` list.

```
{
	"additionalLinkerFlags": ["-ObjC"],
	"code": [
	],
	"arccode": [
		"Fyber_AdColony_Mediation_2.2.0/SPAdColonyNetwork.h",
		"Fyber_AdColony_Mediation_2.2.0/SPAdColonyNetwork.m",
		"Fyber_AdColony_Mediation_2.2.0/SPAdColonyRewardedVideoAdapter.h",
		"Fyber_AdColony_Mediation_2.2.0/SPAdColonyRewardedVideoAdapter.m"
	],
	"frameworks": [
		"libz.1.2.5.dylib",
		"AdSupport",
		"AdColony",
		"AudioToolbox",
		"AVFoundation",
		"CoreGraphics",
		"CoreMedia",
		"CoreTelephony",
		"EventKit",
		"EventKitUI",
		"MediaPlayer",
		"MessageUI",
		"Social",
		"StoreKit",
		"SystemConfiguration",
		"WebKit"
	]
}
```


## Android Integration
Download the AdColony SDK v2.2.1 and the Fyber-AdColony Mediation bundle v1.2.0

### Folder Structure
Create the android folder inside build/providers/adcolony with the following layout (it is easiest to just copy the folder from a different provider and make the necessary changes).
```
build/providers/adcolony/
- android/
  - config.json
  - xmlActivity.xml
  - xmlApplication.xml
  - xmlManifest.xml
  - xslKeys.xsl
  - xslTemplates.xsl
  - files/
    - fyber-mediation-adcolony-1.2.0.jar
    - adcolony.jar
```

### AndroidManifest.xml
AdColony requires several changes to the AndroidManifest.xml. Add the code from the integration guide to the relevant xml*.xml files, which are named according to which section of the AndroidManifest they are used.

#### xmlManifest.xml
```
    <!-- AdColony -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.VIBRATE" />
```

#### xmlApplication.xml
```
    <!-- AdColony -->
    <activity android:name="com.jirbo.adcolony.AdColonyOverlay"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />

    <activity android:name="com.jirbo.adcolony.AdColonyFullscreen"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />

    <activity android:name="com.jirbo.adcolony.AdColonyBrowser"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />
```
#### xmlActivity.xml
Make sure this exists and is empty since we don't need to add anything to the activity.

#### xslKeys.xsl and xslTemplates.xsl
Makes sure these exist and are empty since we don't need any xsl transformations for this integration.

#### config.json
Add the adcolony and fyber mediation jars to config.json so they get copied into the final build. Add the armeabi folder contents included with the adcolony sdk to copyFiles.

```
{
    "copyFiles": [
        "armeabi/libImmEndpointWarpJ.so"
    ],
   "jars": [
        "fyber-mediation-adcolony-1.2.0.jar",
        "adcolony.jar"
    ]
}
```

#### build/android/adapters.info
Open the default adapters.info file from sponsorpay and copy the AdColony block from it into build/android/adapters.info. Make sure this points to the adapter version you are using.

#### build/providers/info.json
Sponsorpay can't handle unused entries in adapters.config, so the plugin dynamically cherry-picks the pieces it needs using the keys specified in `build/providers/info.json`. Open the default adapters.config and adapters.info from sponsorpay and find the correct key:value combinations that identify the AdColony sections.

```
    "adcolony": {
        "adaptersInfo": {
            "identifier": {
                "key": "qualifiedName",
                "value": "com.sponsorpay.mediation.AdColonyMediationAdapter"
            }
        },
        "adaptersConfig": {
            "identifier": {
                "key": "name",
                "value": "AdColony"
            }
        }
    }
```