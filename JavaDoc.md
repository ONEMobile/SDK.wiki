# **Class LinOneBanner**

 
### Constructor and Description
`LinOneBanner(Context context, AttributeSet attrs)`  
This method is used to show AD and handle background service when called from layout.xml

`LinOneBanner(Context context, AttributeSet attrs, int defStyle)`  
This method is used to show AD and handle background service when called from layout.xml

`LinOneBanner(Context context1, java.lang.String duid)`  
This is the constructor for LINONE SDK take context and a unique publisherID which help to track apps   for each Publisher

`LinOneBanner(Context context1, java.lang.String duid,boolean disableAds)`  
This is the Constructor for LINONE SDK  take context, unique publisherID and a flag with boolean true to keep SDK for not to showing ads on particular page.True for SDK disable and False for SDK enable 


### Method Summary

**Google SDK Overriden Methods**
- `void destroy()`  
- `com.google.android.gms.ads.AdListener getAdListener()`  
- `com.google.android.gms.ads.AdSize getAdSize()`   
- `com.google.android.gms.ads.AdSize[] getAdSizes()`  
- `java.lang.String getAdUnitId()`  
- `com.google.android.gms.ads.doubleclick.AppEventListener getAppEventListener()`   
- `java.lang.String getMediationAdapterClassName()`    
- `com.google.android.gms.ads.doubleclick.OnCustomRenderedAdLoadedListener getOnCustomRenderedAdLoadedListener()`   
- `void onConnected(Bundle connectionHint)`   
- `void onConnectionFailed(com.google.android.gms.common.ConnectionResult result)`   
- `void onConnectionSuspended(int cause)`   
- `void pause()`  
- `void recordManualImpression()`  
- `void requestNewAd()`  
- `void requestNewAd(Bundle bundle)`  
- `void requestNewInterstitial()`  
- `void requestNewInterstitial(Bundle bundle)`  
- `void resume()`   
- `void setAdListener(com.google.android.gms.ads.AdListener adListener)`  

**SDK's Custom Methods**

- `void setAdUnitId(Context mContext, java.lang.String adUnitId)`   
    This method is to set adUnit
- `void setAppEventListener(com.google.android.gms.ads.doubleclick.AppEventListener appEventListener)`   
- `com.google.android.gms.ads.doubleclick.PublisherInterstitialAd setInterstitialAd(java.lang.String adUnitId)`  
    Method to initialize Interstitial Ad with a DFP adUnit
- `void setOnCustomRenderedAdLoadedListener(com.google.android.gms.ads.doubleclick.OnCustomRenderedAdLoadedListener onCustomRenderedAdLoadedListener)`    
 
- `void showAd(com.google.android.gms.ads.AdSize... adSizes)`  
    This is a custom built method over Google SDK to show ad.

- `void showAd(Bundle bundle, com.google.android.gms.ads.AdSize... adSizes)`  
    This is a custom built method over Google SDK to show ad with Bundle for extra parameter 
- `String getBuildVersion()`  
    For version control.

**Deprecated**  
- `void showAd(LinOneBanner.AD_SIZES adSize)`  
- `void showAd(LinOneBanner.AD_SIZES adSize, Bundle extras)`  
- `void showAd(LinOneBanner.AD_SIZES adSize, int width, int height)`   
- `void showAd(LinOneBanner.AD_SIZES adSize, int width, int height, Bundle extras)`   