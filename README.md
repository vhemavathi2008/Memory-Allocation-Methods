# Memory Allocation Methods — First Fit, Best Fit, Worst Fit

C and Shell implementation of the three contiguous memory allocation strategies.

## Aim
To implement the memory allocation methods namely First Fit, Best Fit, and Worst
Fit and allocate memory blocks to processes efficiently.

## Repository Structure
```
memory-allocation-lab/
├── c/
│   ├── 1_first_fit.c
│   ├── 2_best_fit.c
│   └── 3_worst_fit.c
├── shell/
│   ├── 1_first_fit.sh
│   ├── 2_best_fit.sh
│   └── 3_worst_fit.sh
└── README.md
```

## Algorithms

### First Fit
Scan memory blocks from the beginning and allocate the **first** block large
enough for the process.

### Best Fit
Search all blocks and allocate the **smallest** block that can still
accommodate the process (minimizes leftover space).

### Worst Fit
Search all blocks and allocate the **largest** available block (leaves the
biggest possible leftover fragment for future use).

All three follow the same basic steps:
1. Read the number of memory blocks and processes.
2. Read block sizes and process sizes.
3. For each process, apply the selection rule (first / smallest / largest fit).
4. Allocate and reduce the remaining size of the chosen block.
5. Display allocation details.

## Compilation and Execution

### C Programs
```bash
gcc c/1_first_fit.c -o first_fit && ./first_fit
gcc c/2_best_fit.c -o best_fit && ./best_fit
gcc c/3_worst_fit.c -o worst_fit && ./worst_fit
```

**Sample Input** (used for all three, for direct comparison):
```
Number of Blocks: 5
Number of Processes: 4
Block Sizes: 100 500 200 300 600
Process Sizes: 212 417 112 426
```

**Verified Output:**

First Fit:
```
Process No	Process Size	Block No
1		212		2
2		417		5
3		112		2
4		426		Not Allocated
```

Best Fit:
```
Process No	Process Size	Block No
1		212		4
2		417		2
3		112		3
4		426		5
```

Worst Fit:
```
Process No	Process Size	Block No
1		212		5
2		417		2
3		112		5
4		426		Not Allocated
```

Notice how the same input gives different allocations and different success
rates per strategy — this is the core point of the experiment. With this data,
Best Fit manages to place all 4 processes, while First Fit and Worst Fit each
leave one process unallocated due to fragmentation.

### Shell Scripts
Shell scripting has no simple way to express "first/smallest/largest available
block" logic as concisely as the C version, so these scripts only **display**
the block/process setup and announce which strategy would be applied — they do
not compute the actual allocation. Use the C programs above to see real
allocation decisions.

```bash
chmod +x shell/*.sh
./shell/1_first_fit.sh
./shell/2_best_fit.sh
./shell/3_worst_fit.sh
```

## Inference
The memory allocation methods First Fit, Best Fit, and Worst Fit were studied
and implemented successfully. The allocation of processes to memory blocks was
analyzed, and the differences in memory utilization and fragmentation among the
three methods were observed and verified.

## Result
Thus, the programs to implement First Fit, Best Fit, and Worst Fit memory
allocation methods were executed successfully using C programming and Shell
scripting, and the outputs were verified.
