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

`void destroy()`  
`com.google.android.gms.ads.AdListener getAdListener()`  
`com.google.android.gms.ads.AdSize getAdSize()`   
`com.google.android.gms.ads.AdSize[] getAdSizes()`  
`java.lang.String getAdUnitId()`  
`com.google.android.gms.ads.doubleclick.AppEventListener getAppEventListener()`   
`java.lang.String getMediationAdapterClassName()`    
`com.google.android.gms.ads.doubleclick.OnCustomRenderedAdLoadedListener getOnCustomRenderedAdLoadedListener()`   
`void onConnected(Bundle connectionHint)`   
`void onConnectionFailed(com.google.android.gms.common.ConnectionResult result)`   
`void onConnectionSuspended(int cause)`   
`void pause()`  
`void recordManualImpression()`  
`void requestNewAd()`  
This method is to request for new ad
void
requestNewAd(Bundle bundle)
This method is to request for new ad with extra parameters
void
requestNewInterstitial()
This method will make new Interstitial ad request from DFP
void
requestNewInterstitial(Bundle bundle)
This method will make new Interstitial ad request from DFP with Bundle for extra parameters
void
resume() 
void
setAdListener(com.google.android.gms.ads.AdListener adListener) 
void
setAdUnitId(Context mContext, java.lang.String adUnitId)
This method is to set adUnit
void
setAppEventListener(com.google.android.gms.ads.doubleclick.AppEventListener appEventListener) 
com.google.android.gms.ads.doubleclick.PublisherInterstitialAd
setInterstitialAd(java.lang.String adUnitId)
Method to initialize Interstitial Ad with a DFP adUnit
void
setOnCustomRenderedAdLoadedListener(com.google.android.gms.ads.doubleclick.OnCustomRenderedAdLoadedListener onCustomRenderedAdLoadedListener) 
void
showAd(com.google.android.gms.ads.AdSize... adSizes)
This is a custom built method over Google SDK to show ad.
void



String  
showAd(Bundle bundle, com.google.android.gms.ads.AdSize... adSizes)
This is a custom built method over Google SDK to show ad with Bundle for extra parameter 
                                                                                                                   getBuildVersion() (Added in version 3.0)
void
showAd(LinOneBanner.AD_SIZES adSize)
Deprecated. 
void
showAd(LinOneBanner.AD_SIZES adSize, Bundle extras)
Deprecated. 
void
showAd(LinOneBanner.AD_SIZES adSize, int width, int height)
Deprecated. 
void
showAd(LinOneBanner.AD_SIZES adSize, int width, int height, Bundle extras)
Deprecated. 