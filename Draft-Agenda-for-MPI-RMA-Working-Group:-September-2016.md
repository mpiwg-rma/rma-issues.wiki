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
* [[Errata: MPI Active Target synchronization requirements|https://github.com/mpi-forum/mpi-issues/issues/37]]<br>The infamous 434; the todo is to draft some clarifying text.  Need to assign this task.
* [[Errata: MPI Unified window clarification|https://github.com/mpi-forum/mpi-issues/issues/38]]<br>Clarify synchronization text.
* [[Interpretation of MPI_WIN_BASE for shared memory windows|https://github.com/mpi-forum/mpi-issues/issues/39]]<br> What does MPI_WIN_BASE mean for MPI_Win_allocate_shared?  A preference was selected at a previous meeting, but next steps are needed.
* [[deprecate MPI_WIN_SYNC|https://github.com/mpi-forum/mpi-issues/issues/40]]<br>Rely on the language rather than Win_sync
* [[extend MPI_WIN_SYNC for Fortran|https://github.com/mpi-forum/mpi-issues/issues/41]]<br>An alternative to the above, intended for Fortran.
* [[advice to users about MPI shared memory and C(++)11|https://github.com/mpi-forum/mpi-issues/issues/42]]<br>As above, but targeted at C/C++ 11 users
* [[fine-grain specification of RMA op+type in window info(x|https://github.com/mpi-forum/mpi-issues/issues/46]]<br>Place holder for a proposals from the old wiki, but not yet in a form to discuss
* [[RMA sync ops with vector of windows|https://github.com/mpi-forum/mpi-issues/issues/47]]<br>Provide a way to use a single call to synchronize a vector of MPI_Win objects
* [[RMA Notification|https://github.com/mpi-forum/mpi-issues/issues/48]]<br>Add notification to passive-target
* [[Allow MPI_Win_sync outside of RMA epoch|https://github.com/mpi-forum/mpi-issues/issues/49]]<br>As it says, though the proposed text is broader and probably needs to be tightened.
* [[RMA Notification|https://github.com/mpi-forum/mpi-issues/issues/59]]<br>Mostly a duplicate to the [[RMA Notification|https://github.com/mpi-forum/mpi-issues/issues/48]] above, but with more comments
* [[Errata for Passive Target RMA on shared memory|https://github.com/mpi-forum/mpi-issues/issues/61]]<br>Clear errata on text with simple fix