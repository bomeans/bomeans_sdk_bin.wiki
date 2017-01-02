
#IR Learning

##createIRReader
```
void createIRReader(
	Boolean refresh, 
	BIRReaderCallback callback)
``` 

#####description
+ create an IR reader instance which implements [BIRReader](BIRReader)` interface.

#####input
+ `refresh`: true to pull the data from cloud, false to read the previous downloaded data (cached data) first if any.
+ `callback`: callback thats will be invoked when the IR reader is created. The [BIRReader](BIRReader) will be returned if succeeded.

#####note
+ The `BIRReader` interface contains the main APIs for manipulating the IR learning.

#####output
+ n/a

#####remark
+ The created IR reader implements [BIRReader](BIRReader) interface.

#####example
```
BIRReader myIrReader;

IRKit.createIRReader(getNew, new BIRReaderCallback() {
    @Override
    public void onReaderCreated(BIRReader birReader) {
    	// keep the IR reader for IR learning manipulation
    	myIrReader = irReader;
    }

    @Override
    public void onReaderCreateFailed() {
        // error handling
    }
});
```


