
# IR Learning

## createIRReader
```objective-c
-(id<BIRReader>) createIRReader : (BOOL)newData
``` 

##### description
+ create an IR reader instance which implements [BIRReader](BIRReader_iOS) interface.

##### input
+ `newData`: YES to pull the data from cloud, NO to read the previous downloaded data (cached data) first if any.

##### output
+ [BIRReader](BIRReader_iOS) is returned if succeeded, nil if failed.




