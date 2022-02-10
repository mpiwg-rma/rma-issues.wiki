# Meeting Notes

## February 10, 2022

We discussed some of the changes proposed after Dan's Semantic Terms review.

### Synchronization of MPI_Win_free 

* PR: https://github.com/mpiwg-rma/mpi-standard/pull/1
* The synchronization semantics of MPI_Win_free not only depend on whether the `no_locks` info key was set but also on whether the last call to `MPI_Win_fence` was made using `MPI_MODE_NOSUCCEED`. The PR needs updating.
* There seems to be some agreement that `MPI_Win_fence` is bad but that a collective synchronization that works with passive target would be nice to have (similar to `shmem_fence`) 

### Datatypes in RMA

* PR: https://github.com/mpiwg-rma/mpi-standard/pull/2
* The current standard expresses the RMA transfer semantics of put/get in terms of send and receive
* The PR describes the semantics in in reference to the data types chapter and spells out over- and underflow semantics. It needs the addition of the displacement unit. 
* The description in terms of send and receive might be easier to understand for MPI users as it uses familiar terms.
* We need to make sure nothing is lost in the rewrite.