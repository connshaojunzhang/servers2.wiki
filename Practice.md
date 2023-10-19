### 1. Copy files/directories to/from a remote location.
* a. copy files from a remote server to locate
* `scp username@IP_of_server:/path/of/yourfile /path/of/your/folder/to/put/yourfile` (may need your password)
* b. copy files from local mechian to server
* `scp path/of/yourfile username@IP_of_server:/path/of/folder/to/put/yourfile` (may need your password)
* c. for directory
`scp -r ........`

### 2. Calculate how many columns are there in a table and print the result and the third column of the table into a local text file.

* `cat myfile | awk 'NR==1{print NF,}' >> report.txt`

### 3.Print the odd lines that contain a string pattern “those” of a text file into another local text file.
* `awk 'NR%2==0' myfile | grep those >> report.txt` or
* `sed -n '2~2p' myfile | grep those >> report.txt`

### 4. Write a script that decompresses a zip file and then compresses all the containing files again except the .jpeg files.

* `zip -d file.zip &&`
* `zip -r filename.zip file/ -x "file/*.jpeg"`

### 5.Write a script that records the size (disk usage) of a growing directory and log the result every hour.

* #!/usr/bin/bash
* `while ture;do`
	`echo $(date +%F%n%T) >> logfile.log`
	`echo $(du -sh /mnt/datax) >> logfile.log #du -sh to see the usage`
	`sleep 1h #(how long time to run this loop again)`
`done`
