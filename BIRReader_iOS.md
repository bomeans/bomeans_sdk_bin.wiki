# BIRReader (protocol)
## startLearningAndGetData
```objective-c
-(void) startLearningAndGetData : (int) preferRemoteType
	withCallBack : (id<BIRReaderFormatMatchCallback>) callback
``` 

##### description
+ Start a learning session, and get the result from the callback.

##### input
+ `preferRemoteType `: preferred type for the IR matching (see remark below for more information). If you just need to get the IR learning data and store it for later use, you may not be interested in the IR format match results so just simply passing in `Auto` is good enough.
+ `callback `: [BIRReaderFormatMatchCallback](BIRReaderFormatMatchCallback_iOS) callback that returns the learning results.

##### output
+ n/a

##### remark
+ `preferRemoteType` has the following values:

| value | description
| --- | ---
| `PREFER_REMOTE_TYPE_AUTO` | The best matched format is decided by the parsing core.
| `PREFER_REMOTE_TYPE_AC` | The best matched format is the AC format if any.<br>If no AC format is matched, TV format will be selected.
| `PREFER_REMOTE_TYPE_TV` | The best matched format is the TV format if any.<br>If no TV format is matched, AC format will be selected.


## startLearningAndSearchCloud
```objective-c
-(void) startLearningAndSearchCloud : (BOOL) isNewSearch
	remoteType : (int) preferRemoteType
	withCallBack : (id<BIRReaderRemoteMatchCallback>) callback
``` 

##### description
+ start the learning process, get the matched format and matched remote controller(s) in the passing callback functions.

##### input
+ `isNewSearch`: Set to YES if you are starting a new learning. Set to NO if you are adding the learning to filter the previous matched result. Set to YES has the same effect as calling `reset` (see below) before processing the match.
+ `preferRemoteType`: AC, TV, or Auto. This affects the decision of the "best match" returned.
+ `callback`: [BIRReaderRemoteMatchCallback](BIRReaderRemoteMatchCallback_iOS) callback to receive the matching/searching results.

##### output
+ n/a 


## reset
```objective-c
-(void) reset
``` 

##### description
+ Reset the internal learning states if you have previous called `startLearningAndSearchCloud` with `isNewSearch` set to false.

##### input
+ n/a

##### output
+ n/a

##### remark
+ `startLearningAndSearchCloud` supports the so-called <i>accumulated matching</i> for TV-like remotes. <br>when the `startLearningAndSearchCloud` is continuously invoked, the IR learning data previously sent will be kept in the internal memory for filtering the matching remotes. That is, you can have more accurate match result if several IR learning data belong to the same remote controller is passed in `startLearningAndSearchCloud`.<br>Calling `reset` will reset the internal memory to start a new accumulated matching.

## stopLearning
```objective-c
-(int) stopLearning
``` 

##### description
+ Send the stop learning command to IR Blaster. (Return to normal mode).

##### input
+ n/a

##### output
+ `BIROK` if succeeded, other error code if failed. 
	
## sendLearningData
```objective-c
-(int) sendLearningData : (NSData*) learningData
``` 

##### description
+ Send the learned IR data. 

##### input
+ `learningData`: The IR data is the raw data bytes returned from the callback of `startLearningAndGetData`.

##### output
+ `BIROK` if succeeded, other error code if failed. 

	