https://www.cs.rutgers.edu/~pxk/416/notes/c-tutorials/pipe.html

#status

    int status; //allocated space
    resultValue = wait(&status) //resultValue checks if there's errors. 
                                //now status points to the exit of the child
    printf("status: %d", status); //prints the status 

# Wait

As we know, we now use _wait_ to tell the parent, the child is done. 

    pid_t wait (int* status);

* pid_t is defined in sys/types.h
* wait is defined in sys/wait.h
* status is a pointer to child' exit. we must allocate space for status before this

Usually _wait_ returns when a child exits. 
* returns the pid of the exited child
* **returns -1 when there is an error (when no child exists)**

try this:

    int status;
    for (i=0;i<n;i++){ //n is the number of children

    if (fork()==0){

      //child code

      exit(0);}

    while (wait(&status)>0); //waits for all children

When _wait_ returns -1, we know what no child exists, meaning that all the children are done. However, the reason the last line doesn't only check for -1 is because other errors have other negative numbers. And you'd want to stop if there were other errors.

Good practice example: See parallel merge sort code from stack exchange.
[see picture here](http://blogs.msdn.com/b/pfxteam/archive/2011/06/07/10171827.aspx)

# Pipe

The parent needs to empty the pipe before _wait_. This is because the pipe can only fit 8kb. If the pipe was full, but there was still data to be input, there would be **deadlock**. 

we try:
1. fork() to create children
2. Each process carries out word count
3. Parent waits for children
4. for loop to read file descriptors (this will not work with pipe overflow)

So the pipe needs to be empty before more data is put in. 



From TA email: "The program must get three filenames from its *arguments* (not input!), read the input file, discard anything that isn't a letter or digit (alphanumeric), and print the results in the form "word, ##" to the output file."

From Professor email:

1. How to split input among all processes: As the description says, there are multiple ways to do this. The choice is yours. If you would like all processes to work with the same number of words, the most straightforward way would require your program to know the number of words in the input file. You may write your own code that does this or make use of existing utilities. If you would like your program not to have to do this work before it begins wordcount-related processing, you would have to write code for finding "begin" and "end" byte offsets within the input file (one pair per process) that respect word boundaries. Again, there are choices. The "easier" way would be for the parent to find these offsets and convey them to children (how? hint: you are already using this mechanism for communication). The harder (but more intersting and likely efficient) way would be to have each process find offsets for itself concurrently with others. The challenge would be to ensure consistency (e.g., no overlapping boundaries or no missed words).

2.  Deadlock concern with the use of wait: As discussed in the last lecture, it is easy enough to write parent code that would make it wait for ALL children to exit. However, as we also discussed in class, doing this leads to a deadlock. (We will study deadlocks more formally soon under the segment on synchronization). What would you do? Hint: Read carefully the following sentence in the project description: Each child process is to indicate to the parent that it has finished its mini word count by closing its ``write end'' of the pipe which will cause the parent to read the end-of-file (EOF) character from its ``read end''. 