## [[Introduction|Home]]

## Android - IRKit APIs
### [[Initialization|IRKit_initialization]]
* [setup](IRKit_initialization#setup)
* [setUseChineseServer](IRKit_initialization#setusechineseserver)
* [setIRHW](IRKit_initialization#setirhw)
* interface
  * [BIRIRBlaster](BIRIRBlaster)

### [[Basic Information|IRKit_info]]
* [webGetTypeList](IRKit_info#webgettypelist)
* [webGetBrandList](IRKit_info#webgetbrandlist)
* [webGetTopBrandList](IRKit_info#webgettopbrandlist)
* [webGetRemoteModelList](IRKit_info#webgetremotemodellist)
* [webGetKeyName](IRKit_info#webgetkeyname)
* [webGetSmartPickerKeysByType](IRKit_info#webgetsmartpickerkeysbytype)
* [webVSearch](IRKit_info#webvsearch)

### [[Create Remote|IRKit_create]]
* [createRemote](IRKit_create#createremote)
* [createBigCombineRemote](IRKit_create#createbigcombineremote)
* [createSmartPicker](IRKit_create#createsmartpicker)
* [createSmartPicker (customized keys)](IRKit_create#createsmartpicker-with-customized-key-sequence)
* [createACcSmartPicker](IRKit_create#createacsmartpicker)
* interface
  * [BIRRemote](BIRRemote)
  * [BIRTVPicker](BIRTVPicker)
  * [BIRACPicker](BIRACPicker)

### [[IR Learning|IRKit_learning]]
* [createIRReader](IRKit_learning#createirreader)
* interface
  * [BIRReader](BIRReader)
  * [BIRReaderFormatMatchCallback](BIRReaderFormatMatchCallback)
  * [BIRReaderRemoteMatchCallback](BIRReaderRemoteMatchCallback)

## iOS - BomeansIRKit APIs
### [[Initialization|BomeansIRKit_initialization]]
* [setup](BomeansIRKit_initialization#initwithkey)
* [setUseChineseServer](BomeansIRKit_initialization#setusechineseserver)
* [setIRHW](BomeansIRKit_initialization#setirhw)
* protocol
  * [BIRIRBlaster](BIRIRBlaster_iOS)

### [[Basic Information|BomeansIRKit_info]]
* [webGetTypeList](BomeansIRKit_info#webgettypelist)
* [webGetBrandList](BomeansIRKit_info#webgetbrandlist)
* [webGetTopBrandList](BomeansIRKit_info#webgettopbrandlist)
* [webGetRemoteModelList](BomeansIRKit_info#webgetremotemodellist)
* [webGetKeyName](BomeansIRKit_info#webgetkeyname)
* [webGetSmartPickerKeyList](BomeansIRKit_info#webgetsmartpickerkeylist)
* [webVSearch](BomeansIRKit_info#webvsearch)

### [[Create Remote|BomeansIRKit_create]]
* [createRemoteType](BomeansIRKit_create#createremotetype)
* [createBigCombineRemote](BomeansIRKit_create#createbigcombineremote)
* [createSmartPicker](BomeansIRKit_create#createsmartpicker)
* [createSmartPicker (customized keys)](BomeansIRKit_create#createsmartpicker-with-customized-key-sequence)
* protocol
  * [BIRRemote](BIRRemote_iOS)
  * [BIRTVPicker](BIRTVPicker_iOS)

### [[IR Learning|BomeansIRKit_learning]]
* [createIRReader](BomeansIRKit_learning#createirreader)
* protocol
  * [BIRReader](BIRReader_iOS)
  * [BIRReaderFormatMatchCallback](BIRReaderFormatMatchCallback_iOS)
  * [BIRReaderRemoteMatchCallback](BIRReaderRemoteMatchCallback_iOS)
