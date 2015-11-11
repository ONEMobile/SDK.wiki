###Setup###

The following section shows how to create a sample project within Xcode and integrate ONE SDK for ads.

-  Open up Xcode, and navigate to File > New > Project. Select Single View Application under iOS applications, and click Next.   
-  Give your project the name "LinDFPBannerExample". Make sure you're also using the language "Objective-C". Then click Next.
-  Select a location for your project, and click Create.
-  You now need to add -ObjC to the Other Linker Flags of your application target's build setting: linker flag is required by google sdk part of prerequisite 
-  If you don't already have the Google Mobile Ads SDK and LinDFPBannerSDK  download it  and unzip it.
-  Right-click on the DFPBannerExample project, and choose Add Files To "LinDFPBannerExample". Add the entire Google Mobile Ads SDK folder and LinDFPBannerSDK to your project.
