Welcome to the dineroiv-segmented-lru wiki!

DineroIV Modification to Support Segmented LRU

The goal of this project is to implement Segmented LRU cache organization and replacement policy for the cache simulator DineroIV.  Work on this project is for my graduate class in computer architecture.



Use the new cache organization and replacement policy using the following DineroIV flag,

l#-Trepl s
The following trace will provide verifcation that SLRU works when compared to LRU.

2 0
2 0
2 80
2 0



./dineroIV -l1-usize 64 -l1-ubsize 16 -l1-urepl s -informat d < test_trace.txt
./dineroIV -l1-usize 64 -l1-ubsize 16 -l1-urepl l -informat d < test_trace.txt
Notes

Compiling Pin
cd source/tools/SimpleExamples

make obj-ia32/mysource.so
Compiling CacheBench
make cache-bench
Links

http://pages.cs.wisc.edu/~markhill/DineroIV/
http://icl.cs.utk.edu/projects/llcbench/cachebench.html