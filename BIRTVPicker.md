# BIRTVPicker (interface)
This interface is for the manipulating the remote picking process by using presenting test buttons for user to try and get the feedback from the user according to the target appliance's reaction. 

This picker instance is created by calling [IRKit.createSmartPicker](IRKit_create#createsmartpicker).

## begin 
```java
String begin()
```

##### description
start the picking process

##### input
* n/a

##### output
* key id which is the first key to be presented to the user for testing.

##### remark
* calling this method will reset the internal states of the smart picker therefore restart the picking process. 


## getNextKey 
```java
String getNextKey()
```

##### description
get next key id for presenting to the user

##### input
* n/a

##### output
* key id which is to be presented to the user for testing.

##### remark
* n/a

## transmitIR 
```java
int transmitIR()
```

##### description
send the IR data of the current key

##### input
* n/a

##### output
* ConstValue.BIROK(0) if succeeded, or error code if failed.

##### remark
* n/a

## keyResult 
```java
int keyResult(
	boolean isWork)
```

##### description
get the user feedback.

##### input
* `isWork`: true if the target appliance reacts to the IR data sent by calling `transmitIR`, false otherwise.

##### output
* `ConstValue.BIR_PNext` - picking process is not yet completed, need to do the next test by calling `getNextKey`.
* `ConstValue.BIR_PFind` - picking process is done. One or more of the remotes are matched. Call `keyResult` to get the matched remote id list.
* `ConstValue.BIR_PFail` - failed to find the matched remote. Most likely the suitable remote does not exist in the database.

##### remark
* n/a

## getPickerResult 
```java
RemoteUID[] getPickerResult()
```

##### description
get the matched remote list

##### input
* n/a

##### output
* `RemoteUID` array which is the matched remote list. You can use these information to create the matched remote(s) by calling [IRKit.createRemote](IRKit_create#createremote).

##### remark
* `RemoteUID` has the following public member:

| member | type | description
|---|---|---
| `typeID` | string | type id
| `brandID` | string | brand id
| `modelID` | string | remote id 