# RF data processor (RfProcessor)

This is a command-line tool for converting RF data to displayable brightness images (with or without scan conversion).
Conversion parameters are read from the device set configuration file.

See detailed description of conversion parameters on the [RF processing algorithm](../algorithms/AlgorithmRfProcessing.md) page.

## Examples

    RfProcessor --config-file=PlusConfiguration_ImageProcessingAlgoTest.xml --rf-file=UltrasonixCurvilinearRfData.mha --output-img-file=outputUltrasonixCurvilinearBrightnessData.mha

## Command-line parameters reference

```{literalinclude} help/RfProcessorHelp.txt
:language: none
```
