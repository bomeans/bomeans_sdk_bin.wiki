# BIRRemote (interface)
This interface is for the controlling of the remote controller created by `createRemote` and `createBigCombineRemote`

## getAllKeys 
```java
String[] getAllKeys()
```

##### description
get all supported keys in this remote.

##### input
* n/a

##### output
* string array contains all the key ids.

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V|V|V|V


## transmitIR
```java
int transmitIR(
	String keyId,
	String optionId)
```

##### description
send the IR data of the specified key

##### input
+ `keyId`: key id of the target key(button) of the remote
+ `optionId`: key option id of the target key state(option). Set to null for non-AC type of remote.

##### output
+ 0(`ConstValue.BIROK`) if succeeded, or error code if failed

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V|V|V|V

## setKeyOption
```java
int setKeyOption(
	String keyId, 
	String optionId)
```

##### description
Set the remote internal state for AC type remote

##### input
+ `keyId`: key id of the target key(button) of the remote
+ `optionId`: key option id of the target key state(option)

##### output
+ 0(`ConstValue.BIROK`) if succeeded, or error code if failed

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V

## beginTransmitIR
```java
int beginTransmitIR(
	String keyId)
```

##### description
start sending IR data continuously (must call `endTrasmitIR` to stop the data sending)

##### input
+ `keyId`: key id of the target key(button) of the remote
 
##### output
+ 0(`ConstValue.BIROK`) if succeeded, or error code if failed

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
|V| | |

## endTransmitIR
```java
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
```java
String getModuleName()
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
```java
String getBrandName()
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
```java
void setRepeatCount(
	int count)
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
```java
int getRepeatCount()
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
```java
String[] getActiveKeys()
```

##### description
get currently activated keys of the AC type remote. Activated keys by definition are the keys that are enabled for user to press. Activated keys are not necessary the same number of the returned from `getAllKeys`.

##### input
+ n/a 
 
##### output
+ currently activated keys

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V

	
## getKeyOption
```java
BIRKeyOption getKeyOption(
	String keyId)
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
| `options` | String[] | option id list
| `enable` | boolean | true if this is key currently enabled(activated), false otherwise

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V


## getGuiFeature
```java
BIRGUIFeature getGuiFeature()
```

##### description
get the GUI features of this remote. These features are for helping the GUI implementation for AC type remote.

##### input
+ n/a
 
##### output
+ 'BIRGUIFeature' describing the GUI features

##### remark
* `BIRGUIFeature ` has the following public members

| member | type | description
|---|---|---
| `displayType ` | int | possible value:<br><ul><li>ConstValue.BIRGuiDisplayType_NO(0) - no display panel</li><li>ConstValue.BIRGuiDisplayType_YES(1) - has a display panel which is on while powered on</li><li>ConstValue.BIRGuiDisplayType_ALWAYS(2) - has a always on display panel regardless of the power on or off</li></ul>
| `RTC ` | boolean | <ul><li>true - has RTC support</li><li>false - no RTC support</li></ul>
| `timerMode` | int | <ul><li>1 - Only OFF timer is supported</li><li>2 - Support ON and/or OFF timer, can be set only when power is on.</li><li>3 - Support ON and/or OFF timer, can be set regardless of power state.</li><li>4 - Either ON or OFF timer, can be set only when power is on.</li><li>5 - Can set ON timer while powered off; set OFF timer while powered on.</li></ul>
| `timerCountDown` | boolean | <ul><li>true - timer is count down type</li><li>false - timer is not count down type</li></ul>
| `timerClock` | boolean | <ul><li>true - timer is clock type</li><li>false - timer is not clock type</li></ul>

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|

## getTimerKeys
```java
String[] getTimerKeys()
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
```java
void setOffTime( 
	int hour, 
	int minute ,
	int sec)
```

##### description
set the off timer

##### input
+ `hour`: hour of the off timer
+ `minute`: minute of the off timer
+ `sec`: second of the off timer
 
##### output
+ n/a

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|

## setOnTime
```java
void setOnTime(
	int hour, 
	int minute,
	int sec)
```

##### description
set the on timer

##### input
+ `hour`: hour of the on timer
+ `minute`: minute of the on timer
+ `sec`: second of the on timer
 
##### output
+ n/a

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|


## getACStoreDatas
```java
ACStoreDataItem[] getACStoreDatas()
```

##### description
get the internal states of all the keys of the remote. The returned `ACStoreDataItem` array can be saved in storage, and call `restoreACStoreDatas` to restore the states of the remote. 

##### input
+ n/a
 
##### output
+ `ACStoreDataItem[]` containing all key states of the remote.

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V

## restoreACStoreDatas
```java
boolean restoreACStoreDatas(
	ACStoreDataItem[] storeDatas)
```

##### description
restore the remote states by passing the `ACStoreDataItem[]` got from `getACStoreDatas`. 

##### input
+ `storeDatas`: previously saved `ACStoreDataItem[]` data.
 
##### output
+ true if succeeded, false otherwise.

##### availability
| <sub>TV-like</sub> | <sub>TV-Like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | |V|V

