# FLARE-ON 3 CHALL 2014

`#Shellcode`  
Score: 10/10

In this task we deal with shellcode; HxD shows non-standard hex bytes.  
![hex](images/ch3-shellcode-hex.png)

Load exe in IDA; many system functions plus `sub_401000`.  
![ida](images/ch3-ida-overview.png)
![moves](images/ch3-shellcode-moving.png)

Load exe in x32dbg, breakpoint at `00401000`, run. Another call to EAX jumps into shellcode.  
![eax call](images/ch3-breakpoint-eax.png)

Loop with XOR operating on data in ESI.  
![xor loop](images/ch3-xor-loop.png)
Right-click ESI → Follow in Dump.  
![follow dump](images/ch3-dump-follow.png)
![dump zoom](images/ch3-dump-zoom.png)

Put BP after loop and watch data changing during decoding.  
![decoding progress](images/ch3-decoding-progress.png)
![decoding step2](images/ch3-decoding-step2.png)

Same decode function again; BP after jump `19FD89`.  
![decoder 2](images/ch3-decoder-2.png)
Data appears:  
![decoded bytes](images/ch3-decoded-bytes.png)

Another decode function; BP at end of loop, watch ESI.  
![decoder 3](images/ch3-decoder-3.png)
![decoder 3 result](images/ch3-decoder-3-result.png)

Last function; BP at end of loop `19FE76`, run and watch ESI. We get NOPed and then the flag.  
![final loop](images/ch3-final-loop.png)
![flag](images/ch3-flag.png)

Flag: **such.5h311010101@flare-on[.]com**

