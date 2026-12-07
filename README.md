# Concurrency problems

Three classic synchronisation problems, solved with semaphores in Java (and one in C with pthreads).
Each folder is self-contained and has its own README explaining the problem, the files and how the
solution avoids deadlock or starvation.

| Problem | What it shows | Languages |
|---|---|---|
| [dining-philosophers](dining-philosophers) | three different ways to stop a deadlock: limit the table to four, make picking up both chopsticks a critical section, and break the circular wait with odd/even ordering | Java |
| [producer-consumer](producer-consumer) | a bounded circular buffer shared by producer and consumer threads, with counting semaphores for full and empty slots and a mutex for the buffer | Java, C (pthreads) |
| [readers-writers](readers-writers) | shared data under two policies, readers first and writers first, and how each one can starve the other side | Java |

## Build and run

Every folder builds the same way:

```bash
cd dining-philosophers
javac *.java
java DiningPhilosophers1
```

The C version of the bounded buffer needs a POSIX system:

```bash
cd producer-consumer
gcc boundedbuffer.c -o boundedbuffer -lpthread
./boundedbuffer
```

## Notes

Some files are listings provided with the practicals; each folder's README says which files are
provided and which are my solutions.
