```csharp
[Flags]
public enum BarcodeType
```

Values can be piped together to specify more than one type of barcode:
```csharp
<ZBarCamera ScanFor="BarcodeType.UPC_A | BarcodeType.ISBN_13" />
```

## Values

| name | value | description |
| --- | --- | --- |
| ALL | `0x7FFF` | Specifies all BarcodeType flags |
| EAN_2 | `0x1` | Specifies EAN-2 barcodes |
| EAN_5 | `0x2` | Specifies EAN-5 barcodes |
| EAN_8 | `0x4` | Specifies EAN-8 barcodes |
| EAN_13 | `0x8` | Specifies EAN-13 barcodes |
| UPC_E | `0x10` | Specifies UPC-E barcodes |
| UPC_A | `0x20` | Specifies UPC-A barcodes |
| ISBN_10 | `0x40` | Specifies ISBN-10 barcodes |
| ISBN_13 | `0x80` | Specifies ISBN-13 barcodes |
| I25 | `0x100` | Specifies I25 barcodes |
| DATABAR | `0x200` | Specifies GS1 DataBar barcodes |
| DATABAR_EXPANDED | `0x400` | Specifies GS1 Expanded DataBar barcodes |
| QR_CODE | `0x800` | Specifies QR Code barcodes |
| CODE_39 | `0x1000` | Specifies Code 39 barcodes |
| CODE_93 | `0x2000` | Specifies Code 93 barcodes |
| CODE_128 | `0x4000` | Specifies Code 128 barcodes |

