# Enhance US sequence mha file (EnhanceUsTrpSequence)

This is a command-line tool for applying a series of vtk image filter processing steps (specified in the config file) to an mha file of US images.
Filter parameters are read from the ImageProcessingOperations element of the config file.

## Examples

    EnhanceUsTrpSequence.exe --config-file="PlusDeviceSet_Server_Ultrasonix_C5-2_TransverseProcessEnhancer_2Processing.xml" --input-seq-file="SpineUltrasound-Lumbar-C5.mha" --output-seq-file="EnhancedTrps.mha" --verbose=3

## Command-line parameters reference

```{literalinclude} help/EnhanceUsTrpSequenceHelp.txt
:language: none
```
