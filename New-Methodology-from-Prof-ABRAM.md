## Download all blobs from WoC using b2f mapping 

`zcat /da?_data/basemaps/gz/b2fFullU*.s | fgrep .sb3 | tee sb3-blobs.txt`

**Results**

sb2 blobs => 35360, sb3 blobs =>  30725

## Get projects from the blobs

`cat sb3-blobs.txt |cut -d \; -f 1 | ~/lookup/getValues b2P | tee sb3-projects.txt`

sb3projects => 30717, sb2projects => 35250

## Extract the Project names

`cat sb2-projects.txt | cut  -d";" -f2- >> sb2-only-projects.txt`

**Results** sb2projects => 35250, sb3projects => 30717

## Sort for uniq project names

`cat sb3-only-projects.txt | cut -d\; -f 3 sb2-projects.txt   | sort -u  >>  `

## Replace underscore with forward slash

`#!/bin/bash file="b2psb3actual2.csv" lines=$(cat $file) for line in $lines do echo "$line" | sed -e $'s/_/\//g' >> b2psb3underremoved.csv done`

**Results**

sb2 (3400) , sb3(6440)

## Downloaded projects using the script below

`#!/bin/bash
INPUT="sb3projnameswithforward.csv"
while read p; do
    folder=`echo $p | cut -d\/ -f2`
    mkdir $folder
    git clone --bare https://:@github.com/$p /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/sb3projects/$folder
    cd /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/sb3projects/$folder
    mkdir /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/sb3projects/$folder/.git
    mv /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/sb3projects/$folder/*  /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/sb3projects/$folder/.git
    git config --bool core.bare false
    git reset --hard
    git branch
    cd /data/play/UncleSamTech/vscoderesearch/filesvscode
done < $INPUT`

**Results**
sb3 projects (3272), sb3 projects (2053)

## Copy over code to Cloud Storage

`gsutil -m cp -nr /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/sb2projects/ gs://scratch_buckets_emplab`

## Check the size of a directory in Linux

`du -sh sb3projects` (187GIG)

`du -sh sb2projects` (465GIG)

## Get the file Revisions
`#!/bin/bash
INPUT=/data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/sb3projectname.txt
while read p; do
    folder=`echo $p | cut -d\/ -f2`
    mkdir /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/revisions/sb3projrevisions/$folder
    cd /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/sb3projects/$folder
    branch=`git rev-parse --abbrev-ref HEAD`
    git checkout $branch
    git ls-tree -r --name-only $branch | grep -i '\.sb3$' > /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/revisions/sb3projrevisions/$folder/sb3files.txt
    INPUT2=/data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/revisions/sb3projrevisions/$folder/sb3files.txt
    while read k; do
        filename=`echo $k | sed 's/\.[^.]*$//'| sed 's/\//\_FOLDER_/g'`
        git log --follow -- "${k}" > "/data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/revisions/sb3projrevisions/${folder}/${filename}.txt"
    done < $INPUT2
    rm /data/play/UncleSamTech/vscoderesearch/filesvscode/abrams_code/revisions/sb3projrevisions/$folder/sb3files.txt
done < $INPUT`
