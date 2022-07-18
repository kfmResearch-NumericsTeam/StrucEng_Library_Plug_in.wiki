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
Run compas_fea with license=student to only use one CPU.
```
mdl.analyse_and_extract(software='abaqus', fields=[ 'r'], license='student')
```