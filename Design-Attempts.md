The design attempts system was setup for two main reasons:
* To display a nice visual guide as to how far along the design creation process is.
* Store details of failed design attempts so we can retry the design creation process.

# Backend / API
* A design_attempts table in both database, stores multiple bits of useful data, including:
    * design parameters for the design attempt (json)
    * status of job
    * Failure reasons if job failed (json)
    * Design IDs for successful jobs (integer array)
    * candidate oligos: hash of Oligos Primer3 found (json)
    * candidate regions: hash of genomic regions we searched for primers in (json)
* Much of the data is stored in json type columns.
* Data is inserted via the REST API.
* When a design creation job is first submitted a design attempt record is create with the design parameters used and the status of the job set to 'pending' ( through GUI ) or 'started' ( through command line ).
* On the completion of a successul step in the design creation process the status of the design attempt is updated.
* If custom `DesignCreate::Exception` error is thrown then the status is set to 'failed' and the fail column is set to the contents of the error classes `as_hash` method which will produce a useful human readable error message.
* If any other type of error is thrown the the status is set to 'error' and the error column is filled with whatever the error string is.
* Is a design is successfully made then the status is set to 'success' and the design ids for the new designs are stored.

# Interface
The data in the design_attempts table allows us to provide some useful interfaces for the users on both WGE and LIMS2.

## Design Attempts View
* This [page](http://www.sanger.ac.uk/htgt/lims2/user/design_attempts) shows the last few design attempts made, so users can keep track of what they have done.
* You can view details of each design attempt which will show the following information:
    * type of design attempted
    * Gene targeted
    * Parameters used for design attempt.
    * Coordinates of search regions
* In addition a redo button is provided which takes you back to the interface for creating a design with the parameters used for that design attempt already filled out.
    * For failed design attempts a summary of the failuer reason is also provided to make is easier to tweak the parameters to try and get a successful design.
* For failed designs details of the failure are given.
* For successful design attempts a link to the created design is provided.

## Design Progress Bar
* A bootstrap style progress bar that fills up according the stage of the design process.
* Automatically updated by querying the status field of the design attempt, which is updated each time a step in the process in completed.
