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
  - show partition information  
`sinfo`  

4. Delete your running/pending job  
`$ scancel [jobid]`  

5. Show accounting info of finished job  
`$ sacct -j [jobid]`



