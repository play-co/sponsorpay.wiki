> NOTE: this is for version of the plugin (2.x) that do not support auto-configuration. Starting in version 3.0.0 you no longer need to go through this process.

#Applovin
Updated 2015-04-20

- Fyber SDK v7.1.0
- Applovin android SDK v5.4.3
- Fyber-Applovin Android Mediation v1.4.1
- Applovin iOS SDK v2.5.4
- Fyber-Applovin iOS Mediation v2.3.0

The following instructions will walk you through adding AppLovin Ads to your devkit game via the fyber/sponsorpay module.

As with all Fyber providers, ensure you have the fyber/sponsorpay module properly set up and working before integrating additional providers. When you're ready, follow the instructions on the Fyber site for how to add providers, including all the necessary changes in the fyber dashboard as well as the provider dashboard if necessary.


##Android

Download the AppLovin SDK (applovin-sdk-5.4.3.jar), the Fyber-AppLovin mediation SDK (sp-mediation-applovin-1.4.1.jar), and the google play services jar (gps.jar) and place them in the android folder of the module.

Create a file at the path <sponserpayplugin>/res/values/version.xml (this is
for the google play services integration) with the following contents:
~~~
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <integer name="google_play_services_version">6587000</integer>
</resources>
~~~


#### android/config.json
- Add the AppLovin, mediation, and gps jars to the `jars` list.
- Add "res/values/version.xml" to the `copyFiles` list.

~~~~
"copyFiles": [
    "SponsorPayPlugin.java",
    "res/values/version.xml"
],
~~~

It should now look something like this:
~~~
    "jars": [
        "sponsorpay-android-sdk.jar",
        "sp-mediation-applovin-1.4.1.jar",
        "applovin-sdk-5.4.3.jar",
        "gcs.jar"
    ],
~~~

#### android/manifest.xml

- Add the following inside the `PLUGINS_MANIFEST` block:
~~~
    <!--AppLovin-->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
~~~

- Add the following inside the `PLUGINS_APPLICATION` block. Note that AppLovin
requires google play services, so this includes adding google play services. If
you are already using google play services, you may not need this.
~~~
    <!--AppLovin-->
    <meta-data android:name="applovin.sdk.key" android:value="" />
    <activity android:name="com.applovin.adview.AppLovinInterstitialActivity" />
    <activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />
    <!--GooglePlayServices-->
    <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version"/>
~~~


#### android/manifest.xsl
- Add the following after the sponsorPaySecurityToken line (line 6 in v2.0.0)
~~~
    <xsl:param name="appLovinSdkID" />
~~~
- Add the following after the xsl:template block for SPONSORPAY_SECURITY_TOKEN (line 16 in v2.0.0)
~~~
    <xsl:template match="meta-data[@android:name='applovin.sdk.key']">
        <meta-data android:name="applovin.sdk.key" android:value="{$appLovinSdkID}"/>
    </xsl:template>
~~~

#### manifest.json (your application manifest)
- Add your AppLovin sdk key to the `android` section of your manifest as `appLovinSdkID`.
~~~
    "android": {
        ...
        "appLovinSdkID": "your-applovin-sdk-key"
    }
~~~

- Add addons.gamekit.android.app_id key:
~~~
    "addons": {
        "gamekit": {
            "android": {
                "app_id": "1234567890"
            }
        }
    }
~~~


## iOS

Download the AppLovin SDK (applovin-ios-sdk-2.5.4) and the Fyber-AppLovin
mediation SDK (Fyber_AppLovin_Mediation_2.3.0), extract them, and place them
in the ios folder of the module.

#### applovin-ios-sdk-2.5.4/libAppLovinSdk.a
- Move applovin-ios-sdk-2.5.4/libAppLovinSdk.a to the iosfolder of the module.

#### ios/config.json
- Add each of the applovin sdk headers to the `code` list.
~~~
    "code": [
        ...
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
    ]
~~~

- Add each of the mediation files to the `arccode` list. If the list does not exist, add it. 
The `arccode` section should now look like this:
~~~
"arccode": [
    "Fyber_AppLovin_Mediation_2.3.0/SPAppLovinNetwork.h",
    "Fyber_AppLovin_Mediation_2.3.0/SPAppLovinNetwork.m",
    "Fyber_AppLovin_Mediation_2.3.0/SPAppLovinRewardedVideoAdapter.h",
    "Fyber_AppLovin_Mediation_2.3.0/SPAppLovinRewardedVideoAdapter.m"
]
~~~

- Add `AVFoundation`, `CoreGraphics`, `CoreMedia`, `SystemConfiguration`,
and `libAppLovinSdk.a` to the `frameworks` list.
