This is the list of data elements collected by ONE SDK, the description of the data items and the purpose.

- IFA  
    The Identifier For Advertiser is an alphanumeric string that is unique to each device, and uses an uppercase format with hyphens. For example, "AAAAAAAAA-BBBB-CCCC-1111-222222220000"). The user can reset this value any time.
Advertising identifier is used to identify the device for serving advertisements.

- do not track  
    YES or NO value that indicates whether the user has limited ad tracking enabled.If the user has opted-in for tracking the advertising identifier is used to serve advertisements.If the user has opted-out the advertising identifier is used only for the following purposes: frequency capping, attribution, conversion events, estimating the number of unique users, advertising fraud detection, and debugging.

- iOS IFV  
    Identifier for Vendors (IFV) is an alphanumeric string unique to a vendor for any given device.The value of this property is the same for apps that come from the same vendor running on the same device. A different value is returned for apps on the same device that come from different vendors, and for apps on different devices regardless of vendor. This Uniquely identifies a device to the application  vendor (developer) for cross-promotional advertising.

- geo  
    Geographic information of the device, latitude and longitude fetched from GPS. Used for accurately identifying device location between 10 to 100 meters

- Make/Model  
    Information about model of the device incase of iPhone 4, 4s, etc. Used to identify device capabilities for advertisement.

- Language   
    Handset selected language. Used for localization of advertisements

- MCC/MNC  
Mobile country code information and Mobile Network Code unique to the service provider.Used for whitelisting / blacklisting of advertisements.
