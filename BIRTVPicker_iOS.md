# BIRTVPicker (protocol)
This protocol is for the manipulating the remote picking process by using presenting test buttons for user to try and get the feedback from the user according to the target appliance's reaction. 

This picker instance is created by calling [createSmartPicker](BomeansIRKit_create#createsmartpicker).

## begin 
```objective-c
-(NSString*) begin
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
```objective-c
-(NSString*) getNextKey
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
```objective-c
-(int) transmitIR
```

##### description
send the IR data of the current key

##### input
* n/a

##### output
* `BIROK` if succeeded, or error code if failed.

##### remark
* n/a

## keyResult 
```objective-c
-(int) keyResult : (BOOL) haveWork
```

##### description
get the user feedback.

##### input
* `haveWork`: YES if the target appliance reacts to the IR data sent by calling `transmitIR`, NO otherwise.

##### output
* `BIR_PNext` - picking process is not yet completed, need to do the next test by calling `getNextKey`.
* `BIR_PFind` - picking process is done. One or more of the remotes are matched. Call `keyResult` to get the matched remote id list.
* `BIR_PFail` - failed to find the matched remote. Most likely the suitable remote does not exist in the database.

##### remark
* n/a

## getPickerResult 
```objective-c
-(NSArray*) getPickerResult
```

##### description
get the matched remote list

##### input
* n/a

##### output
* `BIRRemoteUID` array which is the matched remote list. You can use these information to create the matched remote(s) by calling [createRemoteType](BomeansIRKit_create#createremotetype).

##### remark
* `BIRRemoteUID` has the following public member:

| member | type | description
|---|---|---
| `typeID` | NSString* | type id
| `brandID` | NSString* | brand id
| `modelID` | NSString* | remote id 

