# API Reference

This page provides an overview of the main PlusLib APIs and classes.

## Core Classes

### Configuration Management

#### vtkPlusConfig

Global configuration management for Plus applications.

**Key Methods:**
```cpp
static vtkPlusConfig* GetInstance();
PlusStatus LoadApplicationConfiguration();
PlusStatus SaveApplicationConfigurationToFile();
```

**Usage:**
```cpp
vtkPlusConfig* config = vtkPlusConfig::GetInstance();
config->LoadApplicationConfiguration();
```

#### PlusXmlUtils

XML reading and writing utilities.

**Key Macros:**
- `XML_FIND_DEVICE_ELEMENT_REQUIRED_FOR_READING()`
- `XML_READ_STRING_ATTRIBUTE_REQUIRED()`
- `XML_READ_SCALAR_ATTRIBUTE_OPTIONAL()`
- `XML_READ_BOOL_ATTRIBUTE_OPTIONAL()`

## Data Collection

### vtkPlusDataCollector

Main class for managing devices and data acquisition.

**Key Methods:**
```cpp
PlusStatus ReadConfiguration(vtkXMLDataElement* config);
PlusStatus Connect();
PlusStatus Start();
PlusStatus Stop();
PlusStatus Disconnect();
PlusStatus GetDevice(vtkPlusDevice*& device, const std::string& deviceId);
```

**Example:**
```cpp
vtkSmartPointer<vtkPlusDataCollector> collector = 
  vtkSmartPointer<vtkPlusDataCollector>::New();
collector->ReadConfiguration(configElement);
collector->Connect();
collector->Start();

// Get device
vtkPlusDevice* device = NULL;
collector->GetDevice(device, "VideoDevice");
```

### vtkPlusDevice

Base class for all devices.

**Key Methods:**
```cpp
virtual PlusStatus ReadConfiguration(vtkXMLDataElement* config);
virtual PlusStatus Connect();
virtual PlusStatus Disconnect();
virtual PlusStatus StartRecording();
virtual PlusStatus StopRecording();
PlusStatus GetFirstActiveOutputVideoSource(vtkPlusDataSource*& videoSource);
```

### vtkPlusDataSource

Represents a data stream (video, tracking, field data).

**Key Methods:**
```cpp
ItemStatus GetLatestStreamBufferItem(StreamBufferItem* bufferItem);
std::string GetId() const;
```

### vtkPlusBuffer

Circular buffer for storing data items.

**Key Methods:**
```cpp
ItemStatus GetLatestStreamBufferItem(StreamBufferItem* bufferItem);
ItemStatus GetStreamBufferItemFromTime(double time, StreamBufferItem* bufferItem, DataItemTemporalInterpolationType interpolation);
PlusStatus AddItem(const igsioVideoFrame* frame, long frameNumber, const std::array<int, 3>& clipRectangleOrigin, const std::array<int, 3>& clipRectangleSize);
int GetNumberOfItems();
```

## Calibration Algorithms

### vtkPlusProbeCalibrationAlgo

Probe calibration using phantom-based methods.

**Key Methods:**
```cpp
PlusStatus ReadConfiguration(vtkXMLDataElement* config);
PlusStatus Calibrate(vtkIGSIOTrackedFrameList* validationTrackedFrameList, vtkIGSIOTrackedFrameList* calibrationTrackedFrameList, vtkIGSIOTransformRepository* transformRepository, const std::vector<PlusNWire>& nWires);
void GetImageToProbeTransformMatrix(vtkMatrix4x4* imageToProbeMatrix);
```

**Configuration:**
```xml
<Segmentation
  ClipRectangleOrigin="0 0"
  ClipRectangleSize="640 480" />
<vtkPlusProbeCalibrationAlgo
  ImageCoordinateFrame="Image"
  ProbeCoordinateFrame="Probe"
  PhantomCoordinateFrame="Phantom"
  ReferenceCoordinateFrame="Reference"
  OptimizationMethod="2D" />
```

### vtkPlusPhantomLandmarkRegistrationAlgo

Landmark-based phantom registration.

**Key Methods:**
```cpp
PlusStatus ReadConfiguration(vtkXMLDataElement* config);
vtkPoints* GetRecordedLandmarks_Reference();
PlusStatus LandmarkRegister(vtkIGSIOTransformRepository* aTransformRepository = NULL);
vtkMatrix4x4* GetPhantomToReferenceTransformMatrix();
```

### vtkPlusPhantomLinearObjectRegistrationAlgo

Linear object (e.g., wire) based phantom registration.

**Key Methods:**
```cpp
PlusStatus ReadConfiguration(vtkXMLDataElement* config);
PlusStatus LinearObjectRegister(vtkIGSIOTransformRepository* aTransformRepository = NULL);
```

### vtkPlusTemporalCalibrationAlgo

Temporal calibration between video and tracking streams.

**Key Methods:**
```cpp
PlusStatus ReadConfiguration(vtkXMLDataElement* config);
PlusStatus Update(TEMPORAL_CALIBRATION_ERROR& error);
PlusStatus GetMovingLagSec(double& lag);
```

**Configuration:**
```xml
<vtkPlusTemporalCalibrationAlgo
  MaximumMovingLagSec="0.5" />
```

### vtkPlusPivotCalibrationAlgo

Pivot calibration for tracked stylus tools.

**Key Methods:**
```cpp
PlusStatus ReadConfiguration(vtkXMLDataElement* config);
PlusStatus InsertNextCalibrationPoint(vtkMatrix4x4* matrix);
PlusStatus DoPivotCalibration(vtkIGSIOTransformRepository* aTransformRepository = NULL);
vtkMatrix4x4* GetPivotPointToMarkerTransformMatrix();
```

### vtkPlusSpacingCalibAlgo

Ultrasound image spacing calibration.

**Key Methods:**
```cpp
void SetInputs(vtkIGSIOTrackedFrameList* trackedFrameList, const std::vector<PlusNWire>& nWires);
PlusStatus GetSpacing(double spacing[2]);
```

## Transform Management

### vtkIGSIOTransformRepository

Manages coordinate system transforms.

**Key Methods:**
```cpp
PlusStatus ReadConfiguration(vtkXMLDataElement* config);
PlusStatus GetTransform(const igsioTransformName& name, vtkMatrix4x4* matrix);
PlusStatus SetTransform(const igsioTransformName& name, vtkMatrix4x4* matrix);
PlusStatus IsExistingTransform(const igsioTransformName& name);
```

**Usage:**
```cpp
vtkSmartPointer<vtkIGSIOTransformRepository> repo = 
  vtkSmartPointer<vtkIGSIOTransformRepository>::New();
repo->ReadConfiguration(configElement);

vtkSmartPointer<vtkMatrix4x4> matrix = vtkSmartPointer<vtkMatrix4x4>::New();
repo->GetTransform(igsioTransformName("Probe", "Tracker"), matrix);
```

## Logging

### vtkPlusLogger

Singleton logger for Plus applications.

**Key Methods:**
```cpp
static vtkPlusLogger* Instance();
void SetLogLevel(int level);
int GetLogLevel();
```

**Log Levels:**
```cpp
vtkPlusLogger::LOG_LEVEL_ERROR    // 1
vtkPlusLogger::LOG_LEVEL_WARNING  // 2
vtkPlusLogger::LOG_LEVEL_INFO     // 3
vtkPlusLogger::LOG_LEVEL_DEBUG    // 4
vtkPlusLogger::LOG_LEVEL_TRACE    // 5
```

**Macros:**
```cpp
LOG_ERROR("Error message");
LOG_WARNING("Warning message");
LOG_INFO("Info message");
LOG_DEBUG("Debug message");
LOG_TRACE("Trace message");
```

## Image Processing

### igsioVideoFrame

Utilities for video frame I/O and manipulation.

**Key Methods:**
```cpp
static igsioStatus ReadImageFromFile(igsioVideoFrame& frame, const char* fileName);
```

## Common Patterns

### Reading Configuration

```cpp
PlusStatus MyClass::ReadConfiguration(vtkXMLDataElement* rootConfigElement)
{
  XML_FIND_DEVICE_ELEMENT_REQUIRED_FOR_READING(deviceConfig, rootConfigElement);
  
  XML_READ_STRING_ATTRIBUTE_REQUIRED(MyParameter, deviceConfig);
  XML_READ_SCALAR_ATTRIBUTE_OPTIONAL(int, OptionalParam, deviceConfig);
  
  return PLUS_SUCCESS;
}
```

### Device Initialization Pattern

```cpp
// Create and configure device
vtkSmartPointer<vtkPlusMyDevice> device = 
  vtkSmartPointer<vtkPlusMyDevice>::New();
device->ReadConfiguration(configElement);

// Connect and start recording
device->Connect();
device->StartRecording();

// Use device...

// Cleanup
device->StopRecording();
device->Disconnect();
```

### Error Handling Pattern

```cpp
PlusStatus MyFunction()
{
  if (CheckCondition() != PLUS_SUCCESS)
  {
    LOG_ERROR("Condition check failed");
    return PLUS_FAIL;
  }
  
  if (!DoSomething())
  {
    LOG_ERROR("DoSomething failed");
    return PLUS_FAIL;
  }
  
  return PLUS_SUCCESS;
}
```

## Full API Documentation

For complete API documentation with all classes and methods, [generate the Doxygen documentation](https://github.com/PlusToolkit/PlusBuild/blob/master/Docs/BuildInstructionsWindows.md#generating-documentation).

## Module-Specific Documentation

- **PlusCommon**: Core utilities and base classes
- **PlusDataCollection**: Device interfaces and data acquisition
- **PlusCalibration**: Calibration algorithms
- **PlusImageProcessing**: Image processing utilities
- **PlusOpenIGTLink**: OpenIGTLink communication
- **PlusVolumeReconstruction**: Volume reconstruction
- **PlusRendering**: Visualization components
- **PlusWidgets**: Qt-based UI components
