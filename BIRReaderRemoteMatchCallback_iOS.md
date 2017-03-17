
# BIRReaderRemoteMatchCallback (protocol)

## onFormatMatchSucceeded
```objective-c
-(void) onFormatMatchSucceeded: (NSArray*) formatMatchResultList
```

##### description
+ Invoked if the learned IR data matches one of the known IR format.

##### input
+ `formatMatchResultList`: matched IR format array

##### output
+ n/a

##### remark
+ This function is mostly for debugging purpose.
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


## onRemoteMatchSucceeded
```objective-c
-(void) onRemoteMatchSucceeded : (NSArray*) remoteMatchResult
```

##### description
+ The matched remote controller(s) of the loaded learning data.

##### input
+ `remoteMatchResultList`: `RemoteMatchResult` list which is the list of matched remotes.

##### output
+ n/a

##### remark
+ the matched remote controller list is the result of accumulated matching data since the last call of reset().
+ `RemoteMatchResult` has the following public members:

| member | type | description
| --- | --- | ---
| typeID | String | type id of the remote
| brandID | String | brand id of the remote
| modelID | String | remote id of the remote


## onRemoteMatchFailed
```objective-c
void onRemoteMatchFailed(
	CloudMatchErrorCode errorCode)
```

##### description
+ If failed to find the matched remote in the cloud database.

##### input
+ `errorCode`: predefined error code that describes the reason why the match failed.

##### output
+ n/a

		