```
ncdump data.nc > dump 
egrep -n -A1 '=|:|;' dump >struct

```