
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
child_pid=fork (); if (child_pid>0)
    /* This is parent process */ 
    printf (“I’m parent process: x=%d\n”, x); 
else if (child_pid==0) {
    /* This is child process */
    execv (“/bin/ls”, “ls”, “–l”, NULL);
    printf (“I’m child process: x=%d\n”, x); 
}
```