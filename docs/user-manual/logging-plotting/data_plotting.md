# Plotting

## Log Inspector
[Log Inspector](../software/SDK/logInspector.md) plots Inertial Sense [PPD logs](data_logging.md#post-process-data-ppd-logging-instructions) in `.dat` format. Its source code is in the SDK and can be modified and extended.

## CLTool

The CLTool can load and replay log files. Its source code is in the SDK and can be extended to analyze log data.

- `-rp PATH`: replay the data log from the specified path
- `-rs=SPEED`: replay the data log at SPEED times real time

The following example replays data at 1x speed from the specified directory:

```bash
cltool -rp IS_logs/20180801_222310
```

The following example replays data as fast as possible in quiet mode (without printing to the screen), which is useful for reprocessing data quickly:

```bash
cltool -rp IS_logs/20180801_222310 -rs=0 -q
```

## Third-Party Software

The file types described in the [overview](overview.md#data-log-types) can be analyzed with many software packages. MATLAB, Python, and Excel are well suited to Inertial Sense data logs.

<!-- ** THIS PARAGRAPH IS COMMENTED OUT UNTIL READY TO BE IMPLEMENTED AGAIN **

### Matlab (*.dat)

To plot using matlab, open “main.m” and push run. A user interface will open asking you to, “Select Folder that contains desired (.dat) log files to be read from.” Once you select the desired folder, the data will be read from the files and plotted. If you desire to change which data types are plotted, open “plotData.m” and change the struct “plotLog.[type]” to either a 1 or 0. “main.m” only needs to be run once, after which “plotData.m” can be run multiple times.

-->
