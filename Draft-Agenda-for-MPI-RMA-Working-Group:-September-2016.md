## RMA Working Group

### Open Issues
Working group issues
* [[Attributes on MPI windows|https://github.com/mpiwg-rma/rma-issues/issues/1]]<br>Type of the attributes (integer, but what kind of integer)
* [[Deprecate usage of MPI_MINLOC and MPI_MAXLOC with accumulate|https://github.com/mpiwg-rma/rma-issues/issues/2]]<br>Long discussion that veered into the rationale behind the restrictions on MPI_Accumulate an friends to only allow predefined operators (including these two).

MPI Forum issues
* [[relax constraints on MPI_WIN_SHARED_QUERY|https://github.com/mpi-forum/mpi-issues/issues/23]]<br>Allow this routine to be called for any (non-Dynamic) Window in case the implementation has used shared memory.
* [[new assertions for passive-target epochs|https://github.com/mpi-forum/mpi-issues/issues/24]]<br>A collection of additional assertions to be used in the passive target case.  Consider each independently.
* [[MPI_COMM_TYPE_ADDRESS_SPACE|https://github.com/mpi-forum/mpi-issues/issues/31]]<br>New comm_split_type type for MPI processes that share an address space (not strictly RMA, but impacts RMA chapter)
* [[MPI Accumulate operation restrictions|https://github.com/mpi-forum/mpi-issues/issues/36]]<br>Provide a way to allow any combination of operations to the same location in RMA accumulate operations (possibly as the default)
* [[Errata: MPI Active Target synchronization requirements|https://github.com/mpi-forum/mpi-issues/issues/37]]
* [[Errata: MPI Unified window clarification|https://github.com/mpi-forum/mpi-issues/issues/38]]
* [[Interpretation of MPI_WIN_BASE for shared memory windows|https://github.com/mpi-forum/mpi-issues/issues/39]]
* [[deprecate MPI_WIN_SYNC|https://github.com/mpi-forum/mpi-issues/issues/40]]
* [[extend MPI_WIN_SYNC for Fortran|https://github.com/mpi-forum/mpi-issues/issues/41]]
* [[advice to users about MPI shared memory and C(++)11|https://github.com/mpi-forum/mpi-issues/issues/42]]
* [[fine-grain specification of RMA op+type in window info(x|https://github.com/mpi-forum/mpi-issues/issues/46]]
* [[RMA sync ops with vector of windows|https://github.com/mpi-forum/mpi-issues/issues/47]]
* [[RMA Notification|https://github.com/mpi-forum/mpi-issues/issues/48]]
* [[Allow MPI_Win_sync outside of RMA epoch|https://github.com/mpi-forum/mpi-issues/issues/49]]
* [[RMA Notification|https://github.com/mpi-forum/mpi-issues/issues/59]]
* [[Errata for Passive Target RMA on shared memory|https://github.com/mpi-forum/mpi-issues/issues/61]]