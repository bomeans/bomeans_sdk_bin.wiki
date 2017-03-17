# BIRRemote (protocol)
This protocol is for the controlling of the remote controller created by `createRemoteType` and `createBigCombineRemote`

## getAllKeys 
```objective-c
-(NSArray*) getAllKeys
```

##### description
get all supported keys in this remote.

##### input
* n/a

##### output
* NSString array contains all the key ids.

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V|V|V|V


## transmitIR
```objective-c
-(int) transmitIR : (NSString*) keyId 
	withOption : (NSString*) option
```

##### description
send the IR data of the specified key

##### input
+ `keyId`: key id of the target key(button) of the remote
+ `option`: key option id of the target key state(option). Set to nil for non-AC type of remote.

##### output
+ `BIROK` if succeeded, or error code if failed

##### remark
+ for AC remote, option id set to nil will set the option to the next available option of the key. For temperature key (`IR_ACKEY_TEMP`), option can be set to "UP" or "DOWN" to automatically move to the next temperature up or down respectively.

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V|V|V|V

## setKeyOption
```objective-c
-(int) setKeyOption : (NSString*) keyId 
	withOption : (NSString*) option
```

##### description
Set the remote internal state for AC type remote

##### input
+ `keyId`: key id of the target key(button) of the remote
+ `option`: key option id of the target key state(option)

##### output
+ `BIROK` if succeeded, or error code if failed

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V

## beginTransmitIR
```objective-c
-(int) beginTransmitIR : (NSString*) keyId
```

##### description
start sending IR data continuously (must call `endTransmitIR` to stop the data sending)

##### input
+ `keyId`: key id of the target key(button) of the remote
 
##### output
+ `BBIROK` if succeeded, or error code if failed

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V| | |

## endTransmitIR
```objective-c
void endTransmitIR()
```

##### description
stop sending IR data.

##### input
+ n/a
 
##### output
+ n/a

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V| | |


## getModuleName
```objective-c
-(NSString*) getModuleName
```

##### description
get the remote id. (though a bit confusing, the module name here is actually the remote id which is used for uniquely identifying the remote entry in the database.)

##### input
+ n/a
 
##### output
+ remote id

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V| |V|


## getBrandName
```objective-c
-(NSString*) getBrandName
```

##### description
get the brand id for this remote

##### input
+ n/a
 
##### output
+ brand id

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V|V|V|V


## setRepeatCount
```objective-c
-(void) setRepeatCount : (int)count
```

##### description
set the repeat count for the IR data. The repeat count is the number of repeat frames to be sent for one `transmitIR` call. 

##### input
+ `count`: number of repeat frames
 
##### output
+ n/a

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V| | |


## getRepeatCount
```objective-c
-(int) getRepeatCount
```

##### description
get the repeat count for the IR data for one `transmitIR` call. 

##### input
+ n/a 
 
##### output
+ number of repeat frames

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V| | |


## getActiveKeys
```objective-c
-(NSArray*) getActiveKeys
```

##### description
get currently activated keys of the AC type remote. Activated keys by definition are the keys that are enabled for user to press. Activated keys are not necessary the same number of the returned from `getAllKeys`.

##### input
+ n/a 
 
##### output
+ NSString array containing currently activated keys

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V

	
## getKeyOption
```objective-c
-(BIRKeyOption*) getKeyOption: (NSString*) keyId
```

##### description
get all possible options of the specified key

##### input
+ `keyId`: the target key id
 
##### output
+ 'BIRKeyOption' describing the key options and all other information.

##### remark
* `BIRKeyOption` has the following public members

| member | type | description
|---|---|---
| `currentOption` | int | current selected option
| `options` | NSMutableArray* | option id list
| `enable` | BOOL | YES if this is key currently enabled(activated), NO otherwise

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V


## getGuiFeature
```objective-c
-(BIRGUIFeature*) getGuiFeature
```

##### description
get the GUI features of this remote. These features are for helping the GUI implementation for AC type remote.

##### input
+ n/a
 
##### output
+ 'BIRGUIFeature' describing the GUI features

##### remark
* `BIRGUIFeature` has the following public members

| member | type | description
|---|---|---
| `displayType ` | int | possible value:<br><ul><li>BIRGuiDisplayType_NO(0) - no display panel</li><li>BIRGuiDisplayType_YES(1) - has a display panel which is on while powered on</li><li>BIRGuiDisplayType_ALWAYS(2) - has a always on display panel regardless of the power on or off</li></ul>
| `RTC ` | BOOL | <ul><li>YES - has RTC support</li><li>NO - no RTC support</li></ul>
| `timerMode` | int | <ul><li>1 - Only OFF timer is supported</li><li>2 - Support ON and/or OFF timer, can be set only when power is on.</li><li>3 - Support ON and/or OFF timer, can be set regardless of power state.</li><li>4 - Either ON or OFF timer, can be set only when power is on.</li><li>5 - Can set ON timer while powered off; set OFF timer while powered on.</li></ul>
| `timerCountDown` | BOOL | <ul><li>YES - timer is count down type</li><li>NO - timer is not count down type</li></ul>
| `timerClock` | BOOL | <ul><li>YES - timer is clock type</li><li>NO - timer is not clock type</li></ul>


##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|

## getTimerKeys
```objective-c
-(NSArray*) getTimerKeys
```

##### description
get timer key(s) of this remote

##### input
+ n/a 
 
##### output
+ timer key id list

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|

## setOffTime
```objective-c
-(void) setOffTimeHour : (int)h 
	minute :(int) m  
	second : (int) s
```

##### description
set the off timer

##### input
+ `h`: hour of the off timer
+ `m`: minute of the off timer
+ `s`: second of the off timer
 
##### output
+ n/a

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|

## setOnTime
```objective-c
-(void) setOnTimeHour : (int)h 
	minute : (int) m  
	second : (int) s
```

##### description
set the on timer

##### input
+ `h`: hour of the on timer
+ `m`: minute of the on timer
+ `s`: second of the on timer
 
##### output
+ n/a

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|


## getACStoreDatas
```objective-c
-(NSArray*) getACStoreDatas
```

##### description
get the internal states of all the keys of the remote. The returned `BIRACStoreDataItem` array can be saved in storage, and call `restoreACStoreDatas` to restore the states of the remote. 

##### input
+ n/a
 
##### output
+ `BIRACStoreDataItem` array containing all key states of the remote.

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V


## restoreACStoreDatas
```objective-c
-(BOOL) restoreACStoreDatas : (NSArray*)storeData
```

##### description
restore the remote states by passing the `BIRACStoreDataItem` array got from `getACStoreDatas`. 

##### input
+ `storeDatas`: previously saved `BIRACStoreDataItem` array data.
 
##### output
+ YES if succeeded, NO otherwise.

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V

