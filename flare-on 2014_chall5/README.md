# FLARE-ON 5 CHALL 2014

`#static`  
Score: 3/10  
Ref: https://www.aldeid.com/wiki/The-FLARE-On-Challenge-01/Challenge-5

Large amount of nonsense functions; got tired of debugging and used a hint to start.  
It’s a 32-bit DLL; load in Ghidra.  
![ghidra entry](images/ch5-ghidra-entry.png)

Go to entry → `DllMainCRTStartup`.  
![dllmain](images/ch5-dllmain.png)

View call trees (Outgoing Calls, set recursion depth).  
![call tree](images/ch5-call-tree.png)
![call tree depth](images/ch5-call-tree-depth.png)

Many identical functions after `GetAsyncKeyState` → looks like keylogger.  
![getasynckeystate](images/ch5-getasynckeystate.png)

Function call returns DAT; inspect `FUN_10001060()`.  
![fun](images/ch5-fun10001060.png)
Lots of data moves; likely the flag but not revealed yet.  
![data moves](images/ch5-data-moves.png)
Find references to data.  
![data refs](images/ch5-data-refs.png)
Find source where data is written.  
![data source](images/ch5-data-source.png)

Rename DAT to `l` / change type to string.  
![rename string](images/ch5-rename-string.png)
Flag appears: **l0gging.ur.5tr0ke5@flare-on[.]com**  
![flag](images/ch5-flag.png)

