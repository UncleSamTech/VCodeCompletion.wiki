## Extract only the blob id and saved it to a new file

cut -d';' -f1 >> b2fsb

## Access the contents of the blob and saved them to a new file

#!/bin/bash
file="blobsonlysb2.csv"
lines=$(cat $file)
for line in $lines
do
echo $line | ~/lookup/showCnt blob 1 | cut -d\;  -f 2  | base64 -d   >> blobscontentsb2.csv
done

