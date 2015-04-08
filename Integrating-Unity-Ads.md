#Unity Ads
Updated 2015-04-08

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
