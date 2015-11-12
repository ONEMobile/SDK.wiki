##Android SDK##  

This is the list of data elements collected by ONE SDK, the description of the data items and the purpose.

- **AndroidID**  
The ANDROID ID for Android devices is a 64-bit number (as a hex string) that is randomly generated on the first boot of a device and typically remains constant for the lifetime of the device. This value is formatted as lower case. This is used as the unique device identifier. which can help in understanding user pattern going further. This can be changed when user re-installs the OS

- **Google AID**  
The Google Advertising Identifier (AID) is a unique, user-specific, and resettable ID for advertising provided by Google Play services, which exposes an API for accessing the advertising ID of the user as a string, in the universally unique identifier (UUID) format similar to “38400000-8cf0-11bd-b23e-10b96e40000d”
Advertising identifier is used to identify the device for serving advertisements.

- **Device ID**  
The DEVICE ID for Android devices is a unique device ID whose value is formatted as lower case.
This is universally unique identifier to be used for mapping the device and updating, if other identifiers are changed.

- **MAC Address (Wi-Fi)**  
The MAC address of any Internet-connected device is the network address that uniquely identifies the wireless network adapter of the device, formatted as upper case with colons (for example, "AA:BB:CC:DD:EE:FF").

- **MCC**  
Mobile country code information provided by the SIM.Used for whitelisting / blacklisting of advertisements.

- **MNC**  
Mobile network code unique for service provider in the country.Used for whitelisting / blacklisting of advertisements.

- **IMEI**  
International Mobile Equipment Identity (IMEI) for GSM smartphone devices

- **Serial iD**  
Serial ID for tablet devices without a cellular radio


- **Geo**  
Geographic information of the device. Used for accurately identifying device location between 10 to 100 meters

- **Make**  
Information about make of the device. Used to identify device capabilities for advertisement.

- **Model**  
Information about model of the device incase of iPhone 4, 4s, etc. Used to identify device capabilities for advertisement.

- **Language**  
Handset selected language.Used for localization of advertisements.

- **OS Version**  
Operating System version.

- **Timezone**  
Understand location of the user.

- **IP Address**  
IP address of the device, if device is on Wi-Fi. Used for fetching user location, if his location is turned off.


***

##iOS SDK##  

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
