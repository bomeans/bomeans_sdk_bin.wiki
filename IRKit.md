
#Initialization

##setup
```
void setup(
	String apiKey,
	Context context)
```

#####description
+ Initialize the SDK

#####input
+ ```apiKey```: api key applied from Bomeans Design
+ ```context```: application context

#####output
+ n/a

#####remark
+ Must be called first for the SDK to work properly


##setUseChineseServer
```
void setUseChineseServer(
	Boolean cn)
```

#####description
+ Switch to China server

#####input
+ ```cn```: true to switch to China server, false to switch to international server

#####output
+ n/a

#####remark
+ If not called, the default server is the international one.

##setIRHW
```
void setIRHW(
	BIRIRBlaster yourHW)
```

#####description
+ Assign a user-defined class instance which processing all the in/out traffic between the SDK and the underlying IR blaster hardware.

#####input
+ ```yourHW```: user-defined class instance which implements the BIRIRBlaster interface

#####output
+ n/a

#####remark
+ If not called, the default IR data will be routed to the WiFi interface in the form of Bomeans-defined package and protocol. All users with customized hardware should provide this instance to the SDK.

#Getting IR Database Information

##webGetTypeList
```
AsyncTask<?,?,?> webGetTypeList(
	String language, 
	boolean newData, 
	IWebAPICallBack userIf)
``` 

#####description
+ get the supported appliance category (type) list.

#####input
+ ```language```: language(location) code such as "cn", "tw", "en", etc.
+ ```newData```: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any.
+ ```userIf```: callback thats will be invoked when download is completed. The ```TypeItem[]``` will be returned if succeeded.

#####output
+ AsyncTask if succeeded, or null if failed. 

#####remark
+ The returned AsyncTask can be used to cancel the dowloading.

#####example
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

##webGetBrandList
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

#####description
+ get the supported brand list.

#####input
+ ```typeId```: type id which can be retrieved from ```webGetTypeList```
+ ```start```: start index of the brand list
+ ```number```: number of brand entries to be returned
+ ```language```: language code such as "cn", "tw", etc.
+ ```brandName```: brand name keyword to filter the returned list. Can be null to get the whole list. 
+ ```newData```: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any.
+ ```userIf```: callback thats will be invoked when download is completed. The ```TypeItem[]``` will be returned if succeeded. 

#####output
+ n/a

#####remark
+ The returned AsyncTask can be used to cancel the dowloading.
+ 
#####example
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

##webGetTopBrandList
`
AsyncTask<?,?,?> webGetTopBrandList(
	String typeId, 
	int start, 
	int number, 
	String language,  
	boolean newData, 
	IWebAPICallBack userIf)
`

#####description
+ get the brand list sorted by the popularity ranking.

#####input
+ ```typeId```: type id which can be retrieved from ```webGetTypeList```
+ ```start```: start index of the brand list
+ ```number```: number of brand entries to be returned
+ `language`: language code such as "cn", "tw", etc.
+ ```newData```: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any.
+ ```userIf```: callback thats will be invoked when download is completed. The ```TypeItem[]``` will be returned if succeeded. 

#####output
+ n/a

#####remark
+ The returned AsyncTask can be used to cancel the dowloading.
+ 
#####example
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


