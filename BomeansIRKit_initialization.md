
# Initialization

## initWithKey
```objective-c
-(id) initWithKey : (NSString*) apiKey
```

##### description
+ Initialize the SDK and get the BomeansIRKit instance.

##### input
+ `apiKey`: api key applied from Bomeans Design

##### output
+ `BomeansIRKit` instance

##### remark
+ Must be called first for the SDK to work properly

##### example
```objective-c
BomeansIRKit *bomeansIrKit= [[BomeansIRKit alloc]initWithKey:@”your_api_key”];
```


## setUseChineseServer
```objective-c
+(void) setUseChineseServer : (BOOL) ch
```

##### description
+ Switch to China server

##### input
+ `ch`: YES to switch to China server, NO to switch to international server

##### output
+ n/a

##### remark
+ If not called, the default server is the international one.


## setIRHW
```objective-c
+(void) setIRHW : (id<BIRIRBlaster>)yourHW
```

##### description
+ Assign a user-defined class instance which processing all the in/out traffic between the SDK and the underlying IR blaster hardware.

##### input
+ `yourHW`: user-defined class instance which is conform to the [BIRIRBlaster](BIRIRBlaster_iOS) protocol

##### output
+ n/a

##### remark
+ If not called or passing nil as the parameter, the default IR data will be routed to the WiFi interface in the form of Bomeans-defined package and protocol. All users with customized hardware should provide this instance to the SDK.

