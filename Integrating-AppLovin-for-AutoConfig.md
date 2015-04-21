Since 3.0.0 the sponsorpay module supports automatically configuring providers once they have been correctly set up in the plugin.

> NOTE: this process is NOT NECESSARY to use any of the existing auto-configurable networks -- these are simply example intstructions from adding AdColony so that they might serve as a guide to developers who want to take a new provider and make it automatically configurable like the others. Check the readme for a list of supported auto-configurable providers.


# AppLovin Integration - Fyber v7.1.0
This is a walkthrough of the process of integrating AppLovin so that it is now one of the automatically configurable providers. This (plus [the readme](https://github.com/gameclosure/sponsorpay/blob/master/README.md)) should serve as a rough guide for integrating a new provider. If you add a new provider, consider writing a similar document and submitting the working integration as a pull request.


## Android
Download the following files linked from the applovin integration instructions 

Applovin android SDK v5.4.3
Fyber-Applovin Android Mediation v1.4.1



Create the `build/applovin/android` folder with the following structure:
```
build/applovin/android/
  - config.json
  - xmlManifest.xml
  - xmlApplication.xml
  - xslKeys.xsl
  - xslTemplates.xsl
  - files/
    - sp-mediation-applovin-1.4.1.jar
    - applovin-sdk-5.4.3.jar
    - gcs.jar
    - res/
      - values/
        - version.xml
```

#### build/info.json
Tell the sponsorpay module how to identify the correct sections of `adapters.info` and `adapters.config` by adding an `applovin` block to `build/providers/info.json` (copy an existing block to make it easy). This should objects `adaptersInfo` and `adaptersConfig` that specifies the key to check and the target value for identifying the applovin block.

For example, the target sections of `adapters.info` and `adapters.config` look like this:
`adapters.info`
```
      {
         "qualifiedName":"com.sponsorpay.mediation.AppLovinMediationAdapter",
         "versions":[
            "1.4.1"
         ]
      },
```
`adapters.config`
```
        {
            "name": "AppLovin",
            "settings": {
                "comment": "No info need to be provided for AppLovin in this file. Please put the SDK key into the Android Manifest"
            }
        },
```

This means we need to match the ‘qualifiedName’ field in adapters.info and the ‘name’ field in adapters.config. This is the new section for our plugin’s `build/providers.info.json` file:
```
    "applovin": {
        "adaptersInfo": {
            "identifier": {
                "key": "qualifiedName",
                "value": "com.sponsorpay.mediation.AppLovinMediationAdapter"
            }
        },
        "adaptersConfig": {
            "identifier": {
                "key": "name",
                "value": "AppLovin"
            }
        }
    }
```


Add the following content to `files/res/values/version.xml` -- this is for the google play services integration that applovin requires:
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <integer name="google_play_services_version">6587000</integer>
</resources>
```

The integration instructions say we will need `applovin-sdk-5.4.3.jar`, `sp-mediation-applovin-1.4.1.jar`, `gps.jar`, and `res/values/version.xml` in the android folder in our final build, so we need to add those to the `files` folder so they get copied over.

config.json needs to include all the files we the devkit build process to interact with, so we create the file and add the jars to a `jars` list and res/values/version.xml to a `copyFiles` list. This gets merged with config.json for other providers (and the sponsorpay base), so you just need to include the fields you specifically want to change.

`config.json`
```
{
    "copyFiles": [
        "res/values/version.xml"
    ],

   "jars": [
        "sp-mediation-applovin-1.4.1.jar",
        "applovin-sdk-5.4.3.jar",
        "gps.jar"
    ]
}
```


Next we need to update the manifest files. The sponsorpay plugin separates the different manifest sections into individual files to keep everything together and clear. Integrating applovin requires an extra permission in the `PLUGINS_MANIFEST` block and both an applovin and google play section in the `PLUGINS_APPLICATION` block. Include these by adding the following content to `xmlManifest.xml` and `xmlApplication.xml`, respectively:

`xmlManifest.xml`
```
   <!--AppLovin-->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

`xmlApplication.xml`
```
    <!--AppLovin-->
    <meta-data android:name="applovin.sdk.key" android:value="" />
    <activity android:name="com.applovin.adview.AppLovinInterstitialActivity" />
    <activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />
    <!--GooglePlayServices-->
    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version"/>
```

The applovin integration requires a per-game SDK ID in the `applovin.sdk.key` field we just added. Since we want any per-game information to be stored in the application manifest.json, we need to tell devkit to read a key from the manifest and inject it into the right location, which is what the manifest.xsl files are for. The following changes will copy the `android.appLovinSdkID` key into the `applovin.sdk.key` field we created for manifest.xml above.

`xslKeys.xsl`
```
    <xsl:param name="appLovinSdkID" />
```

`xslTemplates.xsl`
```
   <xsl:template match="meta-data[@android:name='applovin.sdk.key']">
        <meta-data android:name="applovin.sdk.key" android:value="{$appLovinSdkID}"/>
    </xsl:template>
```


#### iOS

Download the Applovin iOS SDK v2.5.4 and Fyber-Applovin iOS Mediation v2.3.0.

Create the `build/applovin/ios` folder with the following structure:
- build/applovin/ios/
  - config.json
  - files/
    - Fyber_AppLovin_Mediation_2.3.0
    - applovin-ios-sdk-2.5.4
    - libAppLovinSdk.a


Simply drop in the Fyber_AppLovin_Mediation_2.3.0 and applovin-ios-sdk-2.5.4 folders, then copy/move the libAppLovinSdk.a from applovin-ios-sdk-2.5.4 up a level.

Now create the contents of config.json. The Fyber mediation files require ARC, so list them in the `arccode` section. List the applovin sdk headers in the `code` section. Additionally, fyber says applovin requires the `-ObjC` linker flag and a list of frameworks, so add them to `additionalLinkerFlags` and `frameworks`. Finally, add the `libAppLovinSdk.a` to frameworks so it gets included correctly as well.

config.json
```
{
	"additionalLinkerFlags": ["-ObjC"],
	"code": [
		"applovin-ios-sdk-2.5.4/headers/ALAd.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdDisplayDelegate.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdLoadDelegate.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdRewardDelegate.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdService.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdSize.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdType.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdUpdateDelegate.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdVideoPlaybackDelegate.h",
		"applovin-ios-sdk-2.5.4/headers/ALAdView.h",
		"applovin-ios-sdk-2.5.4/headers/ALErrorCodes.h",
		"applovin-ios-sdk-2.5.4/headers/ALIncentivizedInterstitialAd.h",
		"applovin-ios-sdk-2.5.4/headers/ALInterstitialAd.h",
		"applovin-ios-sdk-2.5.4/headers/ALSdk.h",
		"applovin-ios-sdk-2.5.4/headers/ALSdkSettings.h",
		"applovin-ios-sdk-2.5.4/headers/ALSwiftHeaders.h",
		"applovin-ios-sdk-2.5.4/headers/ALTargetingData.h"
	],
	"arccode": [
		"Fyber_AppLovin_Mediation_2.3.0/SPAppLovinNetwork.h",
		"Fyber_AppLovin_Mediation_2.3.0/SPAppLovinNetwork.m",
		"Fyber_AppLovin_Mediation_2.3.0/SPAppLovinRewardedVideoAdapter.h",
		"Fyber_AppLovin_Mediation_2.3.0/SPAppLovinRewardedVideoAdapter.m"
	],
	"frameworks": [
		"AVFoundation",
		"CoreGraphics",
		"CoreMedia",
		"MediaPlayer",
		"SystemConfiguration",
		"libAppLovinSdk.a"
	]
}
```
