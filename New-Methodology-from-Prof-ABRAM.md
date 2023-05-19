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