
# Create Remote Controller

## createRemoteType
```
-(id <BIRRemote>) createRemoteType : (NSString*)type 
	withBrand : (NSString*) brand
	andModel : (NSString*) model
	getNew:(BOOL)newData
``` 

##### description
+ create a remote controller.

##### input
+ `type`: type id which can be retrieved from webGetTypeList
+ `brand`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `model`: model id, or the remote id, which can be retrieved from `webGetModelList`. If nil is passing, a universal remote controller will be created. (see note)
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### note

+ A universal remote controller is a pseudo remote which is the combination of several popular remotes of a specific brand. To compare with a general single remote controller, several IR signals which corresponding to the underlying remotes are sent back to back when a button of the universal remote is activated.

##### output
+ returns a pointer to the created [BIRRemote](BIRRemote_iOS) instance if succeeded, or nil if failed.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| V | V (Simplified-keys) | V | V (Simplified-keys)

##### example
```
// initialize
BomeansIRKit *bomeansIrKit= [[BomeansIRKitalloc]initWithKey:@”yourKey”];

// create a TV remote
id myRemote = [bomeansIrKitcreateRemoteType:@"1" withBrand:@"13" andModel:@"LCD09"];

// create a TV simplified-key universal remote
id myRemote = [bomeansIrKit createRemoteType:@"1" withBrand:@"13" andModel:nil];

// create an AC remote
id myAC = [bomKit createRemoteType:@"2" withBrand:@"1449" andModel:@"DAIKIN-423A13"];

// create an AC simplified-key universal remote
id myAC = [bomKit createRemoteType:@"2" withBrand:@"1449" andModel:nil];
```

## createBigCombineRemote
```
-(id<BIRRemote>) createBigCombineRemote : (NSString*)type
	withBrand : (NSString*) brand
	getNew : (BOOL)newData
``` 

##### description
+ create a universal remote controller with all keys contained in the underlying remotes are exposed for controlling.

##### input
+ `type`: type id which can be retrieved from webGetTypeList
+ `brand`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ returns a pointer to the created [BIRRemote](BIRRemote_iOS) instance if succeeded, or nil if failed.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | V |  | 

##### example
```
BomeansIRKit *bomKit=[[BomeansIRKit alloc]initWithKey:@”yourKey”]; 
id myFullKeyRemote = [bomKit createBigCombineRemote:@"1" withBrand:@"1449" ];
```

## createSmartPicker
```
-(id) createSmartPicker : (NSString*)type 
	withBrand : (NSString*)brand 
	getNew:(BOOL)newData
``` 

##### description
+ create a smart picker instance for manipulating the interactive remote picking process.

##### input
+ `type`: type id which can be retrieved from webGetTypeList
+ `brand`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ returns a pointer to the created [BIRTVPicker](BIRTVPicker_iOS) instance if succeeded, or nil if failed.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| V | |  | 

## createSmartPicker (with customized key sequence)
```
-(id) createSmartPicker : (NSString*)type 
	withBrand : (NSString*)brand 
        withKey : (NSArray*)keyArray
	getNew:(BOOL)newData
``` 

##### description
+ create a smart picker instance for manipulating the interactive remote picking process. The appearing key sequence for the smart picker can be customized by giving `keyArray`

##### input
+ `type`: type id which can be retrieved from webGetTypeList
+ `brand`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `keyArray`: customize key sequences
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ returns a pointer to the created [BIRTVPicker](BIRTVPicker_iOS) instance if succeeded, or nil if failed.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| V | |  | 


