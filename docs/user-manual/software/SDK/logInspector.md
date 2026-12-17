# Log Inspector

## Overview

Log Inspector is an open source Python utility for viewing and scrubbing Inertial Sense data log (.dat) files.

## Getting Started

Log Inspector opens and plots [.dat PPD log files](../../logging-plotting/data_logging.md#logging-ppd-in-evaltool). Enter a working directory in the directory field of the file browser in the lower left corner, then select the folder containing the log in the directory tree. Once the log is open, use the buttons in the upper left corner to plot data sets.

![NED Map](../../images/loginspector_nedmap.png "NED Map")

## Standard Data Sets

* **POS NED Map**: INS position in the NED frame, as a map.
* **POS NED**: INS position in the NED frame.
* **POS LLA**: INS and GNSS position in LLA.
* **GPS LLA**: GNSS LLA position.
* **Vel NED**: velocity in the NED frame.
* **Vel UVW**: velocity in the body frame.
* **Attitude**: Euler angle attitude in degrees.
* **Heading**: heading from the magnetometer, INS, and RTK.
* **INS Status**: INS status flags vs. time.
* **HDW Status**: hardware status flags vs. time.

## Building

!!! note
    Log Inspector requires Python 3.

### Install the Python Package

From the Inertial Sense SDK directory, run:

```bash
cd python
pip3 install .
```

### Create a Config File

Create the following file:

```
C:\Users\[USER]\Documents\Inertial_Sense\log_inspector.yaml
```

Add contents similar to the following:

```
directory: C:\Users\<username>\Documents\Inertial_Sense\Logs\20181116_SKI\morning_run_1\back\20181116_175352
logs_directory: C:\Users\<username>\Documents\Inertial_Sense\Logs

serials: ["ALL"]
```

## Running

To run Log Inspector, open a shell in the logInspector directory and enter:

```bash
python3 logInspector.py
```

## Other Directory Contents

The *logInspector* directory also contains example implementations for working with log files directly in Python.

### logReader

This Python module loads the log file through a pybind11 interface. All data in the log is put in the `log.data` array.

### logPlotter

This Python module creates plots. To add a plot, access the data directly through the member `logReader` object.

### logInspector

A PyQt5 GUI that uses logPlotter to generate plots.
