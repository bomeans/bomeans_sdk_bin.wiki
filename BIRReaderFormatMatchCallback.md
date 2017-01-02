
#BIRReaderFormatMatchCallback (interface)

##onFormatMatchSucceeded
```
void onFormatMatchSucceeded(
	ReaderMatchResult formatMatchResult)
```

#####description
+ Invoked if the learned IR data matches one of the known IR format.

#####input
+ `formatMatchResult`: matched IR format(s)

#####output
+ n/a

#####remark
+ This funciton is mostly for debugging purpose.
+ `ReaderMatchResult` has the following public members:

| member | type | description
| --- | --- | ---
| formatId | String | IR format id
| customCode | long | custom code
| keyCode | long | key code



##onFormatMatchFailed
```
void onFormatMatchFailed(
	FormatParsingErrorCode errorCode)
```

#####description
+ Invoked if there is no match for the learned result.

#####input
+ `errorCode`: predefined error code that describes the reason why the match failed.

#####output
+ n/a

#####remark
+ This funciton is mostly for debugging purpose.



##onLearningDataReceived
```
void onLearningDataReceived(
	byte[] learningData)
```

#####description
+ Invoked when the learning data is received.

#####input
+ `learningData`: the learned IR signal data. This data can be stored and re-transmit by calling `sendLearningData`


#####output
+ n/a



##onLearningDataFailed
```
void onLearningDataFailed(
	LearningErrorCode errorCode)
```

#####description
+ Invoked when the learning data is not received or is incorrect.

#####input
+ `errorCode`: predefined error code that describes the reason why the match failed.

#####output
+ n/a
