[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / plugins/qrcode-reader/misc/scanner

# plugins/qrcode-reader/misc/scanner

## Functions

### keepScanning()

> **keepScanning**(`videoElement`, `__namedParameters`): `Promise`\<`void`\>

Defined in: [src/plugins/qrcode-reader/misc/scanner.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-reader/misc/scanner.ts#L38)

Continuously extracts frames from camera stream and tries to read
potentially pictured QR codes.

#### Parameters

##### videoElement

`HTMLVideoElement`

##### \_\_namedParameters

###### detectHandler

`ScanHandler`

###### formats

`BarcodeFormat`[]

###### locateHandler

`ScanHandler`

###### minDelay

`number`

#### Returns

`Promise`\<`void`\>

***

### processFile()

> **processFile**(`file`, `formats`): `Promise`\<`DetectedBarcode`[]\>

Defined in: [src/plugins/qrcode-reader/misc/scanner.ts:161](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-reader/misc/scanner.ts#L161)

#### Parameters

##### file

`File`

##### formats

`BarcodeFormat`[] = `...`

#### Returns

`Promise`\<`DetectedBarcode`[]\>

***

### processUrl()

> **processUrl**(`url`, `formats`): `Promise`\<`DetectedBarcode`[]\>

Defined in: [src/plugins/qrcode-reader/misc/scanner.ts:175](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-reader/misc/scanner.ts#L175)

#### Parameters

##### url

`string`

##### formats

`BarcodeFormat`[] = `...`

#### Returns

`Promise`\<`DetectedBarcode`[]\>

***

### setScanningFormats()

> **setScanningFormats**(`formats`): `void`

Defined in: [src/plugins/qrcode-reader/misc/scanner.ts:28](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-reader/misc/scanner.ts#L28)

Update the set of targeted barcode formats. In particular, this function
can be called during scanning and the camera stream doesn't have to be 
interrupted.

#### Parameters

##### formats

`BarcodeFormat`[]

#### Returns

`void`
