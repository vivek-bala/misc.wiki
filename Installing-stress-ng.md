* Select tarball from http://kernel.ubuntu.com/~cking/tarballs/stress-ng
* Download the specific tarball on to the remote cluster using ```wget <path to the tarball>```
* Load the gnu module on the cluster
* Install using following cmds:
```
tar xf <name of tarball>
cd stress-ng-*
CC=gcc make
```

For BW and Titan:
* Make the following changes in the c files inside the stress-ng-* folder
```
In line 27 of stress-af-alg.c, change
#if defined(__linux__) && defined(AF_ALG)
to
#if 0 && defined(__linux__) && defined(AF_ALG)

Also, change line 220 of stress-prctl.c from
#if defined(PR_MCE_KILL)
to
#if 0 && defined(PR_MCE_KILL)
```
* Load the PrgEnv-gnu module
```
module swap PrgEnv-cray PrgEnv-gnu # for BW
module swap PrgEnv-pgi/5.2.82 PrgEnv-gnu # for Titan
module load gcc # for Titan
```
* Install stress-ng
```
CC=gcc make
```