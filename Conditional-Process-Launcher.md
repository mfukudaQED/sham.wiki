- Conditional Process Launcher

```bash
#!/bin/sh

#SBATCH -p i8cpu
#SBATCH -N 1

a () {
 srun --exclusive --mem-per-cpu=1840 -n 4 -c 1 -N 1 a.out
 touch ./test-a.txt
}

b () {
srun --exclusive --mem-per-cpu=1840 -n 4 -c 1 -N 1 b.out
 touch ./test-b.txt
}

c () {

 while true
 do
        if [ -e "./test-a.txt" ] || [ -e "./test-b.txt" ]
        then
                 srun --exclusive --mem-per-cpu=1840 -n 4 -c 1 -N 1 c.out
                 exit 0
        else
                sleep 5
        fi

 done
}

## Start Main Function from Following line

 a &
 b &

 c &
 wait $!
```