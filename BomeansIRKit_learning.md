
# IR Learning

## createIRReader
```objective-c
-(id<BIRReader>) createIRReader : (BOOL)newData
``` 

##### description
+ create an IR reader instance which implements [BIRReader](BIRReader_iOS) interface.

##### input
+ `newData`: YES to pull the data from cloud, NO to read the previous downloaded data (cached data) first if any. After v.20170628, the updated cloud data will still be pulled down even the newData is set to NO if there are updated record in cloud DB.

##### output
+ [BIRReader](BIRReader_iOS) is returned if succeeded, nil if failed.




