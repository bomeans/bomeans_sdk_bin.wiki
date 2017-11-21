
# Create Remote Controller

## createRemote
```java
AsyncTask<?,?,?> createRemote(
	String typeId,
	String brandId,
	String modelId, 
	boolean newData, 
	IRemoteCreateCallBack userIf)
``` 

##### description
+ create a remote controller.

##### input
+ `typeId`: type id which can be retrieved from webGetTypeList
+ `brandId`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `modelId`: model id, or the remote id, which can be retrieved from `webGetModelList`. If null is passing, a universal remote controller will be created. (see note)
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ `userIf`: callback thats will be invoked when download is completed. The `BIRRemote` will be returned if succeeded.

##### note

+ A universal remote controller is a pseudo remote which is the combination of several popular remotes of a specific brand. To compare with a general single remote controller, several IR signals which corresponding to the underlying remotes are sent back to back when a button of the universal remote is activated.

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the downloading.
+ The created remote implements [BIRRemote](https://github.com/bomeans/bomeans_sdk_bin/wiki/BIRRemote) interface.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| V | V (Simplified-keys) | V | V (Simplified-keys)

##### example
```java
AsyncTask<?, ?, ?> task = IRKit.createRemote(
	typeId, 
	brandId, 
	remoteId, 
	getNew, 
	new IRemoteCreateCallBack() {

	@Override
	public void onCreateResult(Object remote, int result) {
		if (result == ConstValue.BIRNoError) {
			BIRRemote birRemote = (BIRRemote) remote;
		} else {
			// error handling
		}
	}

	@Override
	public void onPreCreate() {}

	@Override
	public void onProgressUpdate(Integer... progress) {}

});
```

## createBigCombineRemote
```java
AsyncTask<?,?,?> createBigCombineRemote(
	String typeId,
	String brandId, 
	boolean newData, 
	IRemoteCreateCallBack userIf)
``` 

##### description
+ create a universal remote controller with all keys contained in the underlying remotes are exposed for controlling.

##### input
+ `typeId`: type id which can be retrieved from webGetTypeList
+ `brandId`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ `userIf`: callback thats will be invoked when download is completed. The `BIRRemote` will be returned if succeeded.

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the downloading.
+ The created remote implements [BIRRemote](https://github.com/bomeans/bomeans_sdk_bin/wiki/BIRRemote) interface.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | V |  | 

##### example
```java
AsyncTask<?, ?, ?> task = IRKit.createBigCombineRemote(
	typeId, 
	brandId, 
	getNew, 
	new IRemoteCreateCallBack() {

	@Override
	public void onCreateResult(Object remote, int result) {
		if (result == ConstValue.BIRNoError) {
			BIRRemote birRemote = (BIRRemote) remote;
		} else {
			// error handling
		}
	}

	@Override
	public void onPreCreate() {}

	@Override
	public void onProgressUpdate(Integer... progress) {}

});
```

## createSmartPicker
```java
AsyncTask<?,?,?> createSmartPicker(
	String typeId,
	String brandId,
	boolean newData, 
	IRemoteCreateCallBack userIf)
``` 

##### description
+ create a smart picker instance for manipulating the interactive remote picking process.

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `brandId`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ `userIf`: callback thats will be invoked when download is completed. The `BIRTVPicker` will be returned if succeeded.

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the downloading.
+ The created remote implements [BIRTVPicker](https://github.com/bomeans/bomeans_sdk_bin/wiki/BIRTVPicker) interface.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| V | |  | 

##### example
```java
AsyncTask<?, ?, ?> task = IRKit.createSmartPicker(
	typeId, 
	brandId, 
	getNew, 
	new IRemoteCreateCallBack() {

	@Override
	public void onCreateResult(Object remote, int result) {
		if (result == ConstValue.BIRNoError) {
			BIRTVPicker tvSmartPicker = (BIRTVPicker) remote;
		} else {
			// error handling
		}
	}

	@Override
	public void onPreCreate() {}

	@Override
	public void onProgressUpdate(Integer... progress) {}

});
```

## createSmartPicker (with customized key sequence)
```java
AsyncTask<?,?,?> createSmartPicker(
	String typeId,
	String brandId,
        String[] keyIdSequence,
	boolean newData, 
	IRemoteCreateCallBack userIf)
``` 

##### description
+ create a smart picker instance with customized key sequence for manipulating the interactive remote picking process.

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `brandId`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `keyIdSequence`: key id array which represents the key appearing sequence in the remote picking process.
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any. After v.20170623, the updated cloud data will still be pulled down even the getNew or newData is set to false if there are updated record in cloud DB.
+ `userIf`: callback thats will be invoked when download is completed. The `BIRTVPicker` will be returned if succeeded.

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the downloading.
+ The created remote implements [BIRTVPicker](https://github.com/bomeans/bomeans_sdk_bin/wiki/BIRTVPicker) interface.
+ The operation process of the created smart picker is the same as those created with default key sequence.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| V | |  | 

## createAcSmartPicker
```java
AsyncTask<?,?,?> createAcSmartPicker(
	String typeId,
	String brandId,
	boolean newData, 
	IRemoteACCreateCallBack userCallback)
``` 

##### description
+ create a AC-type smart picker instance for manipulating the interactive remote picking process.

##### input
+ `typeId`: type id which can be retrieved from `webGetTypeList`
+ `brandId`: brand id which can be retrieved from `webGetBrandList` or `webGetTopBrandList`
+ `newData`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any.
+ `userCallback`: callback thats will be invoked when download is completed. The `BIRACPicker` will be returned if succeeded.

##### output
+ AsyncTask if succeeded, or null if failed. 

##### remark
+ The returned AsyncTask can be used to cancel the downloading.
+ The created remote implements [BIRACPicker](https://github.com/bomeans/bomeans_sdk_bin/wiki/BIRACPicker) interface.

##### availability
| <sub>TV-like</sub> | <sub>TV-like Universal</sub> | <sub>AC</sub> | <sub>AC Universal</sub>
|:---:|:---:|:---:|:---:
| | | V | 

##### example
```java
private BIRACPicker mAcPicker;

AsyncTask<?, ?, ?> task = IRKit.createAcSmartPicker(
	typeId, 
	brandId, 
	getNew, 
	new IRemoteACCreateCallBack() {

	@Override
	public void onCreateResult(BIRACPicker acPicker) {
		mAcPicker = acPicker;
	}

	@Override
	public void onError(int errorCode) {
		// error handling
	}
});
```

