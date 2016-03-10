## Useful Signal Types(Names):
 * SIGCHLD: Child terminated
 * SIGSEGV: Segmentation fault
 * SIGKILL: Kill signal
 * SIGPIPE: Writing to a pipe with no readers
 * SIGINT: Interrupt key input (typically Ctrl-C)

## Useful Signal mask Operations:
 * sigaddset: Add a signal to the set
 * sigdelset: Remove a signal from the set
 * sigismember: Check if a signal is in the set  
 * sigemptyset: Clear all signals in the set
 * sigfillset: Set all signals in the set

## Signal Blocking
```
int sigprocmask(int how, sigset_t *set, sigset_t *old_set);
```
how:
 * SIG_BLOCK: Add a set of signals for blocking
 * SIG_UNBLOCK: Unblock a set of signals
 * SIG_SETMASK: Set current signal mask to given signal set

### demo code for signal blocking 
```
sigset_t newsigset, oldsigset;

/* Add SIGINT to the new signal set */ 
sigemptyset(&newsigset); 
sigaddset(&newsigset, SIGINT);

/* Add SIGINT to the set of blocked signals */
sigprocmask(SIG_BLOCK, &newsigset, &oldsigset);

/* Check if SIGQUIT is in the old signal mask */
if (sigismember(&oldsigset, SIGQUIT))
  printf(“SIGQUIT already blocked\n”);
```

## Signal Catching
```
int sigaction(int sig, struct sigaction *action, struct sigaction *old_action);
```
Parameters:
 * sig: Name of the signal
 * action: Action to be taken
 * old_action: The previous action associated with the signal

action:
 * sa_handler: Signal handler
 * sa_mask: Additional signals to be blocked in the signal handler
 * sa_flags: Special flags and options
 * sa_sigaction: Realtime signal handler
     * Only one of sa_handler and sa_sigaction can be specified

### Demo code for signal catching
```
/* Signal handler */
void myhandler(int signo) {
  printf(“Received signal: %d\n”, signo);
}
struct sigaction newact;
newact.sa_handler = myhandler; /* Set sig handler */
sigemptyset(&newact.sa_mask); /* No other signals to be blocked */
newact.sa_flags = 0; /* No special options */

/* Install the signal handler for SIGINT */ 
sigaction(SIGINT, &newact, NULL);
```

Realtime Signal Handler

```
void func(int signo, siginfo_t *info,
           void *context)
```

Parameters:
 * signo: Signal number
 * info: Contains information about signal data  
 * context: Undefined

siginfo_t:
 * si_signo: Signal number (same as signo)
 * si_code: How signal was generated  
    * By a user process using kill
    * Using sigqueue
    * Timer, asynchronous I/O, etc.
 * si_value: Data generated with the signal   
    * Union of int and (void *)

### Demo code for realtime signal handler

Sender

``` 
int pid;
union sigval value;
/* Set value to send with signal */ 
value.sival_int = 1;
/* Send signal to be queued */ 
sigqueue(pid, SIGRTMIN, value);
```

Receiver

``` 
/* Signal handler */
void myhandler(int signo, siginfo_t *info,
               void *context) {
  int val = info->si_value.sival_int;
printf(“Signal: %d, value: %d\n”, signo, val); }
struct sigaction act;
act.sa_sigaction = myhandler; /* Set RT sig handler */ sigemptyset(&act.sa_mask);
act.sa_flags = SA_SIGINFO; /* RT sigs flag */
/* Install the signal handler for SIGRTMIN */
sigaction(SIGRTMIN, &act, NULL);
```