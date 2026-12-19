# Time-multiplexed functional warming in QFlex

Course project of CS-471 *Advanced Multiprocessor Architecture* at EPFL (autumn 2026), by
Adrien Huot ([@adhuot](https://github.com/adhuot)), Lorenzo Moni ([@lorenzo-moni](https://github.com/lorenzo-moni))
and Luca Prunotto ([@lprunotto](https://github.com/lprunotto)).

[QFlex](https://github.com/parsa-epfl/qflex) simulates ARM servers with statistical sampling: only a small fraction of
the execution is simulated in detail. The rest is *functional warming*, which runs the workload in QEMU and keeps
the long-term microarchitectural state (caches, TLBs, predictors) up to date between checkpoints, and it takes most
of the simulation time. Parallel warming gives every target core its own host thread, and the threads meet at a
barrier at the end of every quantum of simulated time. So the host needs one core per target core, and the fast
threads spend their time waiting at the barrier for the slow ones.

We extend QFlex with **N:M time multiplexing**: N target cores run on M host threads. Each host thread runs its
target cores in turn, for a *time slice* of simulated time each, and reaches the barrier once all of them have
finished the quantum. A host can then simulate more target cores than it has, and the time spent waiting at the
barrier is used to run other target cores. We measure how the multiplexing ratio, the time slice and the assignment of target
cores to host cores change the cost of warming, the behavior of the host caches and the accuracy of the
checkpoints, on the Web Search and Data Caching workloads. Along the way we found and fixed false sharing in
WormCache, the cache model that QFlex runs during functional warming.

## Repositories

| Repository | What we changed |
|---|---|
| [fw-qemu](https://github.com/cs471-hmp/fw-qemu) | The QEMU of functional warming: per-quantum timing metrics and the N:M scheduler with a configurable time slice (branch `develop`). |
| [WormCache](https://github.com/cs471-hmp/WormCache) | Padding of the per-core structures against false sharing, and a counter of coherence misses in the private caches (branch `unstable`). |
| [qflex](https://github.com/cs471-hmp/qflex) | Command-line options for sequential warming and quantum orchestration (`main`) and for time multiplexing (branch `time-multiplexing`). |
| evaluation (private) | Experiment runner, analysis scripts, results, poster and report. |

fw-qemu, WormCache and qflex are forks of the repositories of [PARSA](https://github.com/parsa-epfl) at EPFL.
