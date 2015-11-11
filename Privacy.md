###Privacy Considerations###
The advertising identifier collected by ONE SDK is used for serving ads only for users who have opted-in for tracking and the users can reset the value of this identifier any time. To further protect the privacy of users ONE SDK provides parameters to control what data it can collect. These parameters are -
- “GeoInfo” = "YES/NO"; Geographic lat/long is collected only if set to YES
- “NetworkInfo” = "YES/NO"; Service Provider information is collected only if set to YES
- “DeviceInfo” = "YES/NO"; Device information such as Make/Model and Language is collected only if set to YES
                                
The privacy preferences can be set by using NSDictionary type object which stores key-value pairs where the value is a boolean type variable with values of YES or NO. Default values of all parameters are set to YES.
