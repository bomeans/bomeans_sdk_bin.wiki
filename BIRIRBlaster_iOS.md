# BIRIRBlaster (protocol)
This protocol acts as for bridging the data sending to or coming from the IR Blaster hardware.

For the users that have their own hardware implementations, a class implements `BIRIRBlaster` interface should be provided to the SDK.

The main functions of this interface are:

* Receiving IR data or commands sent from the SDK core engine that need to be pass through to the IR Blaster hardware interface.
* Passing the received data from the IR Blaster hardware to the SDK core engine.

Once the class instance is created, you must call [setIRHW](BomeansIRKit_initialization#setirhw) to assign it to the SDK.

## sendData 
```objective-c
-(int) sendData : (NSData*) irBlasterData
```

##### description
invoked whenever the SDK has data to be transmit to the IR Blaster hardware (the MCU). It is the implementor's responsibility to relay these data bytes to the UART port of the IR Blaster.

##### input
* `irBlasterData`: data to be sent to the IR Blaster hardware.

##### output
* `BIROK` if succeeded, or the error code if failed.


## setReceiveDataCallback 
```objective-c
-(void) setReceiveDataCallback: (id<BIRReceiveDataCallback>) callback
```

##### description
This is used for sending back data come from the IR Blaster to the SDK. It's the implementor's responsibility to keep this passing callback, and call `BIRReceiveDataCallback::onDataReceived` to pass the incoming data from IR Blaster to the SDK.

`BIRReceiveDataCallback::onDataReceived` has the following function prototype:
```objective-c
-(void) onDataReceived : (NSData*) receivedDataBytes
```

##### input
* `callback`: the callback function passed from the SDK for the user to send back the data come from the IR Blaster hardware. User should keep this callback in their `BIRIRBlaster` implementation for later use.

##### output
* n/a

## isConnection 
```objective-c
-(int) isConnection
```

##### description
to report the IR Blaster hardware connection status to the SDK.

##### input
* n/a

##### output
* `BIROK` if the connection is established, or the error code if failed.


### Sample Implementation
```objective-c
// file: myHW.h
#import <Foundation/Foundation.h>
#import "IR/BIRIRBlaster.h"

@interface YouHW : NSObject<BIRIRBlaster> 
@end
```

```objective-c
// file : YouHW.m
#import "YouHW.h"
#import "IR/BomeansConst.h"
@implementation YouHW


-(int) sendData : (NSData*) irBlasterData
{
	NSInteger size = irBlasterData.length;
	const uint8_t *bytes=(const uint8_t*)irBlasterData.bytes;
	
	// send the data to the IR Blaster hardware
	for( NSInteger index = 0 ; index < size ; ++index)
	{
		printf("index = %d value = %xH\n", index, bytes[index]); 
	}

	// return BIROK if succeeded, or other error code if failed.
	// error code can be one of those listed in BomeansConst.h
	// or any user-defined code larger than BIR_CustomerErrorBegin(0x40000000)
	return BIROK;
}

-(int) isConnection{
	// returns BIROK if IR Blaster hardware is connected, or 
	// error code if not.
	return BIROK;
} 

-(void) setReceiveDataCallback: (id<BIRReceiveDataCallback>) callback
{
	
}

@end
```
