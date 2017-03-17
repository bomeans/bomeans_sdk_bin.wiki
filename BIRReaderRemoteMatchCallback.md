
# BIRReaderRemoteMatchCallback (interface)

## onFormatMatchSucceeded
```java
void onFormatMatchSucceeded(
	List<ReaderMatchResult> formatMatchResultList)
```

##### description
+ Invoked if the learned IR data matches one of the known IR format.

##### input
+ `formatMatchResultList`: list of the matched IR formats

##### output
+ n/a

##### remark
+ This function is mostly for debugging purpose.
+ `ReaderMatchResult` has the following public members:

| member | type | description
| --- | --- | ---
| formatId | String | IR format id
| customCode | long | custom code
| keyCode | long | key code



## onFormatMatchFailed
```java
void onFormatMatchFailed(
	FormatParsingErrorCode errorCode)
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
```java
void onRemoteMatchSucceeded(
	List<RemoteMatchResult> remoteMatchResultList)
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
```java
void onRemoteMatchFailed(
	CloudMatchErrorCode errorCode)
```

##### description
+ If failed to find the matched remote in the cloud database.

##### input
+ `errorCode`: predefined error code that describes the reason why the match failed.

##### output
+ n/a

		