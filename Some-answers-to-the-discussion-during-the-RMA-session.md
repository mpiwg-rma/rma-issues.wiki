## Comparison to MPI_Win_{post,start,complete,wait}:

The case that only 1 synchronization counter/handle is used corresponds to the MPI_Win_{post,start,complete,wait} case. However, the initial idea was to have more than 1 synchronization counter available in order to allow more flexible (overlapping) access and to (possibly) decrease the number of windows. In this approach, it is more complicated to define the time at which the update is visible in the "public window copy" and it may be more costly for an MPI implementation to perform the update of this public window copy.

## Initialization of synchronization counters:

The synchronization counter can be initialized to 0 when allocating the counter. After that, all operations (including setting the counter in init function MPI_Win_sync_object_init) can be performed as atomic additions or subtractions. For example, the init can be done by atomic add of (NEW_INIT_VALUE - OLD_INIT_VALUE). Thus, it doesn't matter that another process has already decremented the counter value.

## Bookkeeping:

The bookkeeping should be the "same" as for the current synchronization techniques. I would expect one counter per request which counts the outstanding (asynchronous) {get, put, accumulate} operations belonging to this request.
