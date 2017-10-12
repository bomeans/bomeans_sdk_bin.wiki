
# Getting IR Database Information

## webGetTypeList
```
AsyncTask<?,?,?> webGetTypeList(
	String language, 
	boolean newData, 
	IWebAPICallBack userIf)
``` 

##### description
+ get the supported appliance category (type) list.

##### input
+ ```language```: language(location) code such as "cn", "tw", "en", etc.
+ ```newData```: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ ```userIf```: callback thats will be invoked when download is completed. The ```TypeItem[]``` will be returned if succeeded.

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the downloading.
+ `TypeItem` has the following public members:

| member | type | description
| --- | --- | ---
| `typeId` | string | unique id for identifying this type
| `locationName` | string | localized name of this type
| `name` | string | English name of this type

##### example
```
AsyncTask<?,?,?> task = IRKit.webGetTypeList(locationCode, getNew, new IWebAPICallBack() {

	@Override
	public void onPreExecute() { }

	@Override
	public void onPostExecute(Object arrayObj, int error) {
		if (error == ConstValue.BIRNoError) {
            TypeItem[] typeItemArray = (TypeItem[]) arrayObj;
        } else {
        	// error handling
        }
	}

	@Override
	public void onProgressUpdate(Integer... progress) { }
});
```

## webGetBrandList
```
AsyncTask<?,?,?> webGetBrandList(
	String typeId, 
	int start, 
	int number, 
	String language, 
	String brandName, 
	boolean newData, 
	IWebAPICallBack userIf)
```

##### description
+ get the supported brand list of the specified type.

##### input
+ ```typeId```: type id which can be retrieved from ```webGetTypeList```
+ ```start```: start index of the brand list
+ ```number```: number of brand entries to be returned
+ ```language```: language code such as "cn", "tw", etc.
+ ```brandName```: brand name keyword to filter the returned list. Can be null to get the whole list. 
+ ```newData```: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ ```userIf```: callback thats will be invoked when download is completed. The ```BrandItem[]``` will be returned if succeeded. 

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the dowloading.
+ `BrandItem` has the following public members:

| member | type | description
| --- | --- | ---
| `brandId` | string | unique id for identifying this brand
| `locationName` | string | localized name of this brand
| `name` | string | English name of this brand

##### example
```
AsyncTask<?, ?, ?> task = IRKit.webGetBrandList(typeId, 0, 10000, locationCode, null, getNew, new IWebAPICallBack() {
	@Override
	public void onPreExecute() {}

	@Override
	public void onPostExecute(Object arrayObj, int error) {
		if (error == ConstValue.BIRNoError) {
            BrandItem[] brandItemArray = (BrandItem[]) arrayObj;
        } else {
        	// error handling
        }
	}

	@Override
	public void onProgressUpdate(Integer... progress) {}
});
```

## webGetTopBrandList
`
AsyncTask<?,?,?> webGetTopBrandList(
	String typeId, 
	int start, 
	int number, 
	String language,  
	boolean newData, 
	IWebAPICallBack userIf)
`

##### description
+ get the brand list of the specified type, sorted by the popularity ranking.

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `start`: start index of the brand list
+ `number`: number of brand entries to be returned
+ `language`: language code such as "cn", "tw", etc.
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ `userIf`: callback thats will be invoked when download is completed. The `BrandItem[]` will be returned if succeeded. 

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the dowloading.

##### example
```
AsyncTask<?, ?, ?> task = IRKit.webGetTopBrandList(typeId, 0, 10000, locationCode, getNew, new IWebAPICallBack() {
	@Override
	public void onPreExecute() {}

	@Override
	public void onPostExecute(Object arrayObj, int error) {
		if (error == ConstValue.BIRNoError) {
            BrandItem[] brandItemArray = (BrandItem[]) arrayObj;
        } else {
        	// error handling
        }
	}

	@Override
	public void onProgressUpdate(Integer... progress) {}
});
```

## webGetRemoteModelList
`
AsyncTask<?,?,?> webGetRemoteModelList(
	String typeId,
	String brandId,
	boolean newData,
	IWebAPICallBack userIf)
`

##### description
+ get the remote id list of the specified type and brand

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `brandId`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ `userIf`: callback thats will be invoked when download is completed. The `ModelItem[]` will be returned if succeeded. 

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the dowloading.
+ `ModelItem` has the following members:

| member | type | description
| --- | --- | ---
| `model` | string | The id for each individual remote entry in the database. This id is not necessary the model name of the remote controller itself nor the target appliamce model name.
| `machineModel` | string | target appliance model names, separated by comma (,) <br><br>(Note: the list may be appear to be empty or incompleted. This field is for only reference and not recommended for using as the main function for picking the remote controller.)
| `country` | string | country (location) code such as "cn", "tw", "en", etc.
| `releaseTime` | string | date this remote been added to the database.


##### example
```
AsyncTask<?, ?, ?> task = IRKit.webGetRemoteModelList(typeId, brandId, new IWebAPICallBack() {

	@Override
	public void onPreExecute() {}

	@Override
	public void onPostExecute(Object arrayObj, int error) {

		if (error == ConstValue.BIRNoError) {
			ModelItem[] modelItemArray = (ModelItem[]) arrayObj;
		} else {
			// error handling
		}

	}

	@Override
	public void onProgressUpdate(Integer... progress) {}

});
```

## webGetKeyName
`
AsyncTask<?,?,?> webGetKeyName(
	String typeId, 
	String language, 
	Boolean newData, 
	IWebAPIallBack userIf)
`

##### description
+ get the key(button) list of the specified type

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `language`: language code such as "tw", "cn", "en", etc.
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ `userIf`: callback thats will be invoked when download is completed. The `KeyName[]` will be returned if succeeded. 

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the dowloading.
+ `KeyName ` has the following members:

| member | type | description
| --- | --- | ---
| `type` | string | type id
| `keyId` | string | key id for identofying each key(button)
| `name` | string | localized name of the key

##### example
```
AsyncTask<?, ?, ?> task = IRKit.webGetKeyName(typeId, locationCode, getNew, new IWebAPICallBack() {

	@Override
	public void onPreExecute() {}

	@Override
	public void onPostExecute(Object arrayObj, int error) {
		if (null != callback) {
			if (error == ConstValue.BIRNoError) {
				KeyName[] keyNameArray = (KeyName[]) arrayObj;
			} else {
				// error handling
			}
		}
	}

	@Override
	public void onProgressUpdate(Integer... progress) {}

});
```

## webGetSmartPickerKeysByType
`
AsyncTask<?,?,?> webGetSmartPickerKeysByType(
	String typeId,
	boolean getNew,
	IWebAPICallBack userIf)
`

##### description
+ get the key(button) list of the specified type

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `getNew`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ `userIf`: callback thats will be invoked when download is completed. The `string[]` will be returned if succeeded. 

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the dowloading.

##### example
```
AsyncTask<?, ?, ?> task = IRKit.webGetSmartPickerKeysByType(typeId, getNew, new IWebAPICallBack() {
    @Override
    public void onPreExecute() {}

    @Override
    public void onPostExecute(Object keyList, int result) {
        if (result == ConstValue.BIRNoError) {
            String[] _keyList = (String[]) keyList;
        } else {
            // error handling
        }
    }

    @Override
    public void onProgressUpdate(Integer... integers) {}
});
```

## webVSearch
`
AsyncTask<?,?,?> webVSearch(
	String voiceCommand,
	String language, 
	IWebAPICallBack userIf)
`

##### description
+ search the remote by giving a search string containing the information such as type name, brand name, and/or key name.

##### input
+ `voiceCommand`: type id which can be retrieved from `webGetTypeList`
+ `language`: language code such as "tw", "cn", "en", etc.
+ `userIf`: callback thats will be invoked when download is completed. The `VoiceSearchResultItem ` will be returned if succeeded. 

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the dowloading.
+ `VoiceSearchResultItem` has the following members:

| member | type | description
| --- | --- | ---
| `typeItem` | `TypeItem` | type item of the matched remote
| `brandItem` | `BrandItemEx` | brand item of the matched remote
| `keyItem` | `KeyItem` | key item of the matched key of the matched remote

where `BrandItemEx` has the following public members:

| member | type | description
| --- | --- | ---
| `typeId` | string | type id
| `brandId` | string | unique id for identifying this brand
| `locationName` | string | localized name of this brand
| `name` | string | English name of this brand

where `KeyItem` has the following public members:

| member | type | description
| --- | --- | ---
| `keyId` | string | key id
| `locationName` | string | localized name of this key
| `name` | string | English name of this key
    
##### example
```
AsyncTask<?, ?, ?> task = IRKit.webVSearch(searchString, locationCode, new IWebAPICallBack() {

	@Override
	public void onPreExecute() {}

	@Override
	public void onPostExecute(Object arrayObj, int error) {
		if (error == ConstValue.BIRNoError) {

			VoiceSearchResultItem result = (VoiceSearchResultItem) arrayObj;
		} else {
			// error handling
		}
	}

	@Override
	public void onProgressUpdate(Integer... progress) {}

});
```

