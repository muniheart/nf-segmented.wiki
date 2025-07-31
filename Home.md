Welcome to the nf-segmented wiki!

### # First step: Get slurm to run in the singularity container

This project uses a singularity container with nextflow installed.  The first goal is to get slurm's sbatch executable to work:

```bash
Singularity> sbatch --version
slurm 25.05.0
```
Follow these steps to get slurm operating in the container.
1. Set parameters `params.slurm.group_line` and `params.slurm.passwd_line` with slurm user info lines from files /etc/group and /etc/passwd.
2. Add the slurm executables' path to `params.bind_mounts` and to the `PATH` variable of `params.env_vars`.
3. Diagnose which binaries are missing and add their paths to `params.bind_mounts`.
4. Diagnose which libraries are missing and add their paths to both the `params.bind_mounts` and to LD_LIBRARY_PATH variable of `params.env_vars`.

The following parameter values were sufficient for my situation,
```
# These lines are added to files \etc\group and \etc\passwd in container.
slurm:
  group_line: '/etc/group:slurm:x:400:'
  passwd_line: '/etc/passwd:slurm:x:400:400:Slurm:/var/lib/slurm:/sbin/nologin'

# These paths are mounted to container.
bind_mounts: '/run,/alt/system/opt,/usr/bin/munge,/lib64/libmunge.so.2,/lib64/liblua-5.4.so,/lib64/libjson-c.so.5,/lib64/libz.so.1,/lib64/liblz4.so.1'

# These environment variables are set in the container's shell.
env_vars: 'LD_LIBRARY_PATH=${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}/lib64:/lib/x86_64-linux-gnu:/lib/x86_64-linux-gnu/terminfo,PATH=\${JAVA_HOME:+\$JAVA_HOME:}/alt/system/opt/slurm/bin:$PATH'
```
I am using the system installed java even though the container has openjdk installed.


If you see, for example,
```bash
Singularity> sbatch --version
sbatch: error: plugin_load_from_file: dlopen(/alt/system/opt/slurm-25.05.0/lib/slurm/auth_munge.so): libmunge.so.2: cann
ot open shared object file: No such file or directory
sbatch: error: Couldn't load specified plugin name for auth/munge: Dlopen of plugin file failed
sbatch: error: cannot create auth context for auth/munge
sbatch: fatal: failed to initialize auth plugin
```
then you should try to locate libraries used by munge outside the container
```bash
$ ldd `which munge`
        linux-vdso.so.1 (0x00007fff3a722000)
        libmunge.so.2 => /lib64/libmunge.so.2 (0x00007fa45643e000)
        libc.so.6 => /lib64/libc.so.6 (0x00007fa456236000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fa45645b000)
```
and add `/lib64/libmunge.so.2` to `params.bind_mount` and add `/lib64` to the `LD_LIBRARY_PATH` of `params.env_vars`.

### Hints

At some point you may find that a certain library is missing but by adding its directory to the mount path you introduce another problem.  It may prevent an executable in the container from finding the correct version of the library.  In this case you can mount the library in `/.singularity.d/libs`.  This path is added to `LD_LIBRARY_PATH` by default.

[helpful](https://docs.rc.fas.harvard.edu/kb/singularity-on-the-cluster/)
