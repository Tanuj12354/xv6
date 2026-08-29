# xv6

## Week 1 - Prime-numbered PIDs

Modified xv6's PID allocation so that newly created processes receive prime-numbered process IDs.

## Week 2 - CPU scheduling

- Implemented a priority-weighted round-robin scheduler where higher-priority processes receive more CPU time.
- Implemented a Shortest Remaining Time First scheduler that selects the process with the smallest remaining CPU burst.

## Week 3 - Inter-process communication

- Created two cooperating processes that communicate through mailboxes while reading and updating a shared-memory structure.
- Added separate shared-memory and mailbox test programs.

## Week 4 - Virtual memory management

Implemented demand paging, swap storage, and Most Recently Used page eviction.

## Week 5 - File-system extensions

Added doubly-indirect block addressing, increasing the theoretical maximum file size from approximately 268 KB to approximately 65.8 MB.
