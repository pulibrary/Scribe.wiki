# Instructions for adding content to Transcription Interface

## Step 1:
```
git clone https://github.com/pulibrary/Scripto.git
cd Scripto
```

## Step 2:
### For Finding Aids (PULFA) content:
```
 ruby pulfa_to_csv.rb {collectionID}/{componentID} 
```
For example, the following could be given as an argument to the ruby script: C1452/c0000002

This can be copied and pasted from the Finding Aids component URL: http://findingaids.princeton.edu/collections/C1452/c0000002

### For Digital Library (PUDL) content:
```
 ruby pudl_to_csv.rb {objectID}
```
For example, the following could be given as an argument to the ruby script: nz8060449

As with the Finding Aids example above, the Object ID is found in the PUDL item URL: http://pudl.princeton.edu/objects/nz8060449

## Step 3:
Running the above should have generated two CSV files with filenames that correspond to the item ids in your local Scripto directory.  Upload the Item file first to the following URL (dev server given for testing purposes), selecting the Item option:
http://libphp-dev.princeton.edu/scribe/admin/csv-import

Then upload the Files CSV file to the same form (selecting the File option).

## Step 4: 
The files should be imported, but they will show up out of order.  To rectify this, you must log into the server and run the following script using the Omeka ItemID and ElementID as the arguments:
```
cd /my_omeka_install_path/plugins/Scripto/
php update_order.php {itemID} {elementID}
```
To obtain the ItemID, you can grab it from the Omeka URL (public or admin). For example, the following would have an ItemID of 38: http://transcribe.princeton.edu/items/show/38

To obtain the ElementID, you must look in the database like this:
```
mysql -u my_omeka_db_user -p
#Enter password
use my_omeka_db;
select id from elements where name='Weight';
```
The number returned by that query is the ElementID you want to use.  Unless the database changes, the ElementID will be consistent for all items on this server.  This lookup only needs to be done once.

