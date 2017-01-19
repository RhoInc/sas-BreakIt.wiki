___
The macro has five required input values

* Data: Input dataset. The same dataset will be used in the SGPLOT call.
* Var: The variable on the axis of interest. Will be used to derive VALUES/RANGES recommendation.
* ChkPct: The requested percentage of the overall range that a gap must meet to consider the use of RANGE appropriate. The default is 0.25 (25%).
* MarPct: The requested space, as a percentage of effective range, to be added above/below RANGES values. The default is 0.10 (10%).
* MaxGap: Limits the macro in the number of gaps to be used. The default is 3, the maximum allowed in the program.

___
The macro call is as follows:
```
%Breakit (Data=,
   	  Var=,
          ChkPct= 0.25,
          MarPct= 0.10,
          MaxGap= 3);
```

___
The macro outputs will be determined entirely on the data and the user-defined percentage checks. If no gap meeting the criteria is found in the data, the macro will output the following variables:

* OvMin: The overall minimum value from the dataset.
* OvMax: The overall maximum value from the dataset.
* FigLow1: The lower limit of the graph values.
* FigUp1: The upper limit of the graph values.
* FigBy: The derived axis increment/by value.
* FigText: Text string for XAXIS/YXAXIS statement. Will take the value VALUES=(&FigLow1 to &FigUp1 by &FigBy).

___
If at least one gap meets the criteria, the macro will output the following variables:

* OvMin: The overall minimum value from the dataset.
* OvMax: The overall maximum value from the dataset.
* FigLow1: The derived lower value for the first range.
* FigUp1: The derived upper value for the first range.
* FigLow2: The derived lower value for the second range.
* FigUp2: The derived upper value for the second range.
* FigLow3, FigUp3, FigLow4, FigUp4 are created if 2 or 3 gaps meet criteria.
* FigText: Takes the value RANGES=(&FigLow1-&FigUp1 &FigLow2-&FigUp2) for data with one gap. &FigLow3-&FigUp3 and &FigLow4-&FigUp4 are included if 2 or 3 gaps meet criteria.



