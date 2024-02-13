## Work flow for job submission

1. Write a job script

2. Submit job  
`$ sbatch [job_script]`

3. See job status
  -  show list of jobs  
`$ squeue`  
      - Users can change the format with -o option or environmental variable  
      ex) export SQUEUE_FORMAT="%.18i %.9P %.8j %.8u %.2t %.10M %.20S %.6D %Z"
  - show detail of the job  
`$ scontrol show job [jobid]`  

4. Delete your running/pending job  
`$ scancel [jobid]`  

5. Show accounting info of finished job  
`$ sacct -j [jobid]`

## Sample of job scripts

- For OpenMX (1node, 32MPI, 4threads)
```
#!/bin/bash
#SBATCH -p sham    # partition name
#SBATCH -N 1       # the number of nodes
#SBATCH -t 0:30:0  # Elapsed time limit
#SBATCH --exclusive

### Setting for parallel calculation ###
NUM_NODES=${SLURM_JOB_NUM_NODES}
NUM_PROCS_PER_NODES=32
NUM_THREADS=4
MEMORY_PER_CPU_CORE=1840

TOTAL_NUM_CORES=128  # 128 cores in 1 node of sham
NUM_PROCS=$((${NUM_PROCS_PER_NODES}*${NUM_NODES}))
TOTAL_CORES_PER_TASK=$((${NUM_PROCS}*${NUM_THREADS}))
NUM_PARALLEL_JOBS=$((${TOTAL_NUM_CORES}/${TOTAL_CORES_PER_TASK}))
export OMP_NUM_THREADS=${NUM_THREADS}
ulimit -s unlimited
### ###


### Clear module setting ###
module purge 1> /dev/null

## For IntelMPI ##
module load compiler/2023.1.0 mpi mkl/2023.1.0 1> /dev/null
module list
export I_MPI_COLL_EXTERNAL=no
export I_MPI_FABRICS=shm:ofi
export I_MPI_PMI_LIBRARY=/opt/slurm-23.11.1/lib/libpmi.so # only for srun
RUN="srun --exclusive --mem-per-cpu=${MEMORY_PER_CPU_CORE} -n ${NUM_PROCS} -c ${NUM_THREADS} -N ${NUM_NODES}"
#RUN="mpiexec -n ${NUM_PROCS}"
## ##

## For OpenMPI ##
#module load compiler/2023.1.0 mkl/2023.1.0 openmpi/openmpi-4.1.5_intel-2021.9.0 1> /dev/null
#module list
#export UCX_TLS='self,sm,ud'
#RUN="srun --exclusive --mem-per-cpu=${MEMORY_PER_CPU_CORE} -n ${NUM_PROCS} -c ${NUM_THREADS} -N ${NUM_NODES}"
##RUN="mpirun -np ${NUM_PROCS}"
##RUN="mpiexec.hydra -n ${NUM_PROCS}"
## ##


### Path of OpenMX binary ###
PATH_OPENMX="/home/fukuda/program/openmx/openmx3.9/source"
EXE="${PATH_OPENMX}/openmx"
INPUT="INPUT.dat"
LOG="RESULT.std"
### ###


### Job execution ###
$RUN $EXE -runtest -nt ${NUM_THREADS} > runtest.log

#$RUN $EXE $INPUT -nt ${NUM_THREADS} > $LOG
```


## Commands
