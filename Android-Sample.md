###Code Snippet###
**Define your ad unit under  values > strings.xml**

    <?xml version="1.0" encoding="utf-8"?>
    <string name="app_name">ONE SDK</string>
    <string name="hello_world">Hello world!</string>
    <string name="action_settings">Settings</string>
    
    <string name="multipleAdsize">/9331***/6608***/multipleAdSize</string>
    <string name="InterstitialAd">/5***/li***/test_interstitial</string>
    <string name="allSize">/56**/li***/test_all_size_unit</string>  

**Under Activity Class - (For All Ads Call)**

    // Create LinOneSDK object
    // here lin-xx-xxxxxxxxxx is Publisher Code and is mandatory.

    LinOneBanner linoneBanner1 = new LinOneBanner(this,"lin-xx-xxxxxxxxxx");

    // Set respective Ad unit

    linoneBanner1.setAdUnitId(this, getResources().getString(R.string.multipleAdsize)); 

    // Set bundle, if required to send extra param to DFP call

    Bundle bundle = new Bundle();
    bundle.putString("TEST_PARAM", "This_is_extra_param");

    // Add linonebanner object to layout.

    linearLayout.addView(linoneBanner1);

    // Call ShowAd to get ads. Here Bundle is optional. Here you can provide multiple ad sizes

    linoneBanner1.showAd(bundle,new AdSize(88, 31),new AdSize(300, 50), new AdSize(300, 250));

    // Handle events - mandatory - introduced with version 2.0

    @override
    protected void onResume(){
        linoneBanner1.resume();
        super.onResume();
    }

    @override
    protected void onPause(){
    linoneBanner1.pause();
    super.onPause();
    }

**Under Activity Class - (For Interstitial Ads Call)**

    // Create LinOneSDK object
    // here lin-xx-xxxxxxxxxx is Publisher Code and is mandatory.
**For Publisher Code contact partners@one-mobile.com**

    LinOneBanner interstitalAd = new LinOneBanner(this,"lin-xx-xxxxxxxxxx");

    // Set respective Ad unit and get PublisherInterstialAd

    PublisherInterstitialAd mPublisherInterstitialAd  = interstitalAd.setInterstitialAd ( getResources(). getString ( R.string.InterstitialAd) );

    // Set bundle, if required to send extra param to DFP call

    Bundle bundle = new Bundle();
    bundle.putString("TEST_PARAM", "This_is_extra_param");
    
    // Request for a new Interstitial Ad. Here Bundle is optional. 

    interstitalAd.requestNewInterstitial(bundle);
    
    // Ideally to show interstitial ads is after certain event eg. end of game level, move to another section of category etc.
    // In our sample we will show Interstitial ad on click of button.

    buttonInterstitial.setOnClickListener(new View.OnClickListener() { 
        @Override
	    public void onClick(View v) {
		            if (mPublisherInterstitialAd.isLoaded()) {
		                      Log.i("interstitial", "Show Ads");
		                      mPublisherInterstitialAd.show();
	     	            } else {
	    	                  Log.i("interstitial", "Ad not loaded");
	    	            }
	                 }
	         });

    // Handle events - mandatory - introduced with version 2.0

    @override
    protected void onResume(){
      interstitalAd .resume();
      super.onResume();
    }

    @override
     protected void onPause(){
        interstitalAd .pause();
        super.onPause();
     }

    //Handle Interstitial Close event. On Close app can call up next ad request in advance.

                  mPublisherInterstitialAd.setAdListener(new AdListener() {
		            @Override
		            public void onAdClosed() {
		            	interstitalAd.requestNewInterstitial(bundle);
		                Log.i("interstitial", "Ad close");
		            }
                 });

