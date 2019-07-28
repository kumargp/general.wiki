```
ncdump data.nc > dump 
egrep --color=never -A1 '=|:|;' dump >struct

https://www.unidata.ucar.edu/software/netcdf/workshops/2011/utilities/NcdumpExamples.html
```
Select nth record from data file
```
#!/bin/bash
# $1 filename
# $2 sequential number

file=$1
limit=$2
# NF-1 since last comma in each line
awk -F ',' -v limit=$limit  'BEGIN{pre=0;num=0;} {pre=num;num+=NF-1;} \
  { if(num>=limit) {print $(limit-pre) " :" pre+1 "-" num $0; exit; }}' $file
```
