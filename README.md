# Memory Allocator

An attempt to understand how heap malloc and free works.

Heavily inspired by the Tsoding's "Writing my Own Malloc in C" algorithm.

Essentially we're reserving a huge chunk and then upon each allocation we add metadata about it.

Upon freeing, we're adding it in another list.

And to prevent fragmentation, if we see consecutive chunks we just merge them into one (happens upon allocation).
