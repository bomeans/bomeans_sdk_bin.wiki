
# BIRReaderFormatMatchCallback (protocol)

## onFormatMatchSucceeded
```objective-c
-(void) onFormatMatchSucceeded : (BIRReaderMatchResult*) formatMatchResult
```

##### description
+ Invoked if the learned IR data matches one of the known IR format.

##### input
+ `formatMatchResult`: matched IR format

##### output
+ n/a

##### remark
+ This funciton is mostly for debugging purpose.
+ `BIRReaderMatchResult` has the following public members:

| member | type | description
| --- | --- | ---
| formatId | NSString* | IR format id
| customCode | int64_t | custom code
| keyCode | int64_t | key code


## onFormatMatchFailed
```objective-c
-(void) onFormatMatchFailed : (int) errorCode
```

##### description
+ Invoked if there is no match for the learned result.

##### input
+ `errorCode`: predefined error code that describes the reason why the match failed.

##### output
+ n/a

##### remark
+ This function is mostly for debugging purpose.

## onLearningDataReceived
```objective-c
-(void) onLearningDataReceived : (NSData*) learningData
```

##### description
+ Invoked when the learning data is received.

##### input
+ `learningData`: the learned IR signal data. This data can be stored and re-transmit by calling `sendLearningData`


##### output
+ n/a



## onLearningDataFailed
```objective-c
-(void) onLearningDataFailed : (int) errorCode
```

##### description
+ Invoked when the learning data is not received or is incorrect.

##### input
+ `errorCode`: predefined error code that describes the reason why the match failed.

##### output
+ n/a
