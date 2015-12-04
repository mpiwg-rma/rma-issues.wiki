These are some of the comments that came up during the presentation at the July 2008 MPI Forum meeting.

Could a modification of the "scalable synchronization" model achieve the same goals? One difference is that this model allows completion in a pairwise model because of the association of sync counters with origin/target pairs.

We need some more examples that demonstrate the need for the additional flexibility.

## Other Comments

Instead of MPI_WIN_CHANGE_COMM, why not

    MPI_WIN_FREE( &win ) - called on old comm
    MPI_WIN_CREATE( new_comm, &win ) - called on new comm

(communicating the base address, size, and displacement to the new comm members if necessary)? In other words, is this a convenience routine for something that can already be done, or does this provide a new capability?
