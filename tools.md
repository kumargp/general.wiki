```
ncdump data.nc > dump 
egrep -n -A1 '=|:|;' dump >struct

https://www.unidata.ucar.edu/software/netcdf/workshops/2011/utilities/NcdumpExamples.html
```