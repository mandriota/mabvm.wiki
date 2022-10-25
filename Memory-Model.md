Its memory designed as a linear array divided in 4KiB blocks where each block has own mutex.
When some subject write to not self memory, there must be locked mutex.