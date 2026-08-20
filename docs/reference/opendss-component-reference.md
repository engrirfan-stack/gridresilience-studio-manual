# OpenDSS Component Property Reference

GridResilience Studio's component library, property editor, and DSS export are all driven by a single machine-readable OpenDSS property catalog. This page is generated directly from that catalog, so it always matches what the app actually supports — in the same spirit as the OpenDSS manual's own executive command reference.

**49 component classes** are covered below. Use your browser's find (Cmd/Ctrl+F) or the search box above to jump to a class.

## Classes at a glance

| Class | Properties |
|---|---|
| [`AutoTrans`](#autotrans) | 53 |
| [`CNData`](#cndata) | 19 |
| [`CapControl`](#capcontrol) | 24 |
| [`Capacitor`](#capacitor) | 21 |
| [`DynamicExp`](#dynamicexp) | 6 |
| [`ESPVLControl`](#espvlcontrol) | 7 |
| [`EnergyMeter`](#energymeter) | 27 |
| [`ExpControl`](#expcontrol) | 14 |
| [`Fault`](#fault) | 17 |
| [`Fuse`](#fuse) | 11 |
| [`GICLine`](#gicline) | 19 |
| [`GICTransformer`](#gictransformer) | 23 |
| [`GICsource`](#gicsource) | 9 |
| [`GenDispatcher`](#gendispatcher) | 9 |
| [`Generator`](#generator) | 43 |
| [`GrowthShape`](#growthshape) | 7 |
| [`IndMach012`](#indmach012) | 20 |
| [`InvControl`](#invcontrol) | 26 |
| [`Isource`](#isource) | 11 |
| [`Line`](#line) | 35 |
| [`LineCode`](#linecode) | 25 |
| [`LineGeometry`](#linegeometry) | 17 |
| [`LineSpacing`](#linespacing) | 6 |
| [`Load`](#load) | 42 |
| [`LoadShape`](#loadshape) | 21 |
| [`Monitor`](#monitor) | 10 |
| [`PVSystem`](#pvsystem) | 39 |
| [`PriceShape`](#priceshape) | 13 |
| [`Reactor`](#reactor) | 27 |
| [`Recloser`](#recloser) | 25 |
| [`RegControl`](#regcontrol) | 31 |
| [`Relay`](#relay) | 32 |
| [`Sensor`](#sensor) | 16 |
| [`Spectrum`](#spectrum) | 6 |
| [`Storage`](#storage) | 44 |
| [`StorageController`](#storagecontroller) | 35 |
| [`SwtControl`](#swtcontrol) | 11 |
| [`TCC_Curve`](#tcc_curve) | 4 |
| [`TSData`](#tsdata) | 18 |
| [`TShape`](#tshape) | 13 |
| [`Transformer`](#transformer) | 51 |
| [`UPFC`](#upfc) | 20 |
| [`UPFCControl`](#upfccontrol) | 9 |
| [`VCCS`](#vccs) | 13 |
| [`VSConverter`](#vsconverter) | 23 |
| [`Vsource`](#vsource) | 33 |
| [`WireData`](#wiredata) | 11 |
| [`XYCurve`](#xycurve) | 14 |
| [`XfmrCode`](#xfmrcode) | 37 |

## AutoTrans

| Property | Type | Default | Description |
|---|---|---|---|
| `%imag` | float | 0.0 | Percentage-valued native OpenDSS AutoTrans property. |
| `%loadloss` | float | &mdash; | Percentage-valued native OpenDSS AutoTrans property. |
| `%noloadloss` | float | 0 | Percentage-valued native OpenDSS AutoTrans property. |
| `%R` | float | &mdash; | Percent resistance for the selected transformer winding. |
| `%Rs` | array | &mdash; | Ordered percent resistances for transformer windings. |
| `bank` | string | &mdash; | Native OpenDSS AutoTrans property. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus` | string | &mdash; | Bus assignment for the active terminal or winding. |
| `buses` | array | &mdash; | Ordered bus assignments for all terminals or windings. |
| `conn` | string | is | Electrical connection type, such as wye or delta. |
| `conns` | array | &mdash; | Ordered connection types for transformer windings. |
| `emergamps` | string | &mdash; | Emergency current rating in amperes. |
| `emerghkVA` | float | to | Native OpenDSS AutoTrans property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `faultrate` | string | &mdash; | Native OpenDSS AutoTrans property. |
| `flrise` | string | 65 | Native OpenDSS AutoTrans property. |
| `hsrise` | string | 15 | Native OpenDSS AutoTrans property. |
| `kV` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kVA` | float | ed | Apparent-power rating in kilovolt-amperes. |
| `kVAs` | array | &mdash; | Ordered apparent-power ratings for transformer windings. |
| `kVs` | array | &mdash; | Ordered nominal voltage ratings for transformer windings. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `m` | string | &mdash; | Native OpenDSS AutoTrans property. |
| `MaxTap` | string | 1.10 | Maximum per-unit transformer tap. |
| `MinTap` | string | 0.90 | Minimum per-unit transformer tap. |
| `n` | string | &mdash; | Native OpenDSS AutoTrans property. |
| `normamps` | string | &mdash; | Normal continuous-current rating in amperes. |
| `normhkVA` | float | to | Native OpenDSS AutoTrans property. |
| `NumTaps` | int | 32 | Number of tap steps between minimum and maximum tap. |
| `pctperm` | float | &mdash; | Native OpenDSS AutoTrans property. |
| `phases` | int | 3 | Number of electrical phases represented by the element. |
| `ppm_antifloat` | float | 1 | Native OpenDSS AutoTrans property. |
| `repair` | float | &mdash; | Native OpenDSS AutoTrans property. |
| `Rneut` | float | &mdash; | Native OpenDSS AutoTrans property. |
| `sub` | bool | No | Native OpenDSS AutoTrans property. Choices: `Yes`, `No`. |
| `subname` | string | null | Native OpenDSS AutoTrans property. |
| `tap` | string | &mdash; | Per-unit tap setting for the selected winding. |
| `taps` | array | &mdash; | Array-valued native OpenDSS AutoTrans property. |
| `thermal` | float | &mdash; | Native OpenDSS AutoTrans property. |
| `wdg` | array | &mdash; | Selects the transformer winding affected by subsequent properties. |
| `windings` | int | 2 | Number of transformer windings. |
| `X12` | float | &mdash; | Native OpenDSS AutoTrans property. |
| `X13` | float | &mdash; | Native OpenDSS AutoTrans property. |
| `X23` | float | &mdash; | Native OpenDSS AutoTrans property. |
| `XfmrCode` | string | &mdash; | Native OpenDSS AutoTrans property. |
| `Xhl` | float | &mdash; | Transformer high-to-low winding reactance in percent. |
| `Xht` | float | &mdash; | Transformer high-to-tertiary winding reactance in percent. |
| `Xlt` | float | &mdash; | Transformer low-to-tertiary winding reactance in percent. |
| `Xneut` | float | &mdash; | Native OpenDSS AutoTrans property. |
| `XRConst` | bool | NO | Native OpenDSS AutoTrans property. Choices: `Yes`, `No`. |
| `Xscarray` | array | &mdash; | Array-valued native OpenDSS AutoTrans property. |
| `XHX` | float | 2 | Native OpenDSS AutoTrans property. |
| `XXT` | float | 30 | Native OpenDSS AutoTrans property. |

## CNData

| Property | Type | Default | Description |
|---|---|---|---|
| `DiaCable` | string | &mdash; | Native OpenDSS CNData property. |
| `DiaIns` | string | &mdash; | Native OpenDSS CNData property. |
| `diam` | string | &mdash; | Native OpenDSS CNData property. |
| `DiaStrand` | string | &mdash; | Native OpenDSS CNData property. |
| `emergamps` | float | to | Emergency current rating in amperes. |
| `EpsR` | string | 2.3 | Native OpenDSS CNData property. |
| `GMRac` | string | to | Native OpenDSS CNData property. |
| `GmrStrand` | string | to | Native OpenDSS CNData property. |
| `GMRunits` | string | none | Native OpenDSS CNData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |
| `InsLayer` | string | &mdash; | Native OpenDSS CNData property. |
| `k` | int | 2 | Native OpenDSS CNData property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `normamps` | float | to | Normal continuous-current rating in amperes. |
| `Rac` | float | to | Native OpenDSS CNData property. |
| `radius` | string | to | Native OpenDSS CNData property. |
| `radunits` | string | none | Native OpenDSS CNData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |
| `Rdc` | float | to | Native OpenDSS CNData property. |
| `Rstrand` | float | &mdash; | Native OpenDSS CNData property. |
| `Runits` | float | none | Native OpenDSS CNData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |

## CapControl

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `capacitor` | string | &mdash; | Native OpenDSS CapControl property. |
| `CTPhase` | int | 1 | Native OpenDSS CapControl property. Choices: `AVG`, `MAX`, `MIN`. |
| `CTratio` | float | &mdash; | Native OpenDSS CapControl property. |
| `DeadTime` | float | 300 | Native OpenDSS CapControl property. |
| `Delay` | float | 15 | Control operating delay in seconds. |
| `DelayOFF` | float | 15 | Native OpenDSS CapControl property. |
| `element` | string | &mdash; | Full OpenDSS name of the monitored or controlled element. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `EventLog` | string | YES | Native OpenDSS CapControl property. Choices: `Yes/True`, `No/False`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `OFFsetting` | float | &mdash; | Native OpenDSS CapControl property. |
| `ONsetting` | float | &mdash; | Native OpenDSS CapControl property. |
| `pctMinkvar` | float | &mdash; | Native OpenDSS CapControl property. |
| `PTPhase` | float | 1 | Native OpenDSS CapControl property. Choices: `AVG`, `MAX`, `MIN`. |
| `PTratio` | float | 60 | Potential-transformer ratio used by the regulator control. |
| `terminal` | int | 1 | Terminal number on the monitored or controlled element. |
| `type` | float | &mdash; | Native OpenDSS CapControl property. Choices: `Current`, `voltage`, `kvar`, `PF`, `time`. |
| `UserData` | string | &mdash; | Native OpenDSS CapControl property. |
| `UserModel` | string | model | Native OpenDSS CapControl property. |
| `VBus` | string | bus | Native OpenDSS CapControl property. |
| `Vmax` | float | 126 | Native OpenDSS CapControl property. |
| `Vmin` | float | 115 | Native OpenDSS CapControl property. |
| `VoltOverride` | bool | No | Native OpenDSS CapControl property. Choices: `Yes`, `No`. |

## Capacitor

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | to | First terminal bus, optionally including explicit node numbers. |
| `bus2` | string | to | Second terminal bus, optionally including explicit node numbers. |
| `cmatrix` | array | &mdash; | Lower-triangle nodal-capacitance matrix. |
| `conn` | string | wye | Electrical connection type, such as wye or delta. Choices: `wye`, `delta`, `LN`, `LL`. |
| `cuf` | array | &mdash; | Array-valued native OpenDSS Capacitor property. |
| `emergamps` | string | &mdash; | Emergency current rating in amperes. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `faultrate` | string | &mdash; | Native OpenDSS Capacitor property. |
| `Harm` | array | zero | Array-valued native OpenDSS Capacitor property. |
| `kv` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kvar` | array | &mdash; | Reactive-power setting in kilovars. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `normamps` | string | &mdash; | Normal continuous-current rating in amperes. |
| `Numsteps` | array | &mdash; | Array-valued native OpenDSS Capacitor property. |
| `pctperm` | float | &mdash; | Native OpenDSS Capacitor property. |
| `phases` | int | &mdash; | Number of electrical phases represented by the element. |
| `R` | array | 0.0 | Array-valued native OpenDSS Capacitor property. |
| `repair` | float | &mdash; | Native OpenDSS Capacitor property. |
| `states` | array | to | Array-valued native OpenDSS Capacitor property. Choices: `1`, `0`. |
| `XL` | array | 0.0 | Array-valued native OpenDSS Capacitor property. |

## DynamicExp

| Property | Type | Default | Description |
|---|---|---|---|
| `NVariables` | int | 0 | Native OpenDSS DynamicExp property. |
| `VarNames` | array | &mdash; | Array-valued native OpenDSS DynamicExp property. |
| `Var` | string | &mdash; | Native OpenDSS DynamicExp property. |
| `Expression` | string | &mdash; | Native OpenDSS DynamicExp property. |
| `Domain` | string | &mdash; | Native OpenDSS DynamicExp property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |

## ESPVLControl

| Property | Type | Default | Description |
|---|---|---|---|
| `element` | string | &mdash; | Full OpenDSS name of the monitored or controlled element. |
| `terminal` | int | 1 | Terminal number on the monitored or controlled element. |
| `type` | enum | systemcontroller | Native OpenDSS ESPVLControl property. Choices: `systemcontroller`, `localcontroller`. |
| `kwband` | float | &mdash; | Native OpenDSS ESPVLControl property. |
| `kvarlimit` | float | &mdash; | Native OpenDSS ESPVLControl property. |
| `enabled` | bool | yes | Enables or disables the OpenDSS object. Choices: `yes`, `no`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |

## EnergyMeter

| Property | Type | Default | Description |
|---|---|---|---|
| `3phaseLosses` | bool | YES | Native OpenDSS EnergyMeter property. Choices: `Yes`, `No`. |
| `action` | string | &mdash; | Immediate action requested from the OpenDSS object. Choices: `Clear (reset)`, `Save`, `Take`, `Zonedump`, `Allocate`, `Reduce`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `CAIDI` | string | &mdash; | Native OpenDSS EnergyMeter property. |
| `CustInterrupts` | float | &mdash; | Native OpenDSS EnergyMeter property. |
| `element` | string | &mdash; | Full OpenDSS name of the monitored or controlled element. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `Int_Duration` | string | &mdash; | Native OpenDSS EnergyMeter property. |
| `Int_Rate` | int | &mdash; | Native OpenDSS EnergyMeter property. |
| `kVAemerg` | float | 0.0 | Native OpenDSS EnergyMeter property. |
| `kVAnormal` | float | 0.0 | Native OpenDSS EnergyMeter property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `LineLosses` | bool | YES | Native OpenDSS EnergyMeter property. Choices: `Yes`, `No`. |
| `LocalOnly` | bool | NO | Native OpenDSS EnergyMeter property. Choices: `Yes`, `No`. |
| `Losses` | bool | YES | Native OpenDSS EnergyMeter property. Choices: `Yes`, `No`. |
| `Mask` | array | &mdash; | Array-valued native OpenDSS EnergyMeter property. |
| `option` | array | &mdash; | Array-valued native OpenDSS EnergyMeter property. |
| `peakcurrent` | array | is | Array-valued native OpenDSS EnergyMeter property. |
| `PhaseVoltageReport` | bool | NO | Native OpenDSS EnergyMeter property. Choices: `Yes`, `No`. |
| `SAIDI` | string | &mdash; | Native OpenDSS EnergyMeter property. |
| `SAIFI` | string | &mdash; | Native OpenDSS EnergyMeter property. |
| `SAIFIkW` | string | &mdash; | Native OpenDSS EnergyMeter property. |
| `SeqLosses` | bool | YES | Native OpenDSS EnergyMeter property. Choices: `Yes`, `No`. |
| `terminal` | int | &mdash; | Terminal number on the monitored or controlled element. |
| `VbaseLosses` | bool | YES | Native OpenDSS EnergyMeter property. Choices: `Yes`, `No`. |
| `XfmrLosses` | bool | YES | Native OpenDSS EnergyMeter property. Choices: `Yes`, `No`. |
| `Zonelist` | array | for | Array-valued native OpenDSS EnergyMeter property. |

## ExpControl

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `DeltaQ_factor` | float | to | Native OpenDSS ExpControl property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `EventLog` | string | No | Native OpenDSS ExpControl property. Choices: `Yes/True`, `No/False`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `PVSystemList` | array | &mdash; | Array-valued native OpenDSS ExpControl property. |
| `Qbias` | string | to | Native OpenDSS ExpControl property. |
| `QmaxLag` | float | to | Native OpenDSS ExpControl property. |
| `QmaxLead` | float | to | Native OpenDSS ExpControl property. |
| `Slope` | float | to | Native OpenDSS ExpControl property. |
| `Vreg` | string | to | Target regulator voltage. |
| `VregMax` | string | to | Native OpenDSS ExpControl property. |
| `VregMin` | string | to | Native OpenDSS ExpControl property. |
| `VregTau` | float | to | Native OpenDSS ExpControl property. |

## Fault

| Property | Type | Default | Description |
|---|---|---|---|
| `%stddev` | float | 0 | Percentage-valued native OpenDSS Fault property. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | to | First terminal bus, optionally including explicit node numbers. |
| `bus2` | string | to | Second terminal bus, optionally including explicit node numbers. |
| `emergamps` | string | &mdash; | Emergency current rating in amperes. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `faultrate` | string | &mdash; | Native OpenDSS Fault property. |
| `Gmatrix` | array | &mdash; | Array-valued native OpenDSS Fault property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `MinAmps` | float | 5 | Native OpenDSS Fault property. |
| `normamps` | string | &mdash; | Normal continuous-current rating in amperes. |
| `ONtime` | float | 0.0 | Native OpenDSS Fault property. |
| `pctperm` | float | &mdash; | Native OpenDSS Fault property. |
| `phases` | int | 1 | Number of electrical phases represented by the element. |
| `r` | array | 0.0001 | Array-valued native OpenDSS Fault property. |
| `repair` | float | &mdash; | Native OpenDSS Fault property. |
| `temporary` | bool | No | Native OpenDSS Fault property. Choices: `Yes`, `No`. |

## Fuse

| Property | Type | Default | Description |
|---|---|---|---|
| `Action` | string | &mdash; | Immediate action requested from the OpenDSS object. Choices: `Trip/Open`, `Close`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `Delay` | float | 0.0 | Control operating delay in seconds. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `FuseCurve` | array | is | Array-valued native OpenDSS Fuse property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `MonitoredObj` | string | &mdash; | Native OpenDSS Fuse property. |
| `MonitoredTerm` | int | 1 | Native OpenDSS Fuse property. |
| `RatedCurrent` | float | to | Native OpenDSS Fuse property. |
| `SwitchedObj` | string | to | Native OpenDSS Fuse property. |
| `SwitchedTerm` | int | 1 | Native OpenDSS Fuse property. |

## GICLine

| Property | Type | Default | Description |
|---|---|---|---|
| `Angle` | float | 0.0 | Source or phasor angle in degrees. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `bus2` | string | &mdash; | Second terminal bus, optionally including explicit node numbers. |
| `C` | float | &mdash; | Native OpenDSS GICLine property. |
| `EE` | float | &mdash; | Native OpenDSS GICLine property. |
| `EN` | float | &mdash; | Native OpenDSS GICLine property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `frequency` | float | to | Operating frequency in hertz. |
| `Lat1` | string | &mdash; | Native OpenDSS GICLine property. |
| `Lat2` | string | &mdash; | Native OpenDSS GICLine property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `Lon1` | string | &mdash; | Native OpenDSS GICLine property. |
| `Lon2` | string | &mdash; | Native OpenDSS GICLine property. |
| `phases` | int | to | Number of electrical phases represented by the element. |
| `R` | float | &mdash; | Native OpenDSS GICLine property. |
| `spectrum` | string | is | Name of the harmonic spectrum. |
| `Volts` | float | &mdash; | Native OpenDSS GICLine property. |
| `X` | float | &mdash; | Native OpenDSS GICLine property. |

## GICTransformer

| Property | Type | Default | Description |
|---|---|---|---|
| `%R1` | float | 0.2 | Percentage-valued native OpenDSS GICTransformer property. |
| `%R2` | float | 0.2 | Percentage-valued native OpenDSS GICTransformer property. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `BusH` | string | &mdash; | Native OpenDSS GICTransformer property. |
| `BusNH` | string | to | Native OpenDSS GICTransformer property. |
| `BusNX` | string | to | Native OpenDSS GICTransformer property. |
| `BusX` | string | &mdash; | Native OpenDSS GICTransformer property. |
| `emergamps` | string | &mdash; | Emergency current rating in amperes. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `faultrate` | string | &mdash; | Native OpenDSS GICTransformer property. |
| `K` | float | way | Native OpenDSS GICTransformer property. |
| `KVLL1` | float | 500 | Native OpenDSS GICTransformer property. |
| `KVLL2` | float | 138 | Native OpenDSS GICTransformer property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `MVA` | float | 100 | Native OpenDSS GICTransformer property. |
| `normamps` | string | &mdash; | Normal continuous-current rating in amperes. |
| `pctperm` | float | &mdash; | Native OpenDSS GICTransformer property. |
| `phases` | int | 3 | Number of electrical phases represented by the element. |
| `R1` | float | 0.0001 | Positive-sequence resistance. |
| `R2` | float | 0.0001 | Native OpenDSS GICTransformer property. |
| `repair` | float | &mdash; | Native OpenDSS GICTransformer property. |
| `Type` | string | GSU | Native OpenDSS GICTransformer property. Choices: `GSU`, `Auto`, `YY`. |
| `VarCurve` | array | value | Array-valued native OpenDSS GICTransformer property. |

## GICsource

| Property | Type | Default | Description |
|---|---|---|---|
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `bus2` | string | &mdash; | Second terminal bus, optionally including explicit node numbers. |
| `volts` | float | 1 | Native OpenDSS GICsource property. |
| `angle` | float | 0 | Source or phasor angle in degrees. |
| `frequency` | float | 0.1 | Operating frequency in hertz. |
| `phases` | int | 3 | Number of electrical phases represented by the element. |
| `spectrum` | string | &mdash; | Name of the harmonic spectrum. |
| `enabled` | bool | yes | Enables or disables the OpenDSS object. Choices: `yes`, `no`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |

## GenDispatcher

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `Element` | string | &mdash; | Full OpenDSS name of the monitored or controlled element. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `GenList` | array | &mdash; | Array-valued native OpenDSS GenDispatcher property. |
| `kvarlimit` | float | &mdash; | Native OpenDSS GenDispatcher property. |
| `kWBand` | float | &mdash; | Native OpenDSS GenDispatcher property. |
| `kWLimit` | float | &mdash; | Native OpenDSS GenDispatcher property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `Terminal` | int | 1 | Terminal number on the monitored or controlled element. |

## Generator

| Property | Type | Default | Description |
|---|---|---|---|
| `Balanced` | bool | No | Native OpenDSS Generator property. Choices: `Yes`, `No`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `class` | int | &mdash; | Native OpenDSS Generator property. |
| `conn` | string | wye | Electrical connection type, such as wye or delta. Choices: `wye`, `LN`, `delta`, `LL`. |
| `D` | string | 1.0 | Native OpenDSS Generator property. |
| `daily` | float | &mdash; | Name of the daily operating shape. |
| `debugtrace` | bool | no | Native OpenDSS Generator property. Choices: `Yes`, `No`. |
| `dispmode` | float | &mdash; | Native OpenDSS Generator property. Choices: `Default`, `Loadlevel`, `Price`. |
| `dispvalue` | float | yearly | Native OpenDSS Generator property. |
| `duty` | int | &mdash; | Name of the duty-cycle operating shape. |
| `DutyStart` | float | to | Native OpenDSS Generator property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `forceon` | bool | &mdash; | Native OpenDSS Generator property. Choices: `Yes`, `No`. |
| `H` | float | 1.0 | Native OpenDSS Generator property. |
| `kv` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kVA` | float | to | Apparent-power rating in kilovolt-amperes. |
| `kvar` | float | &mdash; | Reactive-power setting in kilovars. |
| `kW` | float | &mdash; | Active-power setting in kilowatts. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `maxkvar` | float | to | Native OpenDSS Generator property. |
| `minkvar` | float | to | Native OpenDSS Generator property. |
| `model` | float | &mdash; | OpenDSS model selection code for the element. |
| `MVA` | float | &mdash; | Native OpenDSS Generator property. |
| `pf` | float | 0.80 | Power-factor setting. |
| `phases` | int | &mdash; | Number of electrical phases represented by the element. |
| `pvfactor` | float | 0.1 | Native OpenDSS Generator property. |
| `Rneut` | string | &mdash; | Native OpenDSS Generator property. |
| `ShaftData` | string | &mdash; | Native OpenDSS Generator property. |
| `ShaftModel` | string | model | Native OpenDSS Generator property. |
| `spectrum` | float | &mdash; | Name of the harmonic spectrum. |
| `status` | string | Variable | Native OpenDSS Generator property. Choices: `Fixed`, `Variable`. |
| `UserData` | string | &mdash; | Native OpenDSS Generator property. |
| `UserModel` | string | model | Native OpenDSS Generator property. |
| `Vmaxpu` | float | &mdash; | Maximum per-unit voltage for the selected model behavior. |
| `Vminpu` | float | &mdash; | Minimum per-unit voltage for the selected model behavior. |
| `Vpu` | string | 1.0 | Native OpenDSS Generator property. |
| `Xd` | float | 1.0 | Native OpenDSS Generator property. |
| `Xdp` | float | 0.27.For | Native OpenDSS Generator property. |
| `Xdpp` | float | 0.20 | Native OpenDSS Generator property. |
| `Xneut` | string | &mdash; | Native OpenDSS Generator property. |
| `XRdp` | float | 20 | Native OpenDSS Generator property. |
| `yearly` | int | &mdash; | Name of the yearly operating shape. |

## GrowthShape

| Property | Type | Default | Description |
|---|---|---|---|
| `csvfile` | string | &mdash; | Native OpenDSS GrowthShape property. |
| `dblfile` | string | &mdash; | Native OpenDSS GrowthShape property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `mult` | array | &mdash; | Array of multiplier values. |
| `npts` | int | &mdash; | Number of data points in the object. |
| `sngfile` | string | &mdash; | Native OpenDSS GrowthShape property. |
| `year` | array | &mdash; | Array-valued native OpenDSS GrowthShape property. |

## IndMach012

| Property | Type | Default | Description |
|---|---|---|---|
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `phases` | int | 3 | Number of electrical phases represented by the element. |
| `kv` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kw` | float | &mdash; | Active-power setting in kilowatts. |
| `pf` | float | &mdash; | Power-factor setting. |
| `conn` | enum | delta | Electrical connection type, such as wye or delta. Choices: `wye`, `delta`. |
| `kva` | float | &mdash; | Apparent-power rating in kilovolt-amperes. |
| `H` | float | 1.0 | Native OpenDSS IndMach012 property. |
| `D` | float | 1.0 | Native OpenDSS IndMach012 property. |
| `puRs` | float | 0.0053 | Native OpenDSS IndMach012 property. |
| `puXs` | float | 0.106 | Native OpenDSS IndMach012 property. |
| `puRr` | float | 0.007 | Native OpenDSS IndMach012 property. |
| `puXr` | float | 0.12 | Native OpenDSS IndMach012 property. |
| `puXm` | float | 4.0 | Native OpenDSS IndMach012 property. |
| `Slip` | float | 0.007 | Native OpenDSS IndMach012 property. |
| `MaxSlip` | float | 0.1 | Native OpenDSS IndMach012 property. |
| `SlipOption` | enum | variableslip | Native OpenDSS IndMach012 property. Choices: `fixedslip`, `variableslip`. |
| `Spectrum` | string | &mdash; | Name of the harmonic spectrum. |
| `enabled` | bool | yes | Enables or disables the OpenDSS object. Choices: `yes`, `no`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |

## InvControl

| Property | Type | Default | Description |
|---|---|---|---|
| `ArGraHiV` | float | to | Native OpenDSS InvControl property. |
| `ArGraLowV` | float | to | Native OpenDSS InvControl property. |
| `avgwindowlen` | float | to | Native OpenDSS InvControl property. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `CombiMode` | float | to | Native OpenDSS InvControl property. Choices: `VV_VW`, `VV_DRC`. |
| `DbVMax` | float | to | Native OpenDSS InvControl property. |
| `DbVMin` | float | to | Native OpenDSS InvControl property. |
| `DeltaP_factor` | float | to | Native OpenDSS InvControl property. |
| `DeltaQ_factor` | float | to | Native OpenDSS InvControl property. |
| `DynReacavgwindowlen` | float | to | Native OpenDSS InvControl property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `EventLog` | string | YES | Native OpenDSS InvControl property. Choices: `Yes/True`, `No/False`. |
| `hysteresis_offset` | float | to | Native OpenDSS InvControl property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `LPFTau` | float | to | Native OpenDSS InvControl property. |
| `Mode` | float | volt-var | OpenDSS operating or measurement mode. Choices: `'`, `VOLTVAR`, `VOLTWATT`, `DYNAMICREACCURR`. |
| `PVSystemList` | array | &mdash; | Array-valued native OpenDSS InvControl property. |
| `RateofChangeMode` | float | INACTIVE | Native OpenDSS InvControl property. Choices: `INACTIVE`, `LPF`, `RISEFALL`. |
| `RiseFallLimit` | float | to | Native OpenDSS InvControl property. |
| `VarChangeTolerance` | float | to | Native OpenDSS InvControl property. |
| `voltage_curvex_ref` | array | to | Array-valued native OpenDSS InvControl property. Choices: `rated`, `avg`. |
| `VoltageChangeTolerance` | float | to | Native OpenDSS InvControl property. |
| `voltwatt_curve` | array | -- | Array-valued native OpenDSS InvControl property. |
| `VoltwattYAxis` | float | PMPPPU | Native OpenDSS InvControl property. Choices: `PMPPPU`, `PAVAILABLEPU`, `PCTPMPPPU`. |
| `VV_RefReactivePower` | float | to | Native OpenDSS InvControl property. |
| `vvc_curve1` | array | &mdash; | Array-valued native OpenDSS InvControl property. |

## Isource

| Property | Type | Default | Description |
|---|---|---|---|
| `amps` | float | &mdash; | Current-source magnitude in amperes. |
| `angle` | int | &mdash; | Source or phasor angle in degrees. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `frequency` | float | to | Operating frequency in hertz. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `phases` | int | to | Number of electrical phases represented by the element. |
| `scantype` | float | positive | Native OpenDSS Isource property. Choices: `pos`, `zero`, `none`. |
| `sequence` | string | positive | Native OpenDSS Isource property. Choices: `pos`, `neg`, `zero`. |
| `spectrum` | string | is | Name of the harmonic spectrum. |

## Line

| Property | Type | Default | Description |
|---|---|---|---|
| `B0` | float | &mdash; | Native OpenDSS Line property. |
| `B1` | float | &mdash; | Native OpenDSS Line property. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `bus2` | string | &mdash; | Second terminal bus, optionally including explicit node numbers. |
| `C0` | float | &mdash; | Zero-sequence capacitance. |
| `C1` | array | &mdash; | Positive-sequence capacitance. |
| `cmatrix` | array | &mdash; | Lower-triangle nodal-capacitance matrix. |
| `cncables` | array | &mdash; | Array-valued native OpenDSS Line property. |
| `EarthModel` | float | the | Native OpenDSS Line property. Choices: `Carson`, `FullCarson`, `Deri`. |
| `emergamps` | string | &mdash; | Emergency current rating in amperes. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `faultrate` | float | 0.1 | Native OpenDSS Line property. |
| `geometry` | int | &mdash; | Name of the LineGeometry object supplying conductor geometry. |
| `length` | float | 1.0 | Branch length in the selected units. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `linecode` | int | to | Name of the LineCode object supplying line parameters. |
| `normamps` | string | &mdash; | Normal continuous-current rating in amperes. |
| `pctperm` | float | 20 | Native OpenDSS Line property. |
| `phases` | int | &mdash; | Number of electrical phases represented by the element. |
| `r0` | float | &mdash; | Zero-sequence resistance. |
| `r1` | array | &mdash; | Positive-sequence resistance. |
| `repair` | float | 3 | Native OpenDSS Line property. |
| `Rg` | float | 0.01805 | Native OpenDSS Line property. |
| `rho` | float | 100 | Native OpenDSS Line property. |
| `rmatrix` | array | &mdash; | Lower-triangle phase-resistance matrix. |
| `spacing` | string | &mdash; | Name of the LineSpacing object supplying conductor positions. |
| `Switch` | float | no | Treats a Line object as an idealized switch. Choices: `y/n`, `T/F`. |
| `tscables` | array | &mdash; | Array-valued native OpenDSS Line property. |
| `units` | float | None | Engineering units used for length-dependent data. Choices: `none`, `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`. |
| `wires` | array | &mdash; | Array-valued native OpenDSS Line property. |
| `x0` | float | &mdash; | Zero-sequence reactance. |
| `x1` | array | &mdash; | Positive-sequence reactance. |
| `Xg` | float | 0.155081 | Native OpenDSS Line property. |
| `xmatrix` | array | &mdash; | Lower-triangle phase-reactance matrix. |

## LineCode

| Property | Type | Default | Description |
|---|---|---|---|
| `B0` | float | &mdash; | Native OpenDSS LineCode property. |
| `B1` | float | &mdash; | Native OpenDSS LineCode property. |
| `baseFreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `C0` | float | &mdash; | Zero-sequence capacitance. |
| `C1` | array | &mdash; | Positive-sequence capacitance. |
| `cmatrix` | array | &mdash; | Lower-triangle nodal-capacitance matrix. |
| `emergamps` | string | &mdash; | Emergency current rating in amperes. |
| `faultrate` | int | &mdash; | Native OpenDSS LineCode property. |
| `Kron` | array | N | Array-valued native OpenDSS LineCode property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `neutral` | array | the | Array-valued native OpenDSS LineCode property. |
| `normamps` | float | &mdash; | Normal continuous-current rating in amperes. |
| `nphases` | array | symmetrical | Array-valued native OpenDSS LineCode property. |
| `pctperm` | string | &mdash; | Native OpenDSS LineCode property. |
| `r0` | float | &mdash; | Zero-sequence resistance. |
| `r1` | array | &mdash; | Positive-sequence resistance. |
| `repair` | float | &mdash; | Native OpenDSS LineCode property. |
| `Rg` | float | 0.01805 | Native OpenDSS LineCode property. |
| `rho` | float | 100 | Native OpenDSS LineCode property. |
| `rmatrix` | array | &mdash; | Lower-triangle phase-resistance matrix. |
| `units` | float | none | Engineering units used for length-dependent data. Choices: `none`, `mi`, `km`, `kft`, `m`, `me`, `ft`, `in`, `cm`. |
| `x0` | float | &mdash; | Zero-sequence reactance. |
| `x1` | array | &mdash; | Positive-sequence reactance. |
| `Xg` | float | value | Native OpenDSS LineCode property. |
| `xmatrix` | array | &mdash; | Lower-triangle phase-reactance matrix. |

## LineGeometry

| Property | Type | Default | Description |
|---|---|---|---|
| `cncable` | string | &mdash; | Native OpenDSS LineGeometry property. |
| `cncables` | array | &mdash; | Array-valued native OpenDSS LineGeometry property. |
| `cond` | int | 1 | Native OpenDSS LineGeometry property. |
| `emergamps` | string | to | Emergency current rating in amperes. |
| `h` | string | &mdash; | Native OpenDSS LineGeometry property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `nconds` | int | 3 | Native OpenDSS LineGeometry property. |
| `normamps` | string | to | Normal continuous-current rating in amperes. |
| `nphases` | int | &mdash; | Native OpenDSS LineGeometry property. |
| `reduce` | bool | &mdash; | Native OpenDSS LineGeometry property. Choices: `Yes`, `No`. |
| `spacing` | string | &mdash; | Name of the LineSpacing object supplying conductor positions. |
| `tscable` | string | &mdash; | Native OpenDSS LineGeometry property. |
| `tscables` | array | &mdash; | Array-valued native OpenDSS LineGeometry property. |
| `units` | string | is | Engineering units used for length-dependent data. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`. |
| `wire` | string | &mdash; | Native OpenDSS LineGeometry property. |
| `wires` | array | &mdash; | Array-valued native OpenDSS LineGeometry property. |
| `x` | string | &mdash; | Native OpenDSS LineGeometry property. |

## LineSpacing

| Property | Type | Default | Description |
|---|---|---|---|
| `h` | array | &mdash; | Array-valued native OpenDSS LineSpacing property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `nconds` | int | 3 | Native OpenDSS LineSpacing property. |
| `nphases` | int | &mdash; | Native OpenDSS LineSpacing property. |
| `units` | string | is | Engineering units used for length-dependent data. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`. |
| `x` | array | &mdash; | Array-valued native OpenDSS LineSpacing property. |

## Load

| Property | Type | Default | Description |
|---|---|---|---|
| `%mean` | float | 50 | Percentage-valued native OpenDSS Load property. |
| `%SeriesRL` | float | 50 | Percentage-valued native OpenDSS Load property. |
| `%stddev` | float | 10 | Percentage-valued native OpenDSS Load property. |
| `allocationfactor` | float | &mdash; | Native OpenDSS Load property. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `Cfactor` | float | 4.0 | Native OpenDSS Load property. |
| `class` | int | 1 | Native OpenDSS Load property. |
| `conn` | string | wye | Electrical connection type, such as wye or delta. Choices: `wye or LN`, `delta or LL`. |
| `CVRcurve` | array | NONE | Array-valued native OpenDSS Load property. |
| `CVRvars` | float | 2 | Native OpenDSS Load property. |
| `CVRwatts` | float | 1 | Native OpenDSS Load property. |
| `daily` | string | no | Name of the daily operating shape. |
| `duty` | int | to | Name of the duty-cycle operating shape. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `growth` | float | to | Native OpenDSS Load property. |
| `kV` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kVA` | float | &mdash; | Apparent-power rating in kilovolt-amperes. |
| `kvar` | float | &mdash; | Reactive-power setting in kilovars. |
| `kW` | float | &mdash; | Active-power setting in kilowatts. |
| `kwh` | float | 0 | Native OpenDSS Load property. |
| `kwhdays` | float | 30 | Native OpenDSS Load property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `model` | string | &mdash; | OpenDSS model selection code for the element. |
| `NumCust` | int | 1 | Native OpenDSS Load property. |
| `pf` | float | &mdash; | Power-factor setting. |
| `phases` | int | &mdash; | Number of electrical phases represented by the element. |
| `puXharm` | float | value | Native OpenDSS Load property. |
| `RelWeight` | int | &mdash; | Native OpenDSS Load property. |
| `Rneut` | float | -1 | Native OpenDSS Load property. |
| `spectrum` | string | is | Name of the harmonic spectrum. |
| `status` | string | variable | Native OpenDSS Load property. Choices: `Variable`, `Fixed`, `Exempt`. |
| `Vlowpu` | string | &mdash; | Native OpenDSS Load property. |
| `Vmaxpu` | float | &mdash; | Maximum per-unit voltage for the selected model behavior. |
| `Vminemerg` | float | to | Native OpenDSS Load property. |
| `Vminnorm` | float | to | Native OpenDSS Load property. |
| `Vminpu` | float | &mdash; | Minimum per-unit voltage for the selected model behavior. |
| `xfkVA` | float | &mdash; | Native OpenDSS Load property. |
| `Xneut` | float | &mdash; | Native OpenDSS Load property. |
| `XRharm` | float | 6 | Native OpenDSS Load property. |
| `yearly` | string | no | Name of the yearly operating shape. |
| `ZIPV` | array | s | Array-valued native OpenDSS Load property. |

## LoadShape

| Property | Type | Default | Description |
|---|---|---|---|
| `action` | array | &mdash; | Immediate action requested from the OpenDSS object. Choices: `NORMALIZE`, `DblSave`, `SngSave`. |
| `csvfile` | int | &mdash; | Native OpenDSS LoadShape property. |
| `dblfile` | int | &mdash; | Native OpenDSS LoadShape property. |
| `hour` | array | &mdash; | Array of time values. |
| `interval` | float | &mdash; | Time interval between shape points. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `mean` | float | &mdash; | Native OpenDSS LoadShape property. |
| `minterval` | string | &mdash; | Native OpenDSS LoadShape property. |
| `mult` | array | &mdash; | Array of multiplier values. |
| `npts` | int | &mdash; | Number of data points in the object. |
| `Pbase` | float | zero | Native OpenDSS LoadShape property. |
| `Pmax` | float | &mdash; | Native OpenDSS LoadShape property. |
| `Pmult` | string | &mdash; | Native OpenDSS LoadShape property. |
| `PQCSVFile` | string | &mdash; | Native OpenDSS LoadShape property. |
| `Qbase` | float | zero | Native OpenDSS LoadShape property. |
| `Qmax` | float | &mdash; | Native OpenDSS LoadShape property. |
| `qmult` | array | &mdash; | Array-valued native OpenDSS LoadShape property. |
| `sinterval` | float | &mdash; | Native OpenDSS LoadShape property. |
| `sngfile` | int | &mdash; | Native OpenDSS LoadShape property. |
| `stddev` | float | &mdash; | Native OpenDSS LoadShape property. |
| `UseActual` | bool | &mdash; | Native OpenDSS LoadShape property. Choices: `Yes`, `No`, `True`, `False`. |

## Monitor

| Property | Type | Default | Description |
|---|---|---|---|
| `action` | string | &mdash; | Immediate action requested from the OpenDSS object. Choices: `Clear`, `Save`, `Take`, `Process`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `element` | string | &mdash; | Full OpenDSS name of the monitored or controlled element. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `mode` | float | &mdash; | OpenDSS operating or measurement mode. |
| `PPolar` | float | &mdash; | Selects polar or rectangular power reporting. Choices: `Yes/True`, `No/False`. |
| `residual` | string | &mdash; | Includes a residual measurement channel when supported. Choices: `Yes/True`, `No/False`. |
| `terminal` | int | &mdash; | Terminal number on the monitored or controlled element. |
| `VIPolar` | float | &mdash; | Native OpenDSS Monitor property. Choices: `Yes/True`, `No/False`. |

## PVSystem

| Property | Type | Default | Description |
|---|---|---|---|
| `%Cutin` | array | &mdash; | Inverter cut-in threshold as percent of rating. |
| `%Cutout` | array | &mdash; | Inverter cut-out threshold as percent of rating. |
| `%R` | float | 50% | Percent resistance for the selected transformer winding. |
| `%X` | float | 0% | Percentage-valued native OpenDSS PVSystem property. |
| `Balanced` | bool | No | Native OpenDSS PVSystem property. Choices: `Yes`, `No`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `class` | int | &mdash; | Native OpenDSS PVSystem property. |
| `conn` | string | wye | Electrical connection type, such as wye or delta. Choices: `wye`, `LN`, `delta`, `LL`. |
| `daily` | string | dispatch | Name of the daily operating shape. |
| `debugtrace` | bool | no | Native OpenDSS PVSystem property. Choices: `Yes`, `No`. |
| `duty` | float | &mdash; | Name of the duty-cycle operating shape. |
| `DutyStart` | float | to | Native OpenDSS PVSystem property. |
| `EffCurve` | array | &mdash; | Array-valued native OpenDSS PVSystem property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `irradiance` | float | &mdash; | Per-unit solar irradiance applied to the PV model. |
| `kv` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kVA` | float | &mdash; | Apparent-power rating in kilovolt-amperes. |
| `kvar` | float | &mdash; | Reactive-power setting in kilovars. |
| `kvarLimit` | float | to | Native OpenDSS PVSystem property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `LimitCurrent` | float | &mdash; | Native OpenDSS PVSystem property. |
| `model` | float | 1 | OpenDSS model selection code for the element. |
| `pctPmpp` | string | &mdash; | Native OpenDSS PVSystem property. |
| `pf` | float | 1.0 | Power-factor setting. |
| `phases` | int | &mdash; | Number of electrical phases represented by the element. |
| `Pmpp` | array | &mdash; | PV array maximum-power-point rating in kilowatts. |
| `P-TCurve` | array | &mdash; | Array-valued native OpenDSS PVSystem property. |
| `spectrum` | float | value | Name of the harmonic spectrum. |
| `Tdaily` | string | &mdash; | Native OpenDSS PVSystem property. |
| `Tduty` | float | &mdash; | Native OpenDSS PVSystem property. |
| `Temperature` | array | &mdash; | Array-valued native OpenDSS PVSystem property. |
| `Tyearly` | string | &mdash; | Native OpenDSS PVSystem property. |
| `UserData` | string | &mdash; | Native OpenDSS PVSystem property. |
| `UserModel` | string | model | Native OpenDSS PVSystem property. |
| `VarFollowInverter` | bool | to | Native OpenDSS PVSystem property. |
| `Vmaxpu` | float | &mdash; | Maximum per-unit voltage for the selected model behavior. |
| `Vminpu` | float | &mdash; | Minimum per-unit voltage for the selected model behavior. |
| `yearly` | string | dispatch | Name of the yearly operating shape. |

## PriceShape

| Property | Type | Default | Description |
|---|---|---|---|
| `action` | string | &mdash; | Immediate action requested from the OpenDSS object. Choices: `DblSave`, `SngSave`. |
| `csvfile` | int | &mdash; | Native OpenDSS PriceShape property. |
| `dblfile` | int | &mdash; | Native OpenDSS PriceShape property. |
| `hour` | array | &mdash; | Array of time values. |
| `interval` | float | &mdash; | Time interval between shape points. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `mean` | float | &mdash; | Native OpenDSS PriceShape property. |
| `minterval` | string | &mdash; | Native OpenDSS PriceShape property. |
| `npts` | int | &mdash; | Number of data points in the object. |
| `price` | array | &mdash; | Array-valued native OpenDSS PriceShape property. |
| `sinterval` | float | &mdash; | Native OpenDSS PriceShape property. |
| `sngfile` | int | &mdash; | Native OpenDSS PriceShape property. |
| `stddev` | float | &mdash; | Native OpenDSS PriceShape property. |

## Reactor

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | to | First terminal bus, optionally including explicit node numbers. |
| `bus2` | string | to | Second terminal bus, optionally including explicit node numbers. |
| `conn` | string | wye | Electrical connection type, such as wye or delta. Choices: `wye`, `delta`, `LN`, `LL`. |
| `emergamps` | string | &mdash; | Emergency current rating in amperes. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `faultrate` | string | &mdash; | Native OpenDSS Reactor property. |
| `kv` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kvar` | float | &mdash; | Reactive-power setting in kilovars. |
| `LCurve` | array | &mdash; | Array-valued native OpenDSS Reactor property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `LmH` | float | &mdash; | Native OpenDSS Reactor property. |
| `normamps` | string | &mdash; | Normal continuous-current rating in amperes. |
| `Parallel` | bool | No | Native OpenDSS Reactor property. Choices: `Yes`, `No`. |
| `pctperm` | float | &mdash; | Native OpenDSS Reactor property. |
| `phases` | int | &mdash; | Number of electrical phases represented by the element. |
| `R` | float | &mdash; | Native OpenDSS Reactor property. |
| `RCurve` | array | &mdash; | Array-valued native OpenDSS Reactor property. |
| `repair` | float | &mdash; | Native OpenDSS Reactor property. |
| `Rmatrix` | array | &mdash; | Lower-triangle phase-resistance matrix. |
| `Rp` | float | &mdash; | Native OpenDSS Reactor property. |
| `X` | float | &mdash; | Native OpenDSS Reactor property. |
| `Xmatrix` | array | &mdash; | Lower-triangle phase-reactance matrix. |
| `Z` | array | &mdash; | Array-valued native OpenDSS Reactor property. |
| `Z0` | array | to | Array-valued native OpenDSS Reactor property. |
| `Z1` | array | &mdash; | Array-valued native OpenDSS Reactor property. |
| `Z2` | array | to | Array-valued native OpenDSS Reactor property. |

## Recloser

| Property | Type | Default | Description |
|---|---|---|---|
| `Action` | string | &mdash; | Immediate action requested from the OpenDSS object. Choices: `Trip/Open`, `Close`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `Delay` | float | 0.0 | Control operating delay in seconds. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `GroundDelayed` | float | none | Native OpenDSS Recloser property. |
| `GroundFast` | float | none | Native OpenDSS Recloser property. |
| `GroundInst` | float | 0.0 | Native OpenDSS Recloser property. |
| `GroundTrip` | float | to | Native OpenDSS Recloser property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `MonitoredObj` | string | &mdash; | Native OpenDSS Recloser property. |
| `MonitoredTerm` | int | 1 | Native OpenDSS Recloser property. |
| `NumFast` | int | 1 | Native OpenDSS Recloser property. |
| `PhaseDelayed` | float | is | Native OpenDSS Recloser property. |
| `PhaseFast` | float | is | Native OpenDSS Recloser property. |
| `PhaseInst` | float | 0.0 | Native OpenDSS Recloser property. |
| `PhaseTrip` | float | to | Native OpenDSS Recloser property. |
| `RecloseIntervals` | array | for | Array-valued native OpenDSS Recloser property. |
| `Reset` | float | 15 | Native OpenDSS Recloser property. |
| `Shots` | int | 4 | Native OpenDSS Recloser property. |
| `SwitchedObj` | string | to | Native OpenDSS Recloser property. |
| `SwitchedTerm` | int | 1 | Native OpenDSS Recloser property. |
| `TDGrDelayed` | float | 1.0 | Native OpenDSS Recloser property. |
| `TDGrFast` | float | 1.0 | Native OpenDSS Recloser property. |
| `TDPhDelayed` | float | 1.0 | Native OpenDSS Recloser property. |
| `TDPhFast` | float | 1.0 | Native OpenDSS Recloser property. |

## RegControl

| Property | Type | Default | Description |
|---|---|---|---|
| `band` | string | 3.0 | Regulator control bandwidth. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus` | float | null | Bus assignment for the active terminal or winding. |
| `CTprim` | float | secondary | Primary current-transformer rating. |
| `debugtrace` | bool | no | Native OpenDSS RegControl property. Choices: `Yes`, `No`. |
| `delay` | float | 15 | Control operating delay in seconds. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `EventLog` | string | YES | Native OpenDSS RegControl property. Choices: `Yes/True`, `No/False`. |
| `inversetime` | bool | no | Native OpenDSS RegControl property. Choices: `Yes`, `No`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `maxtapchange` | string | 16 | Maximum tap changes allowed per control action. |
| `PTphase` | int | 1 | Native OpenDSS RegControl property. Choices: `MAX`, `MIN`. |
| `ptratio` | float | 60 | Potential-transformer ratio used by the regulator control. |
| `R` | string | &mdash; | Native OpenDSS RegControl property. |
| `RemotePTRatio` | float | &mdash; | Native OpenDSS RegControl property. |
| `revband` | string | &mdash; | Native OpenDSS RegControl property. |
| `revDelay` | float | 60 | Native OpenDSS RegControl property. |
| `reversible` | bool | No.Typically | Native OpenDSS RegControl property. Choices: `Yes`, `No`. |
| `revNeutral` | bool | no | Native OpenDSS RegControl property. Choices: `Yes`, `No`. |
| `revR` | string | &mdash; | Native OpenDSS RegControl property. |
| `revThreshold` | float | 100.0 | Native OpenDSS RegControl property. |
| `revvreg` | string | &mdash; | Native OpenDSS RegControl property. |
| `revX` | string | &mdash; | Native OpenDSS RegControl property. |
| `tapdelay` | string | 2 | Native OpenDSS RegControl property. |
| `TapNum` | int | 0 | Native OpenDSS RegControl property. |
| `tapwinding` | string | to | Native OpenDSS RegControl property. |
| `transformer` | string | &mdash; | Name of the transformer controlled by RegControl. |
| `vlimit` | float | 0.0 | Native OpenDSS RegControl property. |
| `vreg` | float | 120.0 | Target regulator voltage. |
| `winding` | int | &mdash; | Transformer winding monitored or controlled. |
| `X` | string | &mdash; | Native OpenDSS RegControl property. |

## Relay

| Property | Type | Default | Description |
|---|---|---|---|
| `46%Pickup` | float | 20.0 | Native OpenDSS Relay property. |
| `46BaseAmps` | float | &mdash; | Native OpenDSS Relay property. |
| `46isqt` | float | 1 | Native OpenDSS Relay property. |
| `47%Pickup` | float | 2 | Native OpenDSS Relay property. |
| `action` | string | &mdash; | Immediate action requested from the OpenDSS object. Choices: `Trip/Open`, `Close`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `Breakertime` | float | 0.0 | Native OpenDSS Relay property. |
| `Delay` | float | 0.0 | Control operating delay in seconds. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `Groundcurve` | array | none | Array-valued native OpenDSS Relay property. |
| `GroundInst` | float | 0.0 | Native OpenDSS Relay property. |
| `GroundTrip` | float | to | Native OpenDSS Relay property. |
| `kvbase` | float | 0.0 | Native OpenDSS Relay property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `MonitoredObj` | string | &mdash; | Native OpenDSS Relay property. |
| `MonitoredTerm` | int | 1 | Native OpenDSS Relay property. |
| `overtrip` | float | &mdash; | Native OpenDSS Relay property. |
| `Overvoltcurve` | array | none | Array-valued native OpenDSS Relay property. |
| `Phasecurve` | array | none | Array-valued native OpenDSS Relay property. |
| `PhaseInst` | float | 0.0 | Native OpenDSS Relay property. |
| `PhaseTrip` | float | to | Native OpenDSS Relay property. |
| `RecloseIntervals` | array | for | Array-valued native OpenDSS Relay property. |
| `Reset` | float | 15 | Native OpenDSS Relay property. |
| `Shots` | int | 4 | Native OpenDSS Relay property. |
| `SwitchedObj` | string | to | Native OpenDSS Relay property. |
| `SwitchedTerm` | int | 1 | Native OpenDSS Relay property. |
| `TDGround` | float | 1.0 | Native OpenDSS Relay property. |
| `TDPhase` | float | 1.0 | Native OpenDSS Relay property. |
| `type` | float | overcurrent | Native OpenDSS Relay property. |
| `undertrip` | float | &mdash; | Native OpenDSS Relay property. |
| `Undervoltcurve` | array | none | Array-valued native OpenDSS Relay property. |
| `Variable` | string | &mdash; | Native OpenDSS Relay property. |

## Sensor

| Property | Type | Default | Description |
|---|---|---|---|
| `%Error` | float | 1 | Percentage-valued native OpenDSS Sensor property. |
| `action` | float | &mdash; | Immediate action requested from the OpenDSS object. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `clear` | bool | &mdash; | Native OpenDSS Sensor property. Choices: `Yes`, `No`. |
| `conn` | string | wye | Electrical connection type, such as wye or delta. Choices: `wye`, `delta`, `LN`, `LL`. |
| `currents` | array | &mdash; | Array-valued native OpenDSS Sensor property. |
| `Deltadirection` | string | 1 | Native OpenDSS Sensor property. |
| `element` | string | &mdash; | Full OpenDSS name of the monitored or controlled element. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `kvars` | array | &mdash; | Array-valued native OpenDSS Sensor property. |
| `kvbase` | float | 12.47kV | Native OpenDSS Sensor property. |
| `kVs` | array | &mdash; | Ordered nominal voltage ratings for transformer windings. |
| `kWs` | array | &mdash; | Array-valued native OpenDSS Sensor property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `terminal` | int | 1 | Terminal number on the monitored or controlled element. |
| `Weight` | float | 1 | Native OpenDSS Sensor property. |

## Spectrum

| Property | Type | Default | Description |
|---|---|---|---|
| `%mag` | array | &mdash; | Array-valued native OpenDSS Spectrum property. |
| `angle` | array | &mdash; | Source or phasor angle in degrees. |
| `CSVFile` | float | &mdash; | Native OpenDSS Spectrum property. |
| `harmonic` | array | &mdash; | Array-valued native OpenDSS Spectrum property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `NumHarm` | int | &mdash; | Native OpenDSS Spectrum property. |

## Storage

| Property | Type | Default | Description |
|---|---|---|---|
| `%Charge` | float | &mdash; | Percentage-valued native OpenDSS Storage property. |
| `%Discharge` | float | &mdash; | Percentage-valued native OpenDSS Storage property. |
| `%EffCharge` | float | &mdash; | Percentage-valued native OpenDSS Storage property. |
| `%EffDischarge` | float | &mdash; | Percentage-valued native OpenDSS Storage property. |
| `%Idlingkvar` | float | &mdash; | Percentage-valued native OpenDSS Storage property. |
| `%IdlingkW` | float | &mdash; | Percentage-valued native OpenDSS Storage property. |
| `%R` | float | 0 | Percent resistance for the selected transformer winding. |
| `%reserve` | float | &mdash; | Percentage-valued native OpenDSS Storage property. |
| `%stored` | string | 100% | Initial stored energy as percent of rated capacity. |
| `%X` | float | 50% | Percentage-valued native OpenDSS Storage property. |
| `Balanced` | bool | No | Native OpenDSS Storage property. Choices: `Yes`, `No`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `ChargeTrigger` | float | &mdash; | Native OpenDSS Storage property. |
| `class` | int | &mdash; | Native OpenDSS Storage property. |
| `conn` | string | wye | Electrical connection type, such as wye or delta. Choices: `wye`, `LN`, `delta`, `LL`. |
| `daily` | string | dispatch | Name of the daily operating shape. |
| `debugtrace` | bool | no | Native OpenDSS Storage property. Choices: `Yes`, `No`. |
| `DischargeTrigger` | float | &mdash; | Native OpenDSS Storage property. |
| `DispMode` | float | mode | Native OpenDSS Storage property. Choices: `DEFAULT`, `FOLLOW`, `EXTERNAL`, `LOADLEVEL`, `PRICE`. |
| `duty` | float | &mdash; | Name of the duty-cycle operating shape. |
| `DynaData` | string | &mdash; | Native OpenDSS Storage property. |
| `DynaDLL` | string | model | Native OpenDSS Storage property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `kv` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kVA` | float | to | Apparent-power rating in kilovolt-amperes. |
| `kvar` | float | &mdash; | Reactive-power setting in kilovars. |
| `kW` | float | &mdash; | Active-power setting in kilowatts. |
| `kWhrated` | string | 50 | Storage energy rating in kilowatt-hours. |
| `kWhstored` | string | same | Native OpenDSS Storage property. |
| `kWrated` | float | &mdash; | Storage active-power rating in kilowatts. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `LimitCurrent` | float | &mdash; | Native OpenDSS Storage property. |
| `model` | float | 1 | OpenDSS model selection code for the element. |
| `pf` | float | 1.0 | Power-factor setting. |
| `phases` | int | &mdash; | Number of electrical phases represented by the element. |
| `spectrum` | float | value | Name of the harmonic spectrum. |
| `State` | float | &mdash; | Storage operating state. Choices: `IDLING`, `CHARGING`, `DISCHARGING`. |
| `TimeChargeTrig` | float | 2.0 | Native OpenDSS Storage property. |
| `UserData` | string | &mdash; | Native OpenDSS Storage property. |
| `UserModel` | string | model | Native OpenDSS Storage property. |
| `Vmaxpu` | float | &mdash; | Maximum per-unit voltage for the selected model behavior. |
| `Vminpu` | float | &mdash; | Minimum per-unit voltage for the selected model behavior. |
| `yearly` | string | dispatch | Name of the yearly operating shape. |

## StorageController

| Property | Type | Default | Description |
|---|---|---|---|
| `%kWBand` | float | 2% | Percentage-valued native OpenDSS StorageController property. |
| `%Participation` | float | &mdash; | Percentage-valued native OpenDSS StorageController property. |
| `%RateCharge` | float | &mdash; | Percentage-valued native OpenDSS StorageController property. |
| `%Ratekvar` | float | &mdash; | Percentage-valued native OpenDSS StorageController property. |
| `%RatekW` | float | &mdash; | Percentage-valued native OpenDSS StorageController property. |
| `%Reserve` | string | &mdash; | Percentage-valued native OpenDSS StorageController property. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `Daily` | string | &mdash; | Name of the daily operating shape. |
| `Duty` | string | &mdash; | Name of the duty-cycle operating shape. |
| `Element` | string | &mdash; | Full OpenDSS name of the monitored or controlled element. |
| `ElementList` | array | &mdash; | Array-valued native OpenDSS StorageController property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `EventLog` | string | No | Native OpenDSS StorageController property. Choices: `Yes/True`, `No/False`. |
| `InhibitTime` | float | 5 | Native OpenDSS StorageController property. |
| `kWActual` | float | &mdash; | Native OpenDSS StorageController property. |
| `kWhActual` | string | &mdash; | Native OpenDSS StorageController property. |
| `kWhTotal` | string | &mdash; | Native OpenDSS StorageController property. |
| `kWneed` | float | &mdash; | Native OpenDSS StorageController property. |
| `kWTarget` | float | &mdash; | Native OpenDSS StorageController property. |
| `kWThreshold` | float | to | Native OpenDSS StorageController property. |
| `kWTotal` | float | &mdash; | Native OpenDSS StorageController property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `ModeCharge` | float | &mdash; | Native OpenDSS StorageController property. Choices: `Loadshape`, `Time`. |
| `ModeDischarge` | float | &mdash; | Native OpenDSS StorageController property. Choices: `PeakShave`, `Follow`, `Support`, `Loadshape`, `Time`, `Schedule`. |
| `PFBand` | float | 0.04 | Native OpenDSS StorageController property. |
| `PFTarget` | float | 0.96 | Native OpenDSS StorageController property. |
| `Tdn` | string | 0.25 | Native OpenDSS StorageController property. |
| `Terminal` | int | 1 | Terminal number on the monitored or controlled element. |
| `TFlat` | string | 2.0 | Native OpenDSS StorageController property. |
| `TimeChargeTrigger` | float | time | Native OpenDSS StorageController property. |
| `TimeDischargeTrigger` | float | time | Native OpenDSS StorageController property. |
| `Tup` | string | 0.25 | Native OpenDSS StorageController property. |
| `VarDispatch` | string | No | Native OpenDSS StorageController property. Choices: `Yes/True`, `No/False`. |
| `Weights` | array | to | Array-valued native OpenDSS StorageController property. |
| `Yearly` | string | &mdash; | Name of the yearly operating shape. |

## SwtControl

| Property | Type | Default | Description |
|---|---|---|---|
| `Action` | float | &mdash; | Immediate action requested from the OpenDSS object. Choices: `Open`, `Close`. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `Delay` | float | to | Control operating delay in seconds. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `Lock` | bool | &mdash; | Native OpenDSS SwtControl property. Choices: `Yes`, `No`. |
| `Normal` | string | to | Native OpenDSS SwtControl property. |
| `Reset` | bool | &mdash; | Native OpenDSS SwtControl property. Choices: `Yes`, `No`. |
| `State` | string | &mdash; | Storage operating state. |
| `SwitchedObj` | string | &mdash; | Native OpenDSS SwtControl property. |
| `SwitchedTerm` | int | 1 | Native OpenDSS SwtControl property. |

## TCC_Curve

| Property | Type | Default | Description |
|---|---|---|---|
| `C_array` | array | &mdash; | Array-valued native OpenDSS TCC_Curve property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `npts` | array | &mdash; | Number of data points in the object. |
| `T_array` | array | &mdash; | Array-valued native OpenDSS TCC_Curve property. |

## TSData

| Property | Type | Default | Description |
|---|---|---|---|
| `DiaCable` | string | &mdash; | Native OpenDSS TSData property. |
| `DiaIns` | string | &mdash; | Native OpenDSS TSData property. |
| `diam` | string | &mdash; | Native OpenDSS TSData property. |
| `DiaShield` | string | &mdash; | Native OpenDSS TSData property. |
| `emergamps` | float | to | Emergency current rating in amperes. |
| `EpsR` | string | 2.3 | Native OpenDSS TSData property. |
| `GMRac` | string | to | Native OpenDSS TSData property. |
| `GMRunits` | string | none | Native OpenDSS TSData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |
| `InsLayer` | string | &mdash; | Native OpenDSS TSData property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `normamps` | float | to | Normal continuous-current rating in amperes. |
| `Rac` | float | to | Native OpenDSS TSData property. |
| `radius` | string | to | Native OpenDSS TSData property. |
| `radunits` | string | none | Native OpenDSS TSData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |
| `Rdc` | float | to | Native OpenDSS TSData property. |
| `Runits` | float | none | Native OpenDSS TSData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |
| `TapeLap` | float | 20.0 | Native OpenDSS TSData property. |
| `TapeLayer` | string | &mdash; | Native OpenDSS TSData property. |

## TShape

| Property | Type | Default | Description |
|---|---|---|---|
| `action` | string | &mdash; | Immediate action requested from the OpenDSS object. Choices: `DblSave`, `SngSave`. |
| `csvfile` | int | &mdash; | Native OpenDSS TShape property. |
| `dblfile` | int | &mdash; | Native OpenDSS TShape property. |
| `hour` | array | &mdash; | Array of time values. |
| `interval` | float | &mdash; | Time interval between shape points. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `mean` | float | &mdash; | Native OpenDSS TShape property. |
| `minterval` | string | &mdash; | Native OpenDSS TShape property. |
| `npts` | int | &mdash; | Number of data points in the object. |
| `sinterval` | float | &mdash; | Native OpenDSS TShape property. |
| `sngfile` | int | &mdash; | Native OpenDSS TShape property. |
| `stddev` | float | &mdash; | Native OpenDSS TShape property. |
| `temp` | array | &mdash; | Array-valued native OpenDSS TShape property. |

## Transformer

| Property | Type | Default | Description |
|---|---|---|---|
| `%imag` | float | 0.0 | Percentage-valued native OpenDSS Transformer property. |
| `%loadloss` | float | &mdash; | Percentage-valued native OpenDSS Transformer property. |
| `%noloadloss` | float | 0 | Percentage-valued native OpenDSS Transformer property. |
| `%R` | float | &mdash; | Percent resistance for the selected transformer winding. |
| `%Rs` | array | &mdash; | Ordered percent resistances for transformer windings. |
| `bank` | string | &mdash; | Native OpenDSS Transformer property. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus` | string | &mdash; | Bus assignment for the active terminal or winding. |
| `buses` | array | &mdash; | Ordered bus assignments for all terminals or windings. |
| `conn` | string | is | Electrical connection type, such as wye or delta. |
| `conns` | array | &mdash; | Ordered connection types for transformer windings. |
| `emergamps` | string | &mdash; | Emergency current rating in amperes. |
| `emerghkVA` | float | to | Native OpenDSS Transformer property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `faultrate` | string | &mdash; | Native OpenDSS Transformer property. |
| `flrise` | string | 65 | Native OpenDSS Transformer property. |
| `hsrise` | string | 15 | Native OpenDSS Transformer property. |
| `kV` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kVA` | float | ed | Apparent-power rating in kilovolt-amperes. |
| `kVAs` | array | &mdash; | Ordered apparent-power ratings for transformer windings. |
| `kVs` | array | &mdash; | Ordered nominal voltage ratings for transformer windings. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `m` | string | &mdash; | Native OpenDSS Transformer property. |
| `MaxTap` | string | 1.10 | Maximum per-unit transformer tap. |
| `MinTap` | string | 0.90 | Minimum per-unit transformer tap. |
| `n` | string | &mdash; | Native OpenDSS Transformer property. |
| `normamps` | string | &mdash; | Normal continuous-current rating in amperes. |
| `normhkVA` | float | to | Native OpenDSS Transformer property. |
| `NumTaps` | int | 32 | Number of tap steps between minimum and maximum tap. |
| `pctperm` | float | &mdash; | Native OpenDSS Transformer property. |
| `phases` | int | 3 | Number of electrical phases represented by the element. |
| `ppm_antifloat` | float | 1 | Native OpenDSS Transformer property. |
| `repair` | float | &mdash; | Native OpenDSS Transformer property. |
| `Rneut` | float | &mdash; | Native OpenDSS Transformer property. |
| `sub` | bool | No | Native OpenDSS Transformer property. Choices: `Yes`, `No`. |
| `subname` | string | null | Native OpenDSS Transformer property. |
| `tap` | string | &mdash; | Per-unit tap setting for the selected winding. |
| `taps` | array | &mdash; | Array-valued native OpenDSS Transformer property. |
| `thermal` | float | &mdash; | Native OpenDSS Transformer property. |
| `wdg` | array | &mdash; | Selects the transformer winding affected by subsequent properties. |
| `windings` | int | 2 | Number of transformer windings. |
| `X12` | float | &mdash; | Native OpenDSS Transformer property. |
| `X13` | float | &mdash; | Native OpenDSS Transformer property. |
| `X23` | float | &mdash; | Native OpenDSS Transformer property. |
| `XfmrCode` | string | &mdash; | Native OpenDSS Transformer property. |
| `Xhl` | float | &mdash; | Transformer high-to-low winding reactance in percent. |
| `Xht` | float | &mdash; | Transformer high-to-tertiary winding reactance in percent. |
| `Xlt` | float | &mdash; | Transformer low-to-tertiary winding reactance in percent. |
| `Xneut` | float | &mdash; | Native OpenDSS Transformer property. |
| `XRConst` | bool | NO | Native OpenDSS Transformer property. Choices: `Yes`, `No`. |
| `Xscarray` | array | &mdash; | Array-valued native OpenDSS Transformer property. |

## UPFC

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `bus2` | string | &mdash; | Second terminal bus, optionally including explicit node numbers. |
| `CLimit` | float | 265 | Native OpenDSS UPFC property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `frequency` | float | to | Operating frequency in hertz. |
| `kvarLimit` | float | &mdash; | Native OpenDSS UPFC property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `LossCurve` | array | &mdash; | Array-valued native OpenDSS UPFC property. |
| `Mode` | float | &mdash; | OpenDSS operating or measurement mode. |
| `pf` | float | &mdash; | Power-factor setting. |
| `phases` | int | to | Number of electrical phases represented by the element. |
| `refkv` | string | &mdash; | Native OpenDSS UPFC property. |
| `refkv2` | string | &mdash; | Native OpenDSS UPFC property. |
| `spectrum` | string | is | Name of the harmonic spectrum. |
| `Tol1` | float | 2% | Native OpenDSS UPFC property. |
| `VHLimit` | float | 300 | Native OpenDSS UPFC property. |
| `VLLimit` | float | 125 | Native OpenDSS UPFC property. |
| `VpqMax` | string | &mdash; | Native OpenDSS UPFC property. |
| `Xs` | float | 0.7540 | Native OpenDSS UPFC property. |

## UPFCControl

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `Element` | string | &mdash; | Full OpenDSS name of the monitored or controlled element. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `GenList` | array | &mdash; | Array-valued native OpenDSS UPFCControl property. |
| `kvarlimit` | float | &mdash; | Native OpenDSS UPFCControl property. |
| `kWBand` | float | &mdash; | Native OpenDSS UPFCControl property. |
| `kWLimit` | float | &mdash; | Native OpenDSS UPFCControl property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `Terminal` | int | 1 | Terminal number on the monitored or controlled element. |

## VCCS

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `bp1` | string | &mdash; | Native OpenDSS VCCS property. |
| `bp2` | string | &mdash; | Native OpenDSS VCCS property. |
| `bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `filter` | string | &mdash; | Native OpenDSS VCCS property. |
| `fsample` | float | &mdash; | Native OpenDSS VCCS property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `phases` | int | to | Number of electrical phases represented by the element. |
| `ppct` | float | &mdash; | Native OpenDSS VCCS property. |
| `prated` | string | &mdash; | Native OpenDSS VCCS property. |
| `spectrum` | string | is | Name of the harmonic spectrum. |
| `vrated` | string | &mdash; | Native OpenDSS VCCS property. |

## VSConverter

| Property | Type | Default | Description |
|---|---|---|---|
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `Bus1` | string | &mdash; | First terminal bus, optionally including explicit node numbers. |
| `d0` | float | 0 | Native OpenDSS VSConverter property. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `Iacmax` | float | 2 | Native OpenDSS VSConverter property. |
| `Idcmax` | float | 2 | Native OpenDSS VSConverter property. |
| `kVac` | float | &mdash; | Native OpenDSS VSConverter property. |
| `kVdc` | float | &mdash; | Native OpenDSS VSConverter property. |
| `kW` | float | &mdash; | Active-power setting in kilowatts. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `m0` | int | 0.5 | Native OpenDSS VSConverter property. |
| `Mmax` | int | 0.9 | Native OpenDSS VSConverter property. |
| `Mmin` | int | 0.1 | Native OpenDSS VSConverter property. |
| `Ndc` | int | 1 | Native OpenDSS VSConverter property. |
| `Pacref` | string | 0 | Native OpenDSS VSConverter property. |
| `phases` | int | 4 | Number of electrical phases represented by the element. |
| `Qacref` | string | 0 | Native OpenDSS VSConverter property. |
| `Rac` | float | 0 | Native OpenDSS VSConverter property. |
| `spectrum` | string | &mdash; | Name of the harmonic spectrum. |
| `Vacref` | string | 0 | Native OpenDSS VSConverter property. |
| `Vdcref` | string | 0 | Native OpenDSS VSConverter property. |
| `VscMode` | string | Fixed | Native OpenDSS VSConverter property. |
| `Xac` | float | 0 | Native OpenDSS VSConverter property. |

## Vsource

| Property | Type | Default | Description |
|---|---|---|---|
| `angle` | float | &mdash; | Source or phasor angle in degrees. |
| `basefreq` | float | &mdash; | Base frequency used for ratings and frequency scaling. |
| `basekv` | float | &mdash; | Source base voltage in kilovolts. |
| `baseMVA` | float | value | Native OpenDSS Vsource property. |
| `bus1` | string | to | First terminal bus, optionally including explicit node numbers. |
| `bus2` | string | Bus1.0.0.0 | Second terminal bus, optionally including explicit node numbers. |
| `Daily` | float | no | Name of the daily operating shape. |
| `Duty` | float | to | Name of the duty-cycle operating shape. |
| `enabled` | bool | &mdash; | Enables or disables the OpenDSS object. Choices: `Yes`, `No or True`, `False`. |
| `frequency` | float | to | Operating frequency in hertz. |
| `Isc1` | float | 10500 | Native OpenDSS Vsource property. |
| `Isc3` | float | 10000 | Native OpenDSS Vsource property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `MVAsc1` | float | &mdash; | Single-phase short-circuit strength in MVA. |
| `MVAsc3` | float | &mdash; | Three-phase short-circuit strength in MVA. |
| `phases` | int | to | Number of electrical phases represented by the element. |
| `pu` | float | &mdash; | Per-unit voltage magnitude. |
| `puZ0` | array | &mdash; | Array-valued native OpenDSS Vsource property. |
| `puZ1` | array | &mdash; | Array-valued native OpenDSS Vsource property. |
| `puZ2` | array | &mdash; | Array-valued native OpenDSS Vsource property. |
| `R0` | float | 1.9 | Zero-sequence resistance. |
| `R1` | float | 1.65 | Positive-sequence resistance. |
| `ScanType` | float | positive | Native OpenDSS Vsource property. Choices: `pos`, `zero`, `none`. |
| `Sequence` | string | positive | Native OpenDSS Vsource property. Choices: `pos`, `neg`, `zero`. |
| `spectrum` | string | is | Name of the harmonic spectrum. |
| `X0` | float | 5.7 | Zero-sequence reactance. |
| `x0r0` | float | &mdash; | Native OpenDSS Vsource property. |
| `X1` | float | 6.6 | Positive-sequence reactance. |
| `x1r1` | float | &mdash; | Native OpenDSS Vsource property. |
| `Yearly` | float | no | Name of the yearly operating shape. |
| `Z0` | array | to | Array-valued native OpenDSS Vsource property. |
| `Z1` | array | &mdash; | Array-valued native OpenDSS Vsource property. |
| `Z2` | array | to | Array-valued native OpenDSS Vsource property. |

## WireData

| Property | Type | Default | Description |
|---|---|---|---|
| `diam` | string | &mdash; | Native OpenDSS WireData property. |
| `emergamps` | float | to | Emergency current rating in amperes. |
| `GMRac` | string | to | Native OpenDSS WireData property. |
| `GMRunits` | string | none | Native OpenDSS WireData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `normamps` | float | to | Normal continuous-current rating in amperes. |
| `Rac` | float | to | Native OpenDSS WireData property. |
| `radius` | string | to | Native OpenDSS WireData property. |
| `radunits` | string | none | Native OpenDSS WireData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |
| `Rdc` | float | to | Native OpenDSS WireData property. |
| `Runits` | float | none | Native OpenDSS WireData property. Choices: `mi`, `kft`, `km`, `m`, `Ft`, `in`, `cm`, `mm`. |

## XYCurve

| Property | Type | Default | Description |
|---|---|---|---|
| `csvfile` | int | &mdash; | Native OpenDSS XYCurve property. |
| `dblfile` | int | &mdash; | Native OpenDSS XYCurve property. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `npts` | int | &mdash; | Number of data points in the object. |
| `Points` | array | &mdash; | Array-valued native OpenDSS XYCurve property. |
| `sngfile` | int | &mdash; | Native OpenDSS XYCurve property. |
| `x` | float | &mdash; | Native OpenDSS XYCurve property. |
| `Xarray` | array | &mdash; | Array-valued native OpenDSS XYCurve property. |
| `Xscale` | array | &mdash; | Array-valued native OpenDSS XYCurve property. |
| `Xshift` | array | &mdash; | Array-valued native OpenDSS XYCurve property. |
| `y` | float | &mdash; | Native OpenDSS XYCurve property. |
| `Yarray` | array | &mdash; | Array-valued native OpenDSS XYCurve property. |
| `Yscale` | array | &mdash; | Array-valued native OpenDSS XYCurve property. |
| `Yshift` | array | &mdash; | Array-valued native OpenDSS XYCurve property. |

## XfmrCode

| Property | Type | Default | Description |
|---|---|---|---|
| `%imag` | float | 0.0 | Percentage-valued native OpenDSS XfmrCode property. |
| `%loadloss` | float | &mdash; | Percentage-valued native OpenDSS XfmrCode property. |
| `%noloadloss` | float | 0 | Percentage-valued native OpenDSS XfmrCode property. |
| `%R` | float | &mdash; | Percent resistance for the selected transformer winding. |
| `%Rs` | array | &mdash; | Ordered percent resistances for transformer windings. |
| `conn` | string | is | Electrical connection type, such as wye or delta. |
| `conns` | array | &mdash; | Ordered connection types for transformer windings. |
| `emerghkVA` | float | to | Native OpenDSS XfmrCode property. |
| `flrise` | string | 65 | Native OpenDSS XfmrCode property. |
| `hsrise` | string | 15 | Native OpenDSS XfmrCode property. |
| `kV` | float | &mdash; | Nominal voltage rating in kilovolts. |
| `kVA` | float | ed | Apparent-power rating in kilovolt-amperes. |
| `kVAs` | array | &mdash; | Ordered apparent-power ratings for transformer windings. |
| `kVs` | array | &mdash; | Ordered nominal voltage ratings for transformer windings. |
| `like` | string | &mdash; | Copies properties from another object of the same class. |
| `m` | string | &mdash; | Native OpenDSS XfmrCode property. |
| `MaxTap` | string | 1.10 | Maximum per-unit transformer tap. |
| `MinTap` | string | 0.90 | Minimum per-unit transformer tap. |
| `n` | string | &mdash; | Native OpenDSS XfmrCode property. |
| `normhkVA` | float | to | Native OpenDSS XfmrCode property. |
| `NumTaps` | int | 32 | Number of tap steps between minimum and maximum tap. |
| `phases` | int | 3 | Number of electrical phases represented by the element. |
| `ppm_antifloat` | float | 1 | Native OpenDSS XfmrCode property. |
| `Rneut` | float | &mdash; | Native OpenDSS XfmrCode property. |
| `tap` | string | &mdash; | Per-unit tap setting for the selected winding. |
| `taps` | array | &mdash; | Array-valued native OpenDSS XfmrCode property. |
| `thermal` | float | &mdash; | Native OpenDSS XfmrCode property. |
| `wdg` | array | &mdash; | Selects the transformer winding affected by subsequent properties. |
| `windings` | int | 2 | Number of transformer windings. |
| `X12` | float | &mdash; | Native OpenDSS XfmrCode property. |
| `X13` | float | &mdash; | Native OpenDSS XfmrCode property. |
| `X23` | float | &mdash; | Native OpenDSS XfmrCode property. |
| `Xhl` | float | &mdash; | Transformer high-to-low winding reactance in percent. |
| `Xht` | float | &mdash; | Transformer high-to-tertiary winding reactance in percent. |
| `Xlt` | float | &mdash; | Transformer low-to-tertiary winding reactance in percent. |
| `Xneut` | float | &mdash; | Native OpenDSS XfmrCode property. |
| `Xscarray` | array | &mdash; | Array-valued native OpenDSS XfmrCode property. |
