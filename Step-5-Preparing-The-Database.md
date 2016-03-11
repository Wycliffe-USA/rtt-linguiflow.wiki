1. Open your browser and go to <localhost:5984/_utils/>  
_**IF THIS DOESN’T OPEN THE DATABASE, SOMETHING WENT WRONG BEFORE THIS POINT**_  
1. Type `cd`  
1. Type `cd tools/`  
1. Run `bash ./getcorpora.sh /home/vagrant/`  
1. Run `bash ./en-sp-align_words.sh /home/vagrant/ /home/vagrant/tools/mgiza_configfile` (This will take ~15 minutes)  
1. Type `head -n 99 ../corpora/src_trg.dict.A3.final.part000 > ./sample_data.txt` (This shortens the processing time during development by reducing the number of records loaded into the database)  
1. Run `python ./parse_mgiza.py /home/vagrant/tools/sample_data.txt ./sample.out`  
1. Go to [Step 6](https://github.com/Wycliffe-USA/rtt-linguiflow/wiki/Step-6-Verify-the-Database-Data)