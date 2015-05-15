# Activity 3

In this section, we will build a simple storage manager for our littleDBMS.
Please refresh on storage techniques like heap file storage, Btree storage etc. by reading chapter on storage of records in database. 

We will be building a Heap file(unsorted) with fixed size records. 
Record size(slot size):  250 B
Page size:10 slots -> 2500B
In this design we have our entire database in a single file. In first phase we will not be having a buffer between persistent storage and our data, we will directly read from disk. But for future requirements, we will divide the file into pages and assign slots in pages. 

At this stage we will not be having a separate catalog file, we can keep this data in memory as global variables.
- next free page
- current database
- next free slot

The functions that we will be providing as part of activity are given below

**- create db file**
creates a new file in system for database

**- get new page(pagelist)**
returns a new page number;
increments nextfreepage;
adds new page to given pagelist

**- storerecord(page number, slot number, data)**
Stores the given data as record in the given slot in current database file;
returns 0 or -1 or -2 for success/failure/overflow

**- readrecord(page number, slot number, data)**
Reads a record from given slot in current database file and populates data;
returns 0 or -1 or -2 for success/failure/overflow

**- storerecordrange(page number, slot number, &number of slots, data array)**
Stores the given data as record in the given slot range in current database file;
if page over, update number of slots with no of records written;
returns 0 or -1 or -2 for success/failure/overflow

**- readrecordrange(page number, slot number, &number of slots, data array)**
Stores the given data as record in the given slot range in current database file;
if page over, update number of slots with no of records read;
returns 0 or -1 or -2 for success/failure/overfow
   

### snippet for storerecord
    //Store data into given slot
    int storerecord(int pgno, int slotno, char *temp)
    {
	    int location;
	    char buffer[SLOTSIZE];
	    location = (pgno * PGSIZE) * SLOTSIZE + slotno * SLOTSIZE;
	    //ddb is the file pointer to database file
	    fseek(ddb, location, SEEK_SET);
	    strcpy(buffer,temp);
	    fwrite(buffer,1,SLOTSIZE,ddb);
    }

**Extra**

- Create functions to delete page - you might have to introduce a free page list because deletion may not be sequential as adding pages.

- Create functions to free slots - you might have to add a bit to detect if slot is free or used. Or keep a list of free slots in each page.