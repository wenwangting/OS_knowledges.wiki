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
<pre><code>sar -B 1 10 | less
Here "%vmeff"
Calculated  as pgsteal / pgscan, this is a metric of the efficiency of page reclaim. If it is near 100% then almost every coming off the tail of the inactive list is being reaped. If it gets too low (e.g. less than 30%) then  the  virtual memory  is  having some difficulty.  This field is displayed as zero if no pages have been scanned during the interval of time.

