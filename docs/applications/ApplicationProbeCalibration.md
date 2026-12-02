# Ultrasound probe calibration (ProbeCalibration)

Computes transform between the ultrasound image (Image coordinate system) and a tracker marker attached
on the ultrasound probe at a fixed but unknown position (Probe coordinate system).

## Examples
~~~
ProbeCalibration --config-file=PlusDeviceSet_fCal_Sim_SpatialCalibration_2.0.xml --calibration-seq-file=fCal_Test_Calibration_3NWires_fCal2.0.mha
~~~

## Command-line parameters reference

```{literalinclude} help/ProbeCalibrationHelp.txt
:language: none
```
