# Time-multiplexed functional warming in QFlex

Course project of CS-471 *Advanced Multiprocessor Architecture* at EPFL (autumn 2026), by
Adrien Huot ([@adhuot](https://github.com/adhuot)), Lorenzo Moni ([@lorenzo-moni](https://github.com/lorenzo-moni))
and Luca Prunotto ([@lprunotto](https://github.com/lprunotto)).

## Repositories

| Repository | What we changed |
|---|---|
| [fw-qemu](https://github.com/cs471-hmp/fw-qemu) | The QEMU of functional warming: per-quantum timing metrics and the N:M scheduler with a configurable time slice (branch `develop`). |
| [WormCache](https://github.com/cs471-hmp/WormCache) | Padding of the per-core structures against false sharing, and a counter of coherence misses in the private caches (branch `unstable`). |
| [qflex](https://github.com/cs471-hmp/qflex) | Command-line options for sequential warming and quantum orchestration (`main`) and for time multiplexing (branch `time-multiplexing`). |
| [evaluation](https://github.com/cs471-hmp/evaluation) | Experiment runner, analysis scripts, results, poster and report. |

fw-qemu, WormCache and qflex are forks of the repositories of [PARSA](https://github.com/parsa-epfl) at EPFL.
