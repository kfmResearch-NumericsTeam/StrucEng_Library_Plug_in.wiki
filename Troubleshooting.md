## AttributeError: 'NoneType' object has no attribute 'Id'
This is a bug from Rhino side,  whenever a user re-open another 3dm file, All Python Command Plugins including RV2 start to disfunction. So if you need to open a new file, you will have to always restart Rhino first. [Source](https://web.archive.org/web/20220718101958/https://blockresearchgroup.gitbook.io/rv2/documentation/known-issues).

## Abaqus fails with an error
```
  ***** Abaqus input file generated: C:\Temp\Rahmen.inp *****

  Abaqus License Manager checked out the following license:
  "cae_teaching" from Flexnet server lic-abaqus-teaching.ethz.ch
  <399 out of 400 licenses remain available>.

  ***** Analysis failed *****
  Abaqus Error: cae exited with an error.
```
In order to troubleshoot, inspect files C:\Temp\Rahmen\\{Rahmen.txt, abaqus.rpy, abaqus.rphy.1}.

## Abaqus Error: The number of cpus (4) exceeds the number of cpus available (3) (in abaqus.rpy.1)
Run compas_fea with cpus=1 to only use one CPU.
```
mdl.analyse_and_extract(software='abaqus', fields=[ 'r'], cpus=1)
```

## Executing Model leads to KeyError: step_1
```
Traceback: 
Traceback (most recent call last):
  File "C:\Users\Andrin\AppData\Local\Temp\c81c5a72-0534-450e-9718-25b8ba780c6f.py", line 99, in <module>
    rhino.plot_data(mdl, step='step_1', field='cmx', cbar_size=1)
  File "C:\Users\Andrin\AppData\Roaming\McNeel\Rhinoceros\7.0\scripts\compas_fea\cad\rhino.py", line 909, in plot_data
    nodal_data = structure.results[step]['nodal']
KeyError: step_1
```
Are the Analysis Steps valid for the nodes in the step? E.g. Running reaction forces analysis on a step which contains walls and a deck, and not on a pinned nset.