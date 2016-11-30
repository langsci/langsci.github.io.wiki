This manual describes how to publish a book on the langsci.github.io. 

#prepare setup
make sure that you have the most recent version via `git pull`.  

#prepare metadata
- gather the book ID from OMP
- go to `_data/books`
- copy `000.yaml` to `$ID.yaml`, e.g. `42.yaml`
- open `$ID.yaml` and fill in the fields. 
  - for more authors, copy the author line as necessary
  - for edited volumes, move the authorline one line down, in the `editors` field
  - adjust the number of chapters as necessary (no chapters for monographs)
  - see existing yaml files for inspiration
- `git add` and `git commit` the new yaml file

This will ingest the metadata into the system without creating a catalog entry. 

#add cover
- go to `resources/img` and add the cover to this folder, giving it the name `$ID.png`, e.g. `42.png`.
- `git add` and `git commit` the new png file

#add chapters
We have to tell the system how many chapters are found in the book
- go to `chapters/`
- `bash generatechapters.sh $ID $numberofchapters`, e.g. `bash generatechapters.sh 42 10` to generate 10 chapters for book 42. 
- `git add`  and `git commit` all new chapters

#release
- go to `books`/
- `bash addbook.sh $ID $seriesacronym`, e.g. `bash addbook.sh 42 sidl`
  - this will add a catalog entry for the book
- `git add $ID.md`  and `git commit $ID.md`  

#publish
- `git push`


