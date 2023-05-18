## Extract only the blob id and saved it to a new file

`cut b2fsb3.csv -d";" -f1 | sort | uniq > blobsb3uniq.csv` sb3 => (21702), sb2 => (21285)

## Access the contents of the blob and save them with their blobid to a new file

sb3_blobs contents (21702), sb2_blobs (21285) 


`#!/bin/bash`
`INPUT="uniqsb3blobid.csv"`
`OLDIFS=$IFS`
`IFS=','`
`[ ! -f $iINPUT ] && { echo "$INPUT file not found"; exit 99; }`
`while read p; do`
    `cd sb3blobs`
    `echo "$p"|~/lookup/showCnt blob 1 | cut -d\; -f 2 | base64 -d >> $p.txt`
    `cd ../`
`done < $INPUT`
`IFS=$OLDIFS`
## Check for empty blobs
`find -type f -empty | wc -l`

sb2 empty blobs => 21235, sb3 empty blobs => 21591

## Used the extracted blobids to get the project names

`#!/bin/bash
file="sb3actualblobs.csv"
lines=$(cat $file)
for line in $lines
do
 echo "$line"|~/lookup/getValues b2P|cut -d ";" -f 2- | uniq|sort|uniq  >> b2psb3actual2.csv
done
`
**Results** => sb2projectnames => 21235 , sb3projectnames => 21694
## Used the sed command to replace the underscore with with forward slash

`#!/bin/bash
file="b2psb3actual2.csv"
lines=$(cat $file)
for line in $lines
do
 echo "$line" | sed -e $'s/_/\//g' >> b2psb3underremoved.csv
done`

**Results** => sb2projectnames => 21234 , sb3projectnames => 21693

## Used the sed command to remove semicolon and move project names to new lines

`#!/bin/bash
file="b2psb3projectnamesunderremoved.csv"
lines=$(cat $file)
for line in $lines
do
 echo "$line" | sed -e $'s/;/\\n/g' >> b2psb3projectnamesnewlineadded.csv
done`

**Results** => sb2projectnames (4950890) , sb3projectnames (6338593)

## Downloaded the projects from Github
 
`#!/bin/bash
INPUT="b2psb3underremovedcopy.csv"
while read p; do
    folder=`echo $p | cut -d\/ -f2`
    echo "$folder"
    mkdir $folder
    git clone --bare https://:@github.com/$p /data/play/UncleSamTech/vscoderesearch/filesvscode/uniqblobs/sb3scratchprojects/$folder
    cd /data/play/UncleSamTech/vscoderesearch/filesvscode/uniqblobs/sb3scratchprojects/$folder
    mkdir /data/play/UncleSamTech/vscoderesearch/filesvscode/uniqblobs/sb3scratchprojects/$folder/.git
    mv /data/play/UncleSamTech/vscoderesearch/filesvscode/uniqblobs/sb3scratchprojects/$folder/*  /data/play/UncleSamTech/vscoderesearch/filesvscode/uniqblobs/sb3scratchprojects/$folder/.git
    git config --bool core.bare false
    git reset --hard
    git branch
    cd /data/play/UncleSamTech/vscoderesearch
done < $INPUT`

sb3 projects (10), sb2 projects (6)