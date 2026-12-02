# Ultrasound imaging parameters

## US imaging parameters

An ultrasound imaging parameters element inside of a device tag is detected and loaded for specific devices. 

## Supported devices

Current devices include 
 - [DeviceSonixVideo](devices/DeviceSonixVideo.md)
 - [DeviceInterson](devices/DeviceInterson.md) devices.

## Device configuration settings

Each parameter is specified by a `<Parameter Name="..." Value="..." />` child element.

- **Device**:
    - **UsImagingParameters**: Imaging parameters container (Required)
        - **Contrast**: Is the contrast of B-mode ultrasound that is used to create the LUT. (Optional, default: `256`)
        - **DepthMm**: Depth `[mm]` of B-mode ultrasound. If not specified then the current setting is used. (Optional)
        - **DynRangeDb**: DynRange `[dB]` of B-mode ultrasound. If not specified the current value is kept. (Optional)
        - **FrequencyMhz**: Ultrasound transmitter frequency `[MHz]` If not specified then the current setting is used. (Optional)
        - **GainPercent** `[%]` of B-mode ultrasound; valid range: 0-100. If not specified then the current setting is used. (Optional)
        - **TimeGainCompensation**: `[dB]` Time gain compensation `[N int values]` If not specified then the current setting is used. (Optional)
        - **Intensity**: Is the intensity of B-mode ultrasound that is used to create the LUT. (Optional, default: `128`)
        - **SectorPercent** `[%]` of B-mode ultrasound; valid range: 0-100. If not specified the current value is kept. (Optional)
        - **ZoomFactor** Zoom `[%]` of B-mode ultrasound; valid range: 0-100. If not specified then the current setting is used. (Optional)
        - **SoundVelocity**: The speed of sound `[m/s]`.  The minimum and maximum allowed value is specified on the Ultrasound computer, in the Exam software directory in the `imaging.set.xml` file (the parameter is `soundvelocity`). If an out of range value is specified in the configuration file then the Ultrasound system will ignore it. If the attribute is not specified then the current setting is kept. (Optional)
        - **Voltage** (Optional)