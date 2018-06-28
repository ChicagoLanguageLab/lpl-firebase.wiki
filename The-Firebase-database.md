There are two features of the [Firebase Console](https://console.firebase.google.com) that the lab makes use of in addition to its hosting capabilities. This page concerns the [database](https://console.firebase.google.com/u/0/project/language-processing-lab/database/language-processing-lab/data).

## Overview 

The database's main function is to keep track of the Worker IDs of subjects who have completed a particular experiment or who have completed an experiment in a group of experiments that exempts them from participating in other, related experiments. It can also be used to store any other relevant data that you feel does not warrant being written to a file in the storage bucket. For example, in the Phonology Lab, the database has been used to store the order of audio tokens that were randomized on the fly on a by-subject basis.

## Editing the database

In general, you shouldn't need to do anything with the database other than confirming whether or not a Worker ID has been recorded there. However, it is easy to add and delete data to/from the database using the "+" and "x" buttons in the GUI. Should more involved cleanup of the database become necessary, this is similarly easy to do; simply click the three dots in the upper-right-hand corner of the Database and select "Export JSON" to download a JSON-formatted copy of the data. (It is a good idea to do this periodically for backup purposes.) You can then edit the file as necessary and use "Import JSON" in the same menu to import your updated data. 

***Warning: Do not do this while an experiment is in progress! You will risk loosing any data that is added to the database between exporting and re-importing the data!***