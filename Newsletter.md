This is a space to draft the Sardana newsletter.

# Version 3.0.0 (Jan20)

## Pre-scan snapshot can now be configure also from the Spock CLI using macros
Pre-scan snapshot consist of a single readout of a set of Sardana elements e.g motors or any other Tango attributes before each scan. These values are then stored in the scan file.
For very long time, the only possible way to configure the pre-scan snapshot was to use the `expconf` widget.
From now on it is also possible to do it with macros: `lssnap`, `defsnap` and `udefsnap`. Check their documentation for more details.