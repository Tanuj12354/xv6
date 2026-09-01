# xv6 Operating Systems Lab Repository

This repository contains five weeks of xv6 operating systems lab work.

---

## Overview

The repository is organized by week:

- Week 1: Prime-numbered PIDs
- Week 2: CPU scheduling
- Week 3: Inter-process communication
- Week 4: Virtual memory management
- Week 5: File-system extensions

---

## Folder Structure

```text
xv6/
├── README.md
├── Week-1/
│   └── report1.pdf
├── Week-2/
│   └── report2.pdf
├── Week-3/
│   └── report3.pdf
├── Week-4/
│   ├── report4.pdf
│   └── xv6_week4.zip
└── Week-5/
    ├── report5.pdf
    ├── xv6_week5_1.zip
    └── xv6_week5_2.zip
```

---

## Assignment Summary

### Week 1 - Prime-numbered PIDs

Modified xv6's PID allocation so that newly created processes receive prime-numbered process IDs.

### Week 2 - CPU scheduling

- Implemented a priority-weighted round-robin scheduler where higher-priority processes receive more CPU time.
- Implemented a Shortest Remaining Time First scheduler that selects the process with the smallest remaining CPU burst.

### Week 3 - Inter-process communication

- Created two cooperating processes that communicate through mailboxes while reading and updating a shared-memory structure.
- Added separate shared-memory and mailbox test programs.

### Week 4 - Virtual memory management

Implemented demand paging, swap storage, and Most Recently Used page eviction.

### Week 5 - File-system extensions

Added doubly-indirect block addressing, increasing the theoretical maximum file size from approximately 268 KB to approximately 65.8 MB.

---
