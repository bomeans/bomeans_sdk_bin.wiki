# BIRReader (interface)
## startLearningAndGetData
```java
void startLearningAndGetData(
	PREFER_REMOTE_TYPE preferRemoteType, 
	BIRReaderFormatMatchCallback callback)
``` 

##### description
+ Start a learning session, and get the result from the callback.

##### input
+ `preferRemoteType `: preferred type for the IR matching (see remark below for more information). If you just need to get the IR learning data and store it for later use, you may not be interested in the IR format match results so just simply passing in `Auto` is good enough.
+ `callback `: [BIRReaderFormatMatchCallback](BIRReaderFormatMatchCallback) callback that returns the learning results.

##### output
+ n/a

##### remark
+ `PREFER_REMOTE_TYPE` has the following values:

| value | description
| --- | ---
| `Auto` | The best matched format is decided by the parsing core.
| `AC` | The best matched format is the AC format if any.<br>If no AC format is matched, TV format will be selected.
| `TV` | The best matched format is the TV format if any.<br>If no TV format is matched, AC format will be selected.


##### example
```java
byte[] mMyIrLearningData;

mIrReader.startLearningAndGetData(
	type, 
	new BIRReader.BIRReaderFormatMatchCallback() {
	
    @Override
    public void onFormatMatchSucceeded(
   			BIRReader.ReaderMatchResult readerMatchResult) {
		// The matched IR formats are returned here. The match format(s)
		// is useful for debugging.
		// If the IR format is not interested, simply keep 
		// the function body empty here. 
		myFormatMatchResultHandler(readerMatchResult);
    }

    @Override
    public void onFormatMatchFailed(
    		BIRReader.FormatParsingErrorCode formatParsingErrorCode) {
       // error handling
    }

    @Override
    public void onLearningDataReceived(byte[] bytes) {
    	// The IR learning raw data is returned here.
       mMyIrLearningData  = bytes;
    }

    @Override
    public void onLearningDataFailed(
    		BIRReader.LearningErrorCode learningErrorCode) {
    	// error handling
    }
});
```

## startLearningAndSearchCloud
```java
void startLearningAndSearchCloud(
	boolean isNewSearch, 
	PREFER_REMOTE_TYPE preferRemoteType, 
	BIRReaderRemoteMatchCallback callback)
``` 

##### description
+ start the learning process, get the matched format and matched remote controller(s) in the passing callback functions.

##### input
+ `isNewSearch`: Set to true if you are starting a new learning. Set to false if you are adding the learning to filter the previous matched result.
+ `preferRemoteType`: AC, TV, or Auto. This affects the decision of the "best match" returned.
+ `callback`: [BIRReaderRemoteMatchCallback](BIRReaderRemoteMatchCallback) callback to receive the matching/searching results.

##### output
+ n/a 

##### example
```java
mIrReader.startLearningAndSearchCloud(
	isNewSearch, 
	type, 
	new BIRReader.BIRReaderRemoteMatchCallback() {
	
    @Override
    public void onRemoteMatchSucceeded(
    	List<BIRReader.RemoteMatchResult> remoteMatchResult) {
    	
    	// the matched remotes are returned here.
    	myRemoteMatchResultHandler(remoteMatchResult);
    }

    @Override
    public void onRemoteMatchFailed(
    	BIRReader.CloudMatchErrorCode cloudMatchErrorCode) {
       // error handling
    }

    @Override
    public void onFormatMatchSucceeded(
    	List<BIRReader.ReaderMatchResult> readerMatchResult) {

       // The matched IR formats are returned here. The match format(s)
		// is useful for debugging.
		// If the IR format is not interested, simply keep 
		// the function body empty here. 
		myFormatMatchResultHandler(readerMatchResult);
    }

    @Override
    public void onFormatMatchFailed(
    	BIRReader.FormatParsingErrorCode formatParsingErrorCode) {
       // error handling
    }
});
```

## reset
```java
void reset()
``` 

##### description
+ Reset the internal learning states if you have previous called `startLearningAndSearchCloud`.

##### input
+ n/a

##### output
+ n/a

##### remark
+ `startLearningAndSearchCloud` supports the so-called <i>accumulated matching</i> for TV-like remotes. <br>when the `startLearningAndSearchCloud` is continuously invoked, the IR learning data previously sent will be kept in the internal memory for filtering the matching remotes. That is, you can have more accurate match result if several IR learning data belong to the same remote controller is passed in `startLearningAndSearchCloud`.<br>Calling `reset` will reset the internal memory to start a new accumulated matching.

## stopLearning
```java
int stopLearning()
``` 

##### description
+ Send the stop learning command to IR Blaster. (Return to normal mode).

##### input
+ n/a

##### output
+ `ConstValue.BIROK` if succeeded, other error code if failed. 
	


## sendLearningData
```java
int sendLearningData(byte[] learningData)
``` 

##### description
+ Send the learned IR data. 

##### input
+ `learningData`: The IR data is the raw data bytes returned from the callback of `startLearningAndGetData`.

##### output
+ `ConstValue.BIROK` if succeeded, other error code if failed. 

	