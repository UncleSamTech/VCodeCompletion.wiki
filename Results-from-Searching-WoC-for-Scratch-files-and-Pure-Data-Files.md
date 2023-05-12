## The command for finding pure data blobs => 

zcat /da?_data/basemaps/gz/b2fFullU*.s | grep -i '\.pd$' | uniq | sort | uniq  >> pd_blobs_files.txt  => (794892)

## The command for finding max blobs => 

zcat /da?_data/basemaps/gz/b2fFullU*.s | grep -iE '\.max$|\.maxpat$' | uniq | sort | uniq >> max_blob_files.txt => (491091)

## The command for finding pure data projects => 

zcat /da?_data/basemaps/gz/c2P*U*.s | cut -d ";" -f 1-6 | grep -i "\.pd$" >>
pd_projects.txt ->   gives lots of file names but the project column is usually empty

## The command for finding max projects => 

zcat /da?_data/basemaps/gz/c2P*U*.s | cut -d ";" -f 1-6 | grep -iE '\.max$|\.maxpat$' >> max_projects.txt -> gives lots of file names but the project column is usually empty

## The command for finding scratch blobs with sb2 extension => 

zcat /da?_data/basemaps/gz/b2fFullU*.s | grep -i '\.sb2$' | uniq | sort | uniq =>
(33095)

## The command for finding scratch blobs with sb3 extension => 

zcat /da?_data/basemaps/gz/b2fFullU*.s | grep -i '\.sb3$' | uniq | sort | uniq =>
(29786)

## The command for finding scratch blobs with sprite3 extension => 

zcat /da?_data/basemaps/gz/b2fFullU*.s | grep -i '\.sprite3$' | uniq | sort | uniq =>
(803)

## The command for finding scratch projects with sb3 extension => 

zcat /da?_data/basemaps/gz/c2P*U*.s | cut -d ";" -f 1-6 | grep -i '\.sb3$'   =>
(15)

## The command for finding scratch projects with sb2 extension => 

zcat /da?_data/basemaps/gz/c2P*U*.s | cut -d ";" -f 1-6 | grep -i '\.sb2$'   =>
(7)
