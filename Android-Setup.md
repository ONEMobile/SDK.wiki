###Setup###
The following section shows how to create a sample project within Eclipse and integrate ONE SDK for ads.

- Open up Eclipse, and navigate to File >New > Android Application Project.Add the following jar files into your project libs folder-:
    * gson-2.2.2.jar file
    * onesdk.jar file
    * com.android.support:support-v4:23.0.1


-  Add Library Google Play Services lib into this project.  
    `For this Right Click on Project > Properties > Android > Add google-play-services_lib > Apply`

-  Add the gson2.2.2.jar, android-support-v4.jar, ONE SDK file into your build path of your project.
-  Check three of the jar files into Order and Export Tab

**Note: For Target Api 23 android-support-v4.jar is must for check permission.**
 
-  Open Your Project and add the following permissions in your project AndroidManifest.xml sample file for configuration and user permission.


    `<uses-permission android:name="android.permission.INTERNET" />`   
    `<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />`   
    `<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />`     
    `<uses-permission android:name="android.permission.READ_PHONE_STATE" />`  
    `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION/>`   
    `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`   

    `<service android:name="com.lib.linonesdkandroid.LinSdkService" android:exported="false" />`   

    `<activity`  
     `android:name="com.google.android.gms.ads.AdActivity"`  
     `android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"`  
       `android:theme="@android:style/Theme.Translucent"/>`  


