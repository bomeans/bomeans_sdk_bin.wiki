# BIRACPicker (interface)
This interface is for the manipulating the AC-like remote picking process by using presenting test buttons for user to try and get the feedback from the user according to the target appliance's reaction. 

This picker instance is created by calling [IRKit.createAcSmartPicker](IRKit_create#createacsmartpicker).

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
* There is a progressive download procedure in the AC Smart Picker. Calling `transmitIR()` might not return immediately if the internal download process is not yet completed therefore the transmission is delayed. You should wait until `isPickerReady()` returns true before calling `transmitIR()` to avoid the freeze of UI thread.
 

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

for AC-type picker, only one `RemoteUID` instance will be returned once matched.

## isPickerReady
```java
boolean isPickerReady()
```

##### description
check if the picker's internal state has ready.

##### input
* n/a

##### output
* true if the picker is ready, otherwise not.

##### remark
* App should wait for picker ready before calling `transmitIR()`. For example, use a separate thread to wait for `isPickerReady()` and display a progress dialog in main GUI thread.

## getPickerInfo
```java
String getPickerInfo()
```

##### description
get extra information about the current state of the picker.

##### input
* n/a

##### output
* extra information of the internal state of the picker, if any.

##### remark
* This information is usually used for debugging.


## beginAutoPicker
```java
void beginAutoPicker(BIRACSmartPickerCallback callback)
```

##### description
start a new auto-picker session. 
auto-picker: auto running picker, a sequence of test IR signals will be transmitted one by one until the user interruptted while the user finds out the appliance responses to the transmitted IR signal.

##### input
* callback, for receiving the picker result.

##### output
* n/a

##### remark
call `endAutoPicker()` to abort the auto-picker, or `setAutoPickerMatched()` if the appliance responses to the transmitted IR signal. You can also use `setAutoPickerInterval()` to set the interval time between two IR test signals.

## endAutoPicker
```java
void endAutoPicker()
```

##### description
abort a auto-picker session (without getting the result.)

##### input
* n/a

##### output
* n/a

##### remark
* n/a

## setAutoPickerMatched
```java
void setAutoPickerMatched()
```

##### description
during the auto-picker session, calling this method to stop the picker and get the picker result. By design, when the previous transmitted signal can control the target appliance, user can invoke this method to stop the picker and get the selected remote as the result.

##### input
* n/a

##### output
* n/a

##### remark
* n/a


## setAutoPickerInterval
```java
void setAutoPickerInterval(long msec)
```

##### description
set the interval between every two test IR signals for the auto-picker. The default value is 3000(msec)

##### input
* time interval between two IR test signals.


##### output
* n/a

##### remark
* n/a