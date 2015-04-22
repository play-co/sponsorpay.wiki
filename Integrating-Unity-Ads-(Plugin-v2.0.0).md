> NOTE: this is for version of the plugin (2.x) that do not support auto-configuration. Starting in version 3.0.0 you no longer need to go through this process.

#Unity Ads
Updated 2015-04-20

- Fyber SDK v7.1.0
- UnityAds SDK v1.3.10
- Fyber-Unity Android Mediation v2.2.6
- Fyber-Unity iOS Mediation v2.4.3

The following instructions will walk you through adding UnityAds to your devkit game via the fyber/sponsorpay module.

As with all Fyber providers, ensure you have the fyber/sponsorpay module properly set up and working before integrating additional providers. When you're ready, follow the instructions on the Fyber site for how to add providers, including all the necessary changes in the fyber dashboard as well as the provider dashboard if necessary.


##Android

Download the UnityAds SDK (unity-ads.jar) and the Fyber-UnityAds mediation SDK (fyber-mediation-unityads-2.2.6.jar) and place them in the android folder of the module.

#### android/config.json
- If you are not using the fyber adapters.config and adapters.info files, remove them from the `copyGameFiles` list.
- Add the UnityAds and Fyber-UnityAds mediation jars to the `jars` list.

#### android/manifest.xml

- Add the following inside the `PLUGINS_MANIFEST` block:
~~~
	<!--UnityAds-->
	<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
~~~

- Add the following inside the `PLUGINS_APPLICATION` block:
~~~
	<!--UnityAds-->
	 <activity android:name="com.unity3d.ads.android.view.UnityAdsFullscreenActivity"
		android:configChanges=
		"fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
		android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
		android:hardwareAccelerated="true" />
~~~


## iOS

Download the UnityAds SDK (UnityAds.framework, UnityAds.bundle) and the Fyber-UnityAds mediation SDK (Fyber_UnityAds_Mediation_2.4.3) and place them in the ios folder of the module.

#### ios/config.json
- Add each of the mediation files to the `arccode` list. If it does not exist, add it. 
The `arccode` section should look like this:
~~~
"arccode": [
    "Fyber_UnityAds_Mediation_2.4.3/SPUnityAdsNetwork.h",
    "Fyber_UnityAds_Mediation_2.4.3/SPUnityAdsNetwork.m",
    "Fyber_UnityAds_Mediation_2.4.3/SPUnityAdsRewardedVideoAdapter.h",
    "Fyber_UnityAds_Mediation_2.4.3/SPUnityAdsRewardedVideoAdapter.m"
]
~~~

- Add `UnityAds.bundle` to the `resources` list.
- Add `CoreMedia` to the `frameworks` list.
- Add `UnityAds.framework` to the `frameworks` list.



## Integration Diff
This a diff of the UnityAds changes from v2.0.0 of the plugin. Note - this is config only - follow the instructions for adding the necessary files.

~~~
diff --git a/android/config.json b/android/config.json
index 4a4f5ef..be770a7 100644
--- a/android/config.json
+++ b/android/config.json
@@ -8,7 +8,9 @@
 	],
 	"libraries": [],
 	"jars": [
-		"sponsorpay-android-sdk.jar"
+		"sponsorpay-android-sdk.jar",
+		"fyber-mediation-unityads-2.2.6.jar",
+		"unity-ads.jar"
 	],
 	"injectionXML": "manifest.xml",
 	"injectionXSL": "manifest.xsl"
diff --git a/android/manifest.xml b/android/manifest.xml
index bc0c2cc..8dae25f 100644
--- a/android/manifest.xml
+++ b/android/manifest.xml
@@ -5,6 +5,9 @@
 	<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
 	<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
 
+	<!--UnityAds-->
+	<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
+
 <!--END_PLUGINS_MANIFEST-->
 <!--START_PLUGINS_APPLICATION-->
 	<!--SponsorPay-->
@@ -26,4 +29,11 @@
 		android:configChanges="screenSize|orientation"
 		android:name="com.sponsorpay.publisher.mbe.SPBrandEngageActivity"
 		android:hardwareAccelerated="true"/>
+
+	<!--UnityAds-->
+	 <activity android:name="com.unity3d.ads.android.view.UnityAdsFullscreenActivity"
+		android:configChanges=
+		"fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
+		android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
+		android:hardwareAccelerated="true" />
 <!--END_PLUGINS_APPLICATION-->
diff --git a/ios/config.json b/ios/config.json
index c2933fd..e9b655e 100644
--- a/ios/config.json
+++ b/ios/config.json
@@ -45,15 +45,22 @@
 		"sponsorpay-sdk-lib/SponsorPaySDK.h"
 	],
 	"arccode": [
+		"Fyber_UnityAds_Mediation_2.4.3/SPUnityAdsNetwork.h",
+		"Fyber_UnityAds_Mediation_2.4.3/SPUnityAdsNetwork.m",
+		"Fyber_UnityAds_Mediation_2.4.3/SPUnityAdsRewardedVideoAdapter.h",
+		"Fyber_UnityAds_Mediation_2.4.3/SPUnityAdsRewardedVideoAdapter.m"
 	],
 	"resources": [
-		"sponsorpay-sdk-lib/libSponsorPaySDK-7.1.0.a"
+		"sponsorpay-sdk-lib/libSponsorPaySDK-7.1.0.a",
+		"UnityAds.bundle"
 	],
 	"frameworks": [
 		"AdSupport",
 		"CoreLocation",
+		"CoreMedia",
 		"CoreTelephony",
 		"MediaPlayer",
-		"sponsorpay-sdk-lib/libSponsorPaySDK-7.1.0.a"
+		"sponsorpay-sdk-lib/libSponsorPaySDK-7.1.0.a",
+		"UnityAds.framework"
 	]
 }
~~~