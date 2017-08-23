#### printing large numbers with awk 
awk's `printf` routine has %i for integers but it won't print anything longer than INTEGER.MAX_VALUE. So here is the trick. Use `print` but set its format. 
```
awk 'BEGIN {OFMT = "%.0f"} {i=i+$1;j=j+($3*$1);} END {print i; print j}' md5sums 
```
reference: https://fordodone.com/2013/05/27/printing-large-integers-with-awk/