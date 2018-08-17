# Reusability Torque Analysis Tool!

The purpose of the tool was to support Engineers at take de decision of Reusage of Nuts by having a graphical way of identify critical points on the measure of Torque when screwing or un screwing a nut.

The tool will received data from a Torque Tension Machine and create graphs accordingly, identifying critical points and evaluate their value.

## The CTQs

1. Extract .txt files (separated by ;)
2. Call uneven files as "Seating_Cycle #" and even files as "Unseating_ Cycle#" (# must correspond to the cycle number, i.e. file name "XXX_003.txt" will be Seating_Cyle 1, file name "XXX_024.txt" will be Unseating_Cycle 12)
3. Convert "Torque1" column from N-m to Lb-in (1 Nm = 8.8507457673787 lb-in)
4. Plot "Angle 1" (x -axis) against "Torque1" (y-axis)
5. In Seating_Cycle# :
  * Identify in plot (manually or automaticly) abrupt change in slope of "Torque 1" column.
  * Find maximum value from first "Torque 1" value and before abrupt change in slope value, call it "Installation Torque"
  * Find corresponding angle to Installation Torque
  * Find maximum value from all Torque 1 column, call it "Seating Torque"
  * Find corresponding angle to Seating Torque
6. In Unseating_Cyle# (all values will be negative due to the adquisition of data):
  * Find minimum value from all Torque 1 column, call it "Unseating Torque" and report it in absolute number (i.e. positive)
  * Find corresponding angle to Unseating Torque
  * Identify in plot (manually or automaticly) change in slope (zero or negative slope) of "Torque 1" column after unseating torque
  * Find minimum value from "Torque 1" value from the point of change in slope and 90 degrees after, call it "Breakaway Torque", report it in absolute number (i.e. positive)
  * Find corresponding angle to Breakaway Torque
  * Find minimum and maximum value between the range of 360 to 720 values in "Angle 1" column. Calculate mean from these two numbers,  call it "Prevailing Torque" and report it in absolute number (i.e. positive)
  * Find corresponding angle to Prevailing Torque  (540)
  * Find minimum value from 180 "Angle 1" to end of data, call it "Removal Torque"
  * Find corresponding angle to Removal Torque
7. Create summary table per nut as follow:
![Summary](https://github.com/abarajasmdo/r-tat/blob/master/docs/imagen1.png)
8. Create Final Summary for all 10 nuts as follow:
![Final Summary](https://github.com/abarajasmdo/r-tat/blob/master/docs/imagen2.png)
9. Export table to Excel file.

