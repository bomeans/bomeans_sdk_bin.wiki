
# Initialization

## setup
```java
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
```java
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
```java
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

## setCheckUpdateBeforeWebDownload
```java
void setCheckUpdateBeforeWebDownload(
	boolean alwaysCheck)
```
##### since
+ since v.20171116

##### description
+ Force the SDK to connect to the cloud server to check for the update data first before reading data in local caches. For the `IRKit.webGetXXX` APIs, cache data is used if the `getNew` parameter is set to false. In this case you might not get the most up-to-date data since the cache data, if any, is returned first. Set `always` to true will force the SDK to check for updates before reading the cached file. In the case of updated data exists on cloud server, the data will be pulled from server rather than read from caches.

##### input
+ `alwaysCheck`: true to always check the cloud server for updates first for the `IRKit.webGetXXX` APIs.

##### remark
+ Checking the cloud server for updates requires the Internet connection.
+ If not called, the default value of `alwaysCheck` is false.

## setParallelDownload
```java
void setParallelDownload(
	boolean set)
```
##### since
+ since v.20171116

##### description
+ For the `IRKit.webGetXXX` APIs, the underlying AsynTask will use system default threading pool (which is serial threading means one AsynTask is invoked after the previous is done.) Call this function if you want to use parallel threading (for example, several `IRKit.webGetXXX` need to be run at the same time like doing initial data download for brands of all types.)

##### input
+ `set`: true for parallel download, false for serial download

##### remark
+ If not called, `set` is default to false (using serial download by default, compatible to previous veriosn of SDK)
