# BIRIRBlaster (interface)
This interface acts as for bridging the data sending to or coming from the IR Blaster hardware.

For the users that have their own hardware implementations, a class implements `BIRIRBlaster` interface should be provided to the SDK.

The main functions of this interface are:

* Receiving IR data or commands sent from the SDK core engine that need to be pass through to the IR Blaster hardware interface.
* Passing the received data from the IR Blaster hardware to the SDK core engine.

Once the class instance is created, you must call [IRKit.setIRHW](IRKit_initialization#setirhw) to assign it to the SDK.

## sendData 
```java
int sendData(
	byte[] irBlasterData)
```

##### description
invoked whenever the SDK has data to be transmit to the IR Blaster hardware (the MCU). It is the implementor's responsibility to relay these data bytes to the UART port of the IR Blaster.

##### input
* `irBlasterData`: data to be sent to the IR Blaster hardware.

##### output
* `ConstValue.BIROK` if succeeded, or the error code if failed.


## setReceiveDataCallback 
```java
void setReceiveDataCallback(
	BIRReceiveDataCallback callback)
```

##### description
This is used for sending back data come from the IR Blaster to the SDK. It's the implementor's responsibility to keep this passing callback, and call `BIRReceiveDataCallback::onDataReceived(byte[])` to pass the incoming data from IR Blaster to the SDK.

##### input
* `callback`: the callback passed from the SDK for the user to send back the data come from the IR Blaster hardware.

##### output
* n/a

## isConnection 
```java
int isConnection()
```

##### description
to report the IR Blaster hardware connection status to the SDK.

##### input
* n/a

##### output
* `ConstValue.BIROK` if the connection is established, or the error code if failed.


### Sample Implementation
```java
public class MyIrBlaster implements BIRIRBlaster {
	
	private BIRReceiveDataCallback mReceiveDataCallback;
	
	@Override
	public int isConnection() {
		return ConstValue.BIROK;
	}

	@Override
	public int sendData(byte[] irBlasterData) {
		// handler for sending the data to the hardware
		return ConstValue.BIROK;
	}
	
	@Override
	public void setReceiveDataCallback(BIRReceiveDataCallback birReceiveDataCallback) {
		// remember this callback for later use
		mReceiveDataCallback = birReceiveDataCallback;
	}
	
	private void onDataArrived(byte[] receivedData) {
		// you may need to check the integrity of the received data.
		// for a valid data package, it must start with 0xFF, 0x61 
		// as prefix, and 0xFF as postfix.
		if (null != mReceiveDataCallback) {
			mReceiveDataCallback.onDataReceived(receivedData);
		}
	}
}
```
