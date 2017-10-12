
# Getting IR Database Information

## webGetTypeList
```objective-c
-(NSArray*) webGetTypeList : (NSString*)language 
	getNew : (BOOL) newData
``` 

##### description
+ get the supported appliance category (type) list.

##### input
+ `language`: language(location) code such as "cn", "tw", "en", etc.
+ `newData`: YES to pull the data from cloud, NO to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.


##### output
+ `BIRTypeItem` array if succeeded, or nil if failed 

##### remark
+ `BIRTypeItem ` has the following public members:

| member | type | description
| --- | --- | ---
| `typeId` | NSString* | unique id for identifying this type
| `locationName` | NSString* | localized name of this type
| `name` | NSString* | English name of this type


## webGetBrandList
```objective-c
-(NSArray*) webGetBrandList : (NSString*)typeId 
	start : (int)start
	number : (int)number
	language : (NSString*)language 
	brandName : (NSString*)brandName 
	getNew : (BOOL) newData
```

##### description
+ get the supported brand list of the specified type.

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `start`: start index of the brand list
+ `number`: number of brand entries to be returned
+ `language`: language code such as "cn", "tw", etc.
+ `brandName`: brand name keyword to filter the returned list. Can be null to get the whole list. 
+ `newData`: YES to pull the data from cloud, NO to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ `BIRBrandItem` array if succeeded, or nil of failed 

##### remark
+ `BIRBrandItem` has the following public members:

| member | type | description
| --- | --- | ---
| `brandId` | NSString* | unique id for identifying this brand
| `locationName` | NSString* | localized name of this brand
| `name` | NSString* | English name of this brand


## webGetTopBrandList
```objective-c
-(NSArray*) webGetTopBrandList : (NSString*)typeId 
	start : (int)start
	number : (int)num
	language : (NSString*)lang
	getNew : (BOOL)newData
```

##### description
+ get the brand list of the specified type, sorted by the popularity ranking.

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `start`: start index of the brand list
+ `number`: number of brand entries to be returned
+ `lang`: language code such as "cn", "tw", etc.
+ `newData`: YES to pull the data from cloud, NO to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ `BIRBrandItem` array if succeeded, or nil of failed 

##### remark
+ See `webGetBrandList` for the `BIRBrandItem` information.


## webGetRemoteModelList
```objective-c
-(NSArray*) webGetRemoteModelList : (NSString*)typeId 
	andBrand : (NSString*)brandId
	getNew : (BOOL)newData
```

##### description
+ get the remote id list of the specified type and brand

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `brandId`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `newData`: YES to pull the data from cloud, NO to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ `BIRModelItem` array if succeeded, or nil if failed 

##### remark
+ `BIRModelItem ` has the following members:

| member | type | description
| --- | --- | ---
| `model` | NSString* | The id for each individual remote entry in the database. This id is not necessary the model name of the remote controller itself nor the target appliamce model name.
| `machineModel` | NSString* | target appliance model names, separated by comma (,) <br><br>(Note: the list may be appear to be empty or incompleted. This field is for only reference and not recommended for using as the main function for picking the remote controller.)
| `country` | NSString* | country (location) code such as "cn", "tw", "en", etc.
| `releaseTime` | NSString* | date this remote been added to the database.

## webGetKeyName
```objective-c
-(NSArray*) webGetKeyName : (NSString*)typeId 
	language : (NSString*)lang 
	getNew : (BOOL) newData
```

##### description
+ get the key(button) list of the specified type

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `lang`: language code such as "tw", "cn", "en", etc.
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ `BIRKeyName` array if succeeded, or nil if failed 

##### remark
+ `BIRKeyName` has the following members:

| member | type | description
| --- | --- | ---
| `type` | NSString* | type id
| `keyId` | NSString* | key id for identofying each key(button)
| `name` | NSString* | localized name of the key


## webGetSmartPickerKeyList
```objective-c
-(NSArray*) webGetSmartPickerKeyList : (NSString*)typeId 
	getNew : (BOOL)newData
```

##### description
+ get the key(button) list of the specified type

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `getNew`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ NSString array which is the key id list. 


## webVSearch
```objective-c
-(BIRVoiceSearchResultItem*) webVSearch : (NSString*)voiceCommand 
	language : (NSString*)lang
```

##### description
+ search the remote by giving a search string containing the information such as type name, brand name, and/or key name.

##### input
+ `voiceCommand`: type id which can be retrieved from `webGetTypeList`
+ `lang`: language code such as "tw", "cn", "en", etc.

##### output
+ `BIRVoiceSearchResultItem` instance which is the match result on the input string 

##### remark
+ `BIRVoiceSearchResultItem` has the following members:

| member | type | description
| --- | --- | ---
| `typeItem` | `BIRTypeItem*` | type item of the matched remote, could be nil.
| `brandItem` | `BIRBrandItemEx*` | brand item of the matched remote, could be nil.
| `keyItem` | `BIRKeyItem*` | key item of the matched key of the matched remote, could be nil.

where `BIRBrandItemEx ` has the following public members:

| member | type | description
| --- | --- | ---
| `typeId` | NSString* | type id
| `brandId` | NSString* | unique id for identifying this brand
| `locationName` | NSString* | localized name of this brand
| `name` | NSString* | English name of this brand

where `KeyItem` has the following public members:

| member | type | description
| --- | --- | ---
| `keyId` | NSString* | key id
| `locationName` | NSString* | localized name of this key
| `name` | NSString* | English name of this key



## example
```objective-c
BomeansIRKit *kit=[[BomeansIRKit alloc]initWithKey:@”yourKey”];

// get all types
NSArray *types=[kit webGetTypeList:@"cn"];

// get the brand list
BIRTypeItem *type0=types[0];
NSArray *brands= [kit webGetBrandList:type0.typeId
	start:0 number:100
	language:@"cn"
	brandName:nil];
	
// get the remote list
BIRBrandItem *brandName0=brands[0];
NSArray *models = [kit webGetRemoteModelList:type0.typeId
	andBrand:brandName0.brandId];
	
// create a remote
BIRModelItem *model0 = models[0];
id<BIRRemote> myRemote = [kit createRemoteType:type0.typeId 	withBrand:brandName0.brandId 
	andModel:model0.model];
	
// get all keys
NSArray *keys= [myRemote getAllKeys];

// send IR data
[myRemote transmitIR:keys[0] withOption:nil];
```