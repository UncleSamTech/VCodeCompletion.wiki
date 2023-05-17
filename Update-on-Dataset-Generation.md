## Extract only the blob id and saved it to a new file

`cut -d';' -f1 | sort | uniq >> b2fsb` sb3 => (29786), sb2 => (33095)

## Access the contents of the blob and save them with their blobid to a new file

sb3_blobs contents (5280), sb2_blobs (21285) 
after unique blobs => sb2 (50) sb3 (111)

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


## Deleted all empty files in the blob contents directory that are empty

`find ./ -maxdepth 1 -type f -size 0 -delete`
sb3 => 56, sb2 => 18

## Extracted Blobids from the saved filenames

`grep -irl "\n " | cut -d "." -f 1 >> sb2actualblobs.csv`

## Used the extracted blobids to get the project names

`#!/bin/bash
file="sb3actualblobs.csv"
lines=$(cat $file)
for line in $lines
do
 echo "$line"|~/lookup/getValues b2P|cut -d ";" -f 2- | uniq|sort|uniq  >> b2psb3actual2.csv
done
`
## Used the sed command to replace the underscore with with forward slash

sb2 project count => (18) , sb3 => 56

`#!/bin/bash
file="b2psb3actual2.csv"
lines=$(cat $file)
for line in $lines
do
 echo "$line" | sed -e $'s/_/\//g' >> b2psb3underremoved.csv
done`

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