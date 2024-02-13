## Batch job

```
#!/bin/bash
#SBATCH -J test
#SBATCH -p sham
#SBATCH -N 2
#SBATCH -t 0:30:0
#SBATCH --exclusive

NUM_NODES=${SLURM_JOB_NUM_NODES}
NUM_PROCS_PER_NODES=32
NUM_THREADS=4
MEMORY_PER_CPU_CORE=1840

NUM_PROCS=$((${NUM_PROCS_PER_NODES}*${NUM_NODES}))
TOTAL_CORES_PER_TASK=$((${NUM_PROCS}*${NUM_THREADS}))
NUM_PARALLEL_JOBS=$((${TOTAL_NUM_CORES}/${TOTAL_CORES_PER_TASK}))
export OMP_NUM_THREADS=${NUM_THREADS}

EXE="./a.out"
SRUN="srun --exclusive --mem-per-cpu=${MEMORY_PER_CPU_CORE} -n ${NUM_PROCS} -c ${NUM_THREADS} -N ${NUM_NODES}"

cd ${SLURM_SUBMIT_DIR}
ulimit -s unlimited

### Module Setting ###
module purge
module load compiler/2023.1.0 mpi mkl/2023.1.0

### For Intel MPI ###
export I_MPI_COLL_EXTERNAL=no
export I_MPI_FABRICS=shm:ofi
export I_MPI_PMI_LIBRARY=/opt/slurm-23.11.1/lib/libpmi.so

$SRUN $EXE

```