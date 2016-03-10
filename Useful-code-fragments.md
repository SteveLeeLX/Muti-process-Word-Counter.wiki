## Create new process by **fork()**

Value returned by fork is different for each process
* Returns 0 to child process
* Returns pid of child to parent 
* Returns -1 to parent if error

```
pid_t child_pid;
int i, n=3;
for (i=0; i<n; i++) {
    child_pid=fork (); 
    if (child_pid == 0) // this is a child process
        break;
}
```

```
pid_t child_pid;
int x=1;
child_pid=fork ();
if (child_pid>0) // This is parent process 
    printf (“I’m parent process: x=%d\n”, x); 
else if (child_pid==0) // This is child process 
    printf (“I’m child process: x=%d\n”, x);
```

## Execute some other program in child process

```
pid_t child_pid;
int x=1;
child_pid=fork (); 
if (child_pid>0)
    /* This is parent process */ 
    printf (“I’m parent process: x=%d\n”, x); 
else if (child_pid==0) {
    /* This is child process */
    execv (“/bin/ls”, “ls”, “–l”, NULL);
    printf (“I’m child process: x=%d\n”, x); 
}
```

## Waiting for a Child by **wait()** or **waitpid()**

The parent **suspends** execution when wait()
wait() returns when a child exits
  * Returns pid of exited child
  * status is pointer to child’s exit status

```
pid_t wait (int *status);
```
waitpid()
* pid: process id of specific child
* status: exit status of child
* opt: WNOHANG means no waiting, return 0 if child still running

```
pid_t waitpid (pid_t pid, int *status, int opt);
```
Group pid
```
waitpid (-group_pid, NULL, 0);
```