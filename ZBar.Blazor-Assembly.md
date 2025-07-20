## ZBar.Blazor.Components namespace

| public type | description |
| --- | --- |
| [component] class [ZBarCamera](./ZBar.Blazor.Components/ZBarCamera.md) | Provides functionality to scan barcode information from the feed of any video devices accessible to the system |
| [component] class [ZBarImage](./ZBar.Blazor.Components/ZBarImage.md) | Provides functionality to scan barcode information from still images |

## ZBar.Blazor.Config namespace

| public type | description |
| --- | --- |
| enum [BarcodeType](./ZBar.Blazor.Config/BarcodeType.md) | The different barcode types supported by the library |
| enum [CameraViewType](./ZBar.Blazor.Config/CameraViewType.md) | Options for viewing the video source of [ZBarCamera](./ZBar.Blazor.Components/ZBarCamera.md) |
| enum [ImageViewType](./ZBar.Blazor.Config/ImageViewType.md) | Options for viewing the image source of [ZBarImage](./ZBar.Blazor.Components/ZBarImage.md) |

## ZBar.Blazor.Dtos namespace

| public type | description |
| --- | --- |
| record [Barcode](./ZBar.Blazor.Dtos/Barcode.md) | Contains barcode information for an individual barcode that was scanned from a provided source |
| record [HardwareDevice](./ZBar.Blazor.Dtos/HardwareDevice.md) | Contains information about a system device that can be used as a scanner source |
| class [ScanResult](./ZBar.Blazor.Dtos/ScanResult.md) | Contains information about all barcodes that were scanned from a provided source |