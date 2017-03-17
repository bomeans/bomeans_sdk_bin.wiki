
# Initialization

## setup
```
void setup(
	String apiKey,
	Context context)
```

##### description
+ Initialize the SDK

##### input
+ ```apiKey```: api key applied from Bomeans Design
+ ```context```: application context

##### output
+ n/a

##### remark
+ Must be called first for the SDK to work properly


## setUseChineseServer
```
void setUseChineseServer(
	Boolean cn)
```

##### description
+ Switch to China server

##### input
+ ```cn```: true to switch to China server, false to switch to international server

##### output
+ n/a

##### remark
+ If not called, the default server is the international one.

## setIRHW
```
void setIRHW(
	BIRIRBlaster yourHW)
```

##### description
+ Assign a user-defined class instance which processing all the in/out traffic between the SDK and the underlying IR blaster hardware.

##### input
+ ```yourHW```: user-defined class instance which implements the [BIRIRBlaster](BIRIRBlaster) interface

##### output
+ n/a

##### remark
+ If not called, the default IR data will be routed to the WiFi interface in the form of Bomeans-defined package and protocol. All users with customized hardware should provide this instance to the SDK.

