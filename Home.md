# Monitor Linux process
## 1. Page fault
  [Process Page fault](http://www.cyberciti.biz/faq/linux-command-to-see-major-minor-pagefaults/)
  A page fault occurs when a process accesses an page that is mapping in the virtual spaces, while not loaded in the physical memory. There are 2 kinds of page fault, **Major fault** and **Minor fault**. 

> 1. A major fault occurs when disk access required. For example, start an app called Firefox. The Linux kernel will search in the physical memory and CPU cache. If data do not exist, the Linux issues a major page fault.

> 2. A minor fault occurs due to page allocation.
We can use command ps, top, time and sar to check this parameters.

For example, ps command:
<pre><code>ps -o min_flt,maj_flt 1
</code></pre>
To see more parameter about processes:
<pre><code>ps -eo min_flt,maj_flt,cmd,args,uid,gid  | less
</code></pre>

To deliver statistics, using "sar":
<pre><code>sar -B 1 10 | less</code></pre>
Here "%vmeff"
Calculated  as pgsteal / pgscan, this is a metric of the efficiency of page reclaim. If it is near 100% then almost every coming off the tail of the inactive list is being reaped. If it gets too low (e.g. less than 30%) then  the  virtual memory  is  having some difficulty.  This field is displayed as zero if no pages have been scanned during the interval of time.

### Time command
Use the /usr/bin/time command (do not use shell built-in time command) to run programs and summarize system resource usage include page faults. First, find out path to real time command:
<pre><code> [wenwt@master ~]$ type -a time
time is a shell keyword
time is /usr/bin/time
[wenwt@master ~]$ /usr/bin/time  -v ls /etc/resolv.conf 
/etc/resolv.conf
	Command being timed: "ls /etc/resolv.conf"
	User time (seconds): 0.00
	System time (seconds): 0.00
	Percent of CPU this job got: 100%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:00.00
	Average shared text size (kbytes): 0
	Average unshared data size (kbytes): 0
	Average stack size (kbytes): 0
	Average total size (kbytes): 0
	Maximum resident set size (kbytes): 988
	Average resident set size (kbytes): 0
	Major (requiring I/O) page faults: 0
	Minor (reclaiming a frame) page faults: 308
	Voluntary context switches: 1
	Involuntary context switches: 1
	Swaps: 0
	File system inputs: 0
	File system outputs: 0
	Socket messages sent: 0
	Socket messages received: 0
	Signals delivered: 0
	Page size (bytes): 4096
	Exit status: 0
</code></pre>

To analyze the major faults, we run command "/usr/bin/time -v xclock" 2 times,for the first time, the ouput snippets is showed here:
<pre><code>
     [carl@teem ~]$ /usr/bin/time -v xclock
     Major (requiring I/O) page faults: 12
     Minor (reclaiming a frame) page faults: 453
</code></pre>
For the latter try:
<pre><code>
    Major (requiring I/O) page faults: 0
    Minor (reclaiming a frame) page faults: 453
</code></pre>

Some useful links:
1. [context switch](http://www.linfo.org/context_switch.html)

