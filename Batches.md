The batches pages allows the creation of a new batch, and modify the properties of an existing batch.

Several authorization restrictions need to be implemented on this page:
* Only VP user role should be able to create a new batch. VP should be able to select a trainer based the degree of match 
  between the trainer's list of skills and the scope of the new batch.
* Only VP should be able to perform edits to a current batch.
* Only VP should be able to modify the start and end dates of an existing batch. The feature for modifying the start and end 
  dates is currently broken.
* Trainers should not be able to view the list of batches.

Current implementation of the page is slow in performance as can be seen from clicking the Core Curriculum drop down list.

