Here is some output of the freezer simulation with annotations pointing out some interesting aspects of the dynamics. The command line to produce this output was

    freezer -fahrenheit -format TSV -time 5d

This only shows three and a half days of simulation time, but the simulation can extend for arbitrarily long periods.

![Sample output]](https://github.com/user-attachments/assets/307fadae-a2c1-400f-a1a0-3a51c3e8004d)

The data produced is in tab-delimited form and has three fields.  Here is the beginning of the data shown above

    2015-07-01 00:00:05.000	1435734005.00	77.86
    2015-07-01 00:00:10.000	1435734010.00	75.79
    2015-07-01 00:00:15.000	1435734015.00	73.80
    2015-07-01 00:00:20.000	1435734020.00	71.87
    2015-07-01 00:00:25.000	1435734025.00	70.01
    2015-07-01 00:00:30.000	1435734030.00	68.21
    2015-07-01 00:00:35.000	1435734035.00	66.47
    2015-07-01 00:00:40.000	1435734040.00	64.78
    2015-07-01 00:00:45.000	1435734045.00	63.15
    2015-07-01 00:00:50.000	1435734050.00	61.56
    2015-07-01 00:00:55.000	1435734055.00	60.03
    2015-07-01 00:01:00.000	1435734060.00	58.54
    2015-07-01 00:01:05.000	1435734065.00	57.09
    2015-07-01 00:01:10.000	1435734070.00	55.69
    2015-07-01 00:01:15.000	1435734075.00	54.33
    2015-07-01 00:01:20.000	1435734080.00	53.00

The first column is the time expressed in ISO format with millisecond resolution, the second is a Unix-like timestamp with fractional seconds and the last column is the temperature (in Fahrenheit degrees).